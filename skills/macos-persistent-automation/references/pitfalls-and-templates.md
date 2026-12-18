# macOS Persistent Automation Reference & Templates

本文档提供经过脱敏与抽象的即用模板，用于快速在 Mac mini / macOS 项目中落地 `launchd`、`caffeinate`、进程互斥锁、浏览器死锁清理、原子心跳与 `--doctor` 体检。

---

## 1. 加固版 `LaunchAgent` Plist 模板

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.example.local-automation</string>

    <!-- 关键：防止 macOS App Nap 限频与后台定时器漂移 -->
    <key>ProcessType</key>
    <string>Interactive</string>

    <key>WorkingDirectory</key>
    <string>__REPO_DIR__</string>

    <!-- 执行 GUI 自动化用 caffeinate -dims；纯后台无 GUI 任务可用 -ims -->
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/caffeinate</string>
        <string>-dims</string>
        <string>/bin/bash</string>
        <string>__REPO_DIR__/macos/run_local.sh</string>
    </array>

    <!-- 显式注入 Homebrew 与系统 PATH，避免 launchd 默认 PATH 缺失工具 -->
    <key>EnvironmentVariables</key>
    <dict>
        <key>PATH</key>
        <string>/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin</string>
    </dict>

    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key>
        <integer>7</integer>
        <key>Minute</key>
        <integer>0</integer>
    </dict>

    <key>StandardOutPath</key>
    <string>__REPO_DIR__/logs/launchd.out.log</string>
    <key>StandardErrorPath</key>
    <string>__REPO_DIR__/logs/launchd.err.log</string>

    <!-- 避免重装配置或登录时立即误触发业务 -->
    <key>RunAtLoad</key>
    <false/>
</dict>
</plist>
```

### 幂等加载 / 卸载片段

```bash
UID_NUM="$(id -u)"
LABEL="com.example.local-automation"
PLIST_PATH="${HOME}/Library/LaunchAgents/${LABEL}.plist"

# 加载（优先现代 launchctl gui/<uid> 域，兼容老版本回退）
launchctl bootout "gui/${UID_NUM}/${LABEL}" >/dev/null 2>&1 || true
if ! launchctl bootstrap "gui/${UID_NUM}" "${PLIST_PATH}" >/dev/null 2>&1; then
  launchctl unload "${PLIST_PATH}" >/dev/null 2>&1 || true
  launchctl load -w "${PLIST_PATH}"
fi
```

---

## 2. 持久化浏览器残留锁安全清理（Python）

适用于 Playwright `launch_persistent_context` 或 Chrome `--user-data-dir` 在断电/异常重启后报 `ProcessSingleton` 错误的场景：

```python
import logging
import os
from pathlib import Path
from typing import Optional

logger = logging.getLogger(__name__)


def cleanup_stale_profile_locks(profile_dir: Path) -> bool:
    """仅当 SingletonLock 指向的 PID 已死亡时清理残留锁文件，绝不误删存活进程锁。"""
    lock_path = profile_dir / "SingletonLock"
    if not (lock_path.exists() or lock_path.is_symlink()):
        return False

    pid: Optional[int] = None
    if lock_path.is_symlink():
        try:
            target = os.readlink(lock_path)
            if "-" in target:
                pid_part = target.rsplit("-", 1)[-1]
                if pid_part.isdigit():
                    pid = int(pid_part)
        except OSError:
            pid = None

    if pid is not None and pid > 0:
        try:
            os.kill(pid, 0)
            logger.warning("Profile directory is still held by live PID=%d", pid)
            return False
        except ProcessLookupError:
            pass
        except PermissionError:
            logger.warning("Profile directory is held by another user PID=%d", pid)
            return False

    removed = False
    for name in ("SingletonLock", "SingletonCookie", "SingletonSocket"):
        candidate = profile_dir / name
        if candidate.exists() or candidate.is_symlink():
            candidate.unlink()
            removed = True
    return removed
```

---

## 3. 进程并发锁 + 按需 `caffeinate` + 原子心跳（Python）

```python
from contextlib import contextmanager
import datetime
import fcntl
import json
import os
from pathlib import Path
import shutil
import subprocess
import sys
from typing import Any, Dict, Iterator, Optional


@contextmanager
def active_caffeinate(with_display: bool = True) -> Iterator[None]:
    """仅在任务执行期内防止 macOS 休眠，退出上下文立即释放。"""
    proc: Optional[subprocess.Popen[Any]] = None
    if sys.platform == "darwin":
        bin_path = shutil.which("caffeinate") or "/usr/bin/caffeinate"
        if Path(bin_path).is_file():
            flags = "-dims" if with_display else "-ims"
            proc = subprocess.Popen(
                [bin_path, flags, "-w", str(os.getpid())],
                stdout=subprocess.DEVNULL,
                stderr=subprocess.DEVNULL,
            )
    try:
        yield
    finally:
        if proc is not None and proc.poll() is None:
            proc.terminate()
            try:
                proc.wait(timeout=3.0)
            except subprocess.TimeoutExpired:
                proc.kill()


