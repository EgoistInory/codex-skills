---
name: macos-persistent-automation
description: Design, harden, troubleshoot, and cleanly decommission 24/7 persistent and scheduled local automation on Mac mini / macOS (launchd LaunchAgents, terminal --daemon staggered failover loops, persistent GUI browser profiles, and unattended hardware/IO jobs). Use when deploying, debugging, or uninstalling macOS background/scheduled tasks that suffer from App Nap throttling, display/system sleep suspension, TCC Desktop/Documents permission blocks, Keychain or GUI session loss, stale Chrome SingletonLock crashes, macOS xpcproxy/backgroundtaskmanagementd deadlocks, concurrent run races, unbounded log growth, or missed StartCalendarInterval triggers.
---

# macOS Persistent Automation（Mac mini 持久化与定时无人值守避坑指南）

本技能沉淀了一套经过长期实测验证的 **Mac mini / macOS 本地自动化服务持久化与定时运行工程规范**，适用于需要**长期开机、定时唤醒、调用真实 GUI 浏览器或本地外设/网络出口**的无人值守项目。

---

## 1. Mac mini 本地运维八大高频雷区（诊断与根因矩阵）

| 雷区 | 典型故障现象 | 深层根因 | 标准避坑方案 |
| :--- | :--- | :--- | :--- |
| **1. App Nap 与休眠挂起** | 定时任务延迟、GUI 浏览器渲染卡死、长周期循环断流 | `launchd` 默认按后台进程调度（受 App Nap 降频），或系统/显示器休眠挂起渲染与 IO | Plist 设置 `ProcessType=Interactive`；仅在任务活跃期挂载 `caffeinate -dims`（或 `-ims`），结束后立即释放 |
| **2. macOS TCC 权限静默拦截** | 脚本手动在终端能跑，交给 `launchd` 就报权限拒绝、读不到文件或外设静默无输入 | `launchd` 从 `/bin/bash` 拉起的子进程不继承交互终端的 TCC 隐私授权（桌面/文稿/麦克风/辅助功能） | 代码仓避开 `~/Desktop`、`~/Documents`、`~/Downloads`（推荐 `~/Projects`）；或提供授权终端内 `--daemon` 常驻循环模式 |
| **3. 异常断电留下的进程死锁** | 重启后持久化浏览器报 `ProcessSingleton` / `Profile in use` 无法启动 | 非正常退出导致持久化目录残留 `SingletonLock`（指向已死 PID 的符号链接） | 启动浏览器前检查 `SingletonLock` 指向的 PID，确认进程已消亡后自动清理死锁文件；存活进程绝不误删 |
| **4. 多入口并发撞车** | 休眠唤醒补跑、手动执行与守护进程同时写入同一数据/浏览器目录 | `StartCalendarInterval` 在设备醒来时会补跑错过的任务，易与手动/守护执行重叠 | 使用非阻塞 `fcntl.flock`（`LOCK_EX \| LOCK_NB`）互斥锁文件，检测到活跃实例时安全跳过 |
| **5. 注销登录丢失图形会话** | 重启或切用户后 GUI 应用弹窗失败、系统钥匙串未解锁导致登录态丢失 | 退出登录（Logout）会销毁用户的 `gui/<uid>` 窗口服务与钥匙串解锁状态 | 保持当前账号桌面登录，日常仅使用锁屏（`Ctrl+Cmd+Q`）；配置 `pmset` 关闭休眠并开启断电自动重启 |
| **6. 日志写满磁盘与静默失败** | 跑几个月后日志占满硬盘，或任务其实已连续失效多天却无人知晓 | `launchd` 的 `StandardOutPath` / `StandardErrorPath` 无限追加；缺乏可观测心跳 | 业务内挂载 `RotatingFileHandler`（如 `2MB x 3` 并自动脱敏）；启动脚本截断超限重定向日志；原子写入 `heartbeat.json` |
| **7. 定时不准与单点失联** | 依赖外部 CI 定时经常排队延迟跨天，或本机断网停电后漏跑无感知 | 免费云端定时无 SLA；纯本机运行又缺少异地健康兜底 | 采用**“本机定时主执行 + 云端只读哨兵巡检”**双活架构：本机准点执行，云端仅做只读状态核对与告警 |
| **8. macOS `xpcproxy` 系统级死锁** | `launchctl print` 显示任务已加载，但到点不写日志、状态长期停留在 `state = xpcproxy` 且 `execs = 0` | macOS `backgroundtaskmanagementd` 校验某些第三方 Legacy Daemon（如更新器）时卡死，连带阻塞 `smd` 导致全机 `LaunchAgent` 无法 `exec()` | `--doctor` 主动检测 `state = xpcproxy` 并提示 `sudo killall -9 backgroundtaskmanagementd smd xpcproxy`；高可靠场景将 `--daemon` 错峰 3 分钟与 `launchd` 组成主备热备，通过 `heartbeat.json` + 账号/配置摘要实现**主路成功则备路零开销跳过、主路卡死则备路自动接管** |