@contextmanager
def acquire_run_lock(lock_path: Path) -> Iterator[bool]:
    """跨进程非阻塞排他锁，防止 launchd 补跑与手动/守护进程撞车。"""
    lock_path.parent.mkdir(parents=True, exist_ok=True)
    with open(lock_path, "a+", encoding="utf-8") as fh:
        try:
            fcntl.flock(fh.fileno(), fcntl.LOCK_EX | fcntl.LOCK_NB)
            acquired = True
        except BlockingIOError:
            acquired = False
        try:
            if acquired:
                fh.seek(0)
                fh.truncate()
                fh.write(f"{os.getpid()}\n")
                fh.flush()
            yield acquired
        finally:
            if acquired:
                fcntl.flock(fh.fileno(), fcntl.LOCK_UN)


def write_heartbeat(heartbeat_path: Path, payload: Dict[str, Any]) -> None:
    """临时文件 + replace 原子写盘，确保体检脚本绝不读到半截 JSON。"""
    heartbeat_path.parent.mkdir(parents=True, exist_ok=True)
    data = {
        "timestamp": datetime.datetime.now().astimezone().isoformat(timespec="seconds"),
        **payload,
    }
    tmp = heartbeat_path.with_suffix(".tmp")
    tmp.write_text(json.dumps(data, ensure_ascii=False, indent=2), encoding="utf-8")
    tmp.replace(heartbeat_path)
```

---

## 4. Shell 包装脚本防日志膨胀与 `--doctor` 体检片段

```bash
# 1) 截断超 5MB 的 launchd 重定向日志
for logf in "${REPO_ROOT}/logs/launchd.out.log" "${REPO_ROOT}/logs/launchd.err.log"; do
  if [[ -f "${logf}" ]]; then
    size_bytes="$(wc -c < "${logf}" | tr -d ' ')"
    if [[ "${size_bytes:-0}" -gt 5242880 ]]; then
      tail -n 500 "${logf}" > "${logf}.tmp" && mv "${logf}.tmp" "${logf}"
    fi
  fi
done

# 2) TCC 目录检查
case "${REPO_ROOT}" in
  "${HOME}/Desktop"*|"${HOME}/Documents"*|"${HOME}/Downloads"*)
    echo "[WARN] 仓库位于 macOS TCC 受保护目录，launchd 可能受限；建议迁移至 ~/Projects 或改用终端 --daemon"
    ;;
esac

# 3) LaunchAgent 加载与 xpcproxy 死锁检测
LAUNCHCTL_INFO="$(launchctl print "gui/$(id -u)/${LABEL}" 2>/dev/null || true)"
if [[ -n "${LAUNCHCTL_INFO}" ]]; then
  if printf '%s\n' "${LAUNCHCTL_INFO}" | grep -q "state = xpcproxy"; then
    echo "[WARN] LaunchAgent 卡在 xpcproxy 状态（macOS backgroundtaskmanagementd/smd 死锁）；可运行: sudo killall -9 backgroundtaskmanagementd smd xpcproxy"
  else
    echo "[OK] LaunchAgent 当前已加载"
  fi
fi

# 4) pmset 休眠与断电自启检查
if command -v pmset >/dev/null 2>&1; then
  PMSET_OUT="$(pmset -g 2>/dev/null || true)"
  SLEEP_VAL="$(printf '%s\n' "${PMSET_OUT}" | awk '/^\s*sleep\s/{print $2; exit}' || true)"
  AUTORESTART_VAL="$(printf '%s\n' "${PMSET_OUT}" | awk '/^\s*autorestart\s/{print $2; exit}' || true)"
  [[ -n "${SLEEP_VAL}" && "${SLEEP_VAL}" != "0" ]] && echo "[WARN] sleep=${SLEEP_VAL}，建议 sudo pmset -a sleep 0"
  [[ -n "${AUTORESTART_VAL}" && "${AUTORESTART_VAL}" != "1" ]] && echo "[INFO] autorestart=${AUTORESTART_VAL}，建议 sudo pmset -a autorestart 1"
fi
```

---

## 5. 彻底卸载与善后清场模板（Decommissioning Checklist）

面向小白用户的 README 与 `uninstall.sh` 标准善后片段（注意区分“仅停定时任务”与“彻底删库清场”）：

```bash
# 1. 注销当前用户 launchd 会话中的定时任务（兼容新旧 macOS）
LABEL="com.example.local-automation"
PLIST_PATH="${HOME}/Library/LaunchAgents/${LABEL}.plist"
launchctl bootout "gui/$(id -u)/${LABEL}" 2>/dev/null \
  || launchctl unload "${PLIST_PATH}" 2>/dev/null || true

# 2. 删除用户级 LaunchAgent 配置，防止重启后再次被系统拉起
rm -f "${PLIST_PATH}"

# 3. 验证已彻底移除（预期输出「已清理完毕」）
launchctl list | grep "${LABEL}" || echo "已清理完毕"

# 4. 如曾在终端运行 --daemon 常驻进程，一并停止
pkill -f "main\.py.*--daemon" 2>/dev/null || true

# 5. 彻底弃用清场（按需手动执行，以下产物均收口在项目目录内，不影响系统日常应用）
# rm -rf ~/Projects/<project>                     # 清理 .env / .venv / logs / data / 隔离浏览器 Profile
# rm -rf ~/Library/Caches/ms-playwright           # 若曾下载 Playwright 备用浏览器且无其他项目使用
# sudo pmset -a sleep 10 autorestart 0            # 可选：恢复系统默认休眠策略
```

> 若配套了 GitHub Actions 云端哨兵，文档中还需提醒用户在仓库 `Actions -> <workflow> -> ... -> Disable workflow` 停用定时任务，并按需删除仓库 Secrets。