---

## 2. 安全与卫生红线（Safety & Hygiene）

- **凭证隔离**：本地配置统一收口到 `.env`（`chmod 600`），并在 `.gitignore` 中屏蔽 `.env`、持久化浏览器目录（如 `.chrome_profile/`）、`logs/`、`*.log` 与系统临时文件（`.DS_Store`）。
- **日志强制脱敏**：控制台与滚动日志文件必须经过统一脱敏 Formatter（屏蔽 Cookie、Bearer Token、Webhook URL 密钥等），避免排查共享日志时泄露凭据。
- **不破坏真实环境**：绝不强制修改用户日常正在使用的浏览器默认目录（`~/Library/Application Support/...`），始终使用项目隔离的持久化子目录（按账号拆分为 `account_1`、`account_2`）。
- **不误杀存活进程**：清理 `SingletonLock` 前必须通过 `os.kill(pid, 0)` 校验进程是否存活；禁止使用宽泛的 `killall` / `pkill` 清理未知进程。
- **不关闭系统安全机制**：严禁通过关闭 SIP、Gatekeeper 或全局关闭系统安全防护来绕过 TCC，应通过合理的目录选址或授权终端 `--daemon` 合规运行。

---

## 3. 标准化六步落地工作流（6-Step Workflow）

详细代码片段与 Plist 模板见 [`references/pitfalls-and-templates.md`](references/pitfalls-and-templates.md)。

### Step 1：路径与电源基线检查（Pre-flight Audit）

1. 检查项目路径是否位于 `~/Desktop`、`~/Documents`、`~/Downloads` 等 TCC 受保护目录；若是，提示迁移至 `~/Projects/<project>` 或改用终端 `--daemon` 模式。
2. 检查电源管理参数：
   ```bash
   pmset -g | grep -E "sleep|displaysleep|autorestart"
   ```
   - 长期无人值守主机建议关闭系统休眠并开启断电自启：`sudo pmset -a sleep 0 autorestart 1`。
   - 若执行 GUI 浏览器任务且无外接显示器，建议保持用户桌面登录态（仅锁屏不注销），必要时配合 HDMI 虚拟显示器维持图形合成。

### Step 2：选择调度拓扑（`launchd` vs `--daemon` 双模式）

同时提供两种零改造切换的调度形态：

1. **模式 A：`launchd` LaunchAgent（默认推荐，开机登录后自动生效）**
   - Plist 必须声明 `<key>ProcessType</key><string>Interactive</string>`。
   - `ProgramArguments` 用 `/usr/bin/caffeinate -dims`（纯后台无 GUI 任务用 `-ims`）包裹启动脚本，执行结束自动释放电源锁。
   - `RunAtLoad` 设为 `false`，防止每次登录/重装配置时误触发额外执行。
   - 使用现代域命令注册：`launchctl bootout "gui/$(id -u)/<label>"` 后 `launchctl bootstrap "gui/$(id -u)" <plist>`（兼容回退 `launchctl load -w`）。

2. **模式 B：已授权终端 `--daemon` 守护循环（TCC / `xpcproxy` 死锁兜底 & 双保险热备）**
   - 当任务涉及敏感硬件（麦克风/摄像头）、受 `launchd` TCC 限制，或需要防范 `backgroundtaskmanagementd`/`smd` `xpcproxy` 死锁时，提供 `--daemon --at HH:MM` 模式在 `tmux` 或终端标签页常驻。
   - 入口应持有独立非阻塞 `daemon.lock` 防止多标签页重复启动；平时静默休眠（每 30 秒检查时间窗且响应 `SIGINT`/`SIGTERM`），**仅在命中执行窗口时**热加载最新 `.env` 配置并按需拉起 `caffeinate` 与业务进程。
   - **主备错峰热备模式**：`launchd` 设为主路（如 `07:00`），`--daemon` 设为错峰备路（如 `07:03`）。备路唤醒时核对 `heartbeat.json` 中今日 `last_success_date`、`all_ok` 与无明文配置摘要：若主路已完成且配置未变则**零开销跳过**（不启浏览器、不重复推送）；若主路卡死或失败则自动接管补跑。

3. **可选双活增强（Local Primary + Cloud Read-Only Sentinel）**
   - 若项目同时接入了远程 CI（如 GitHub Actions），不要让云端与本机同时执行有副作用的写操作；应把本机设为唯一写执行器（如 `07:00`），云端延迟错峰（如 `07:37`）仅以 `readonly` 只读核对状态，异常时发强告警。

### Step 3：运行时防呆与可观测加固（Runtime Hardening）

在程序主入口与持久化浏览器启动层内建 4 项防御：

1. **进程互斥锁**：通过 `fcntl.flock(..., LOCK_EX | LOCK_NB)` 锁定 `logs/<app>.lock`，并发冲突时记录告警并优雅退出。
2. **残留死锁自愈**：调用 `launch_persistent_context` 前解析 `SingletonLock` 符号链接中的 PID，仅在 `ProcessLookupError` 时清理 `SingletonLock` / `SingletonCookie` / `SingletonSocket`。
3. **滚动脱敏日志 + 重定向截断**：Python 层使用 `RotatingFileHandler`（`maxBytes=2MB, backupCount=3`）+ 脱敏 Formatter；Shell 包装脚本启动前检查 `launchd.out.log` / `launchd.err.log`，超过 5MB 自动截断保留尾部。
4. **原子心跳落盘**：每次运行结束（及守护态待机切换时）通过“写临时文件 + `os.replace()`”原子更新 `logs/heartbeat.json`，记录 `timestamp`、`status`、`last_success_date`、`next_run_at`。

### Step 4：一键部署与自检体检（Installer & `--doctor`）

交付 3 个幂等入口脚本：
- `install.sh`：自动建 `.venv`、装依赖、初始化 `.env`（`chmod 600`）、校验 TCC 路径、生成并加载 `LaunchAgent`。
- `run_local.sh`：统一封装环境变量、日志截断与 `--doctor` 体检入口。
- `uninstall.sh`：安全卸载 `LaunchAgent`，**保留** `.env`、日志与持久化数据目录。

`--doctor` 命令应一次检查并输出：
1. 项目路径是否避开 TCC 受限目录；
2. `.venv`、核心依赖与目标本地应用（如 `/Applications/Google Chrome.app`）是否就绪；
3. `launchctl print "gui/$(id -u)/<label>"` 加载状态与 `state = xpcproxy` 死锁检测，同时检查 `--daemon` 备路存活 PID；
4. `pmset -g` 的 `sleep` 与 `autorestart` 状态；
5. `logs/heartbeat.json` 最近运行状态与今日成功标记；
6. 核心单元测试回归结果。

### Step 5：部署后验证（Verification）

交付前务必验证：
1. `bash -n` 校验所有 `.sh` 脚本语法且具备可执行权限（`chmod +x`）；
2. 单元测试覆盖死锁清理（区分死 PID 与存活 PID）、`flock` 并发互斥、原子心跳写入、`--daemon` 单周期调度与双保险幂等跳过；
3. 在目标 Mac mini 上跑通 `./run_local.sh --doctor` 与一次真实单轮试跑（及必要时 `launchctl kickstart` 验证无终端继承的真实后台执行），确认 `logs/heartbeat.json` 状态健康且无未脱敏凭据落盘。

### Step 6：善后与彻底卸载交付（Decommissioning & Clean Teardown）

面向普通用户交付 Mac mini 自动化项目时，**不能只写安装指南，必须在 `README.md` 与 `uninstall.sh` 中补齐“彻底停用与清场善后”清单**，明确告知以下 5 类痕迹的清理边界与验证方式（模板见 [`references/pitfalls-and-templates.md`](references/pitfalls-and-templates.md)）：

1. **注销并移除系统定时任务（`LaunchAgent`）**：执行 `launchctl bootout`（兼容回退 `unload`）+ `rm -f ~/Library/LaunchAgents/<label>.plist` + `launchctl list | grep <keyword> || echo "已清理完毕"` 验证彻底卸载。
2. **停止终端常驻进程（如有 `--daemon`）**：提示在终端按 `Ctrl+C` 或精确按脚本路径 `pkill -f` / `kill <PID>` 终止，避免残留后台进程。
3. **项目目录与外置缓存清场**：说明哪些数据全部收口在仓库目录（`.env`、`.venv/`、`logs/`、`data/`、隔离浏览器 Profile）可随删除目录一并清除，且明确告知**不会影响系统日常浏览器或数据**；若使用了 Playwright 等全局缓存（如 `~/Library/Caches/ms-playwright`），单独提示按需清理。
4. **系统电源设置复原（可选）**：提醒曾执行过 `sudo pmset -a sleep 0 autorestart 1` 的用户，停用后可按需在「系统设置 → 能源」或用 `pmset` 恢复默认休眠策略。
5. **联动云端资源关闭（如有双活 CI）**：提醒在 GitHub Actions 中禁用对应 workflow（`Disable workflow`）并按需删除仓库 Secrets / Variables，防止停用本地后仍持续收到云端告警推送。
