---
name: python-ide-debug-aligner
description: Diagnose and fix Python Run/Debug failures in VS Code, Antigravity, or Cursor when the same script or test runs normally in PyCharm. Use when encountering ModuleNotFoundError, FileNotFoundError, No such file or directory, wrong auto-selected Python/Conda/venv interpreter, missing PYTHONPATH (ADD_CONTENT_ROOTS), CWD mismatch, or Windows Git Bash path escaping issues during debugging.
---

# Python IDE Debug Aligner（PyCharm 与 VS Code / Antigravity / Cursor 调试链路对齐工作流）

本技能用于系统性排查并修复 **“同一个 Python 脚本或单测在 PyCharm 中点击 Run/Debug 能正常运行，但在 VS Code / Antigravity / Cursor 中运行或调试却报依赖缺失（`ModuleNotFoundError`）、文件不存在（`FileNotFoundError` / `No such file or directory`）或环境错乱”** 的问题。

---

## 1. 五维根因诊断矩阵（PyCharm vs VS Code 系 IDE 机制差异）

在多 Python 环境（系统多版本 Python、Miniconda/Anaconda、多套 `venv`）与跨 IDE 协作场景下，报错通常并非真正缺少依赖，而是两类 IDE 的调度链路默认行为存在以下 5 个维度的差异：

| 维度 | PyCharm 默认行为 | VS Code / Antigravity / Cursor 默认行为 | 典型报错现象 |
| :--- | :--- | :--- | :--- |
| **1. 解释器绑定与缓存** | 在 `.idea/misc.xml`（`project-jdk-name`）与全局 `jdk.table.xml` 中显式锁定项目专用 SDK。 | 无 `.vscode/settings.json` 时，`ms-python.python` 按版本号启发式自动选择**最高版本全局裸 Python**（如 Python 3.13），并缓存在 `workspaceStorage/<hash>/state.vscdb` 中。 | `ModuleNotFoundError: No module named 'xxx'`（第三方库找不到） |
| **2. `PYTHONPATH` 注入** | 默认启用 `ADD_CONTENT_ROOTS=true` 与 `ADD_SOURCE_ROOTS=true`，自动将项目根目录及 Source Folders 注入 `PYTHONPATH`。 | 默认**不**将 `${workspaceFolder}` 注入 `PYTHONPATH`。 | 子目录脚本执行 `from <root_pkg>... import ...` 时报 `ModuleNotFoundError` |
| **3. Windows 终端 Shell 转义** | 直接由 IDE 进程通过 OS API 拉起 Python 子进程，不经过交互式 Shell 解析命令行。 | 点击右上角 `Run/Debug Python File` 或 `"console": "integratedTerminal"` 时，会把命令发给默认集成终端。若默认终端设为 **Git Bash**，Windows 反斜杠 `\` 会被当作转义符吞掉，或带空格路径（`Program Files`）断词错误。 | `bash: ...: No such file or directory` 或路径粘连找不到文件 |
| **4. 工作目录（`cwd`）基准** | 单文件临时配置默认以**脚本所在目录**（`$FileDir$`）为 `WORKING_DIRECTORY`；Unittest 或固定配置可能以项目根目录为准。 | `launch.json` 默认以**工作区根目录**（`${workspaceFolder}`）为 `cwd`。 | 代码中读取相对路径资源（如 `open("tips/a.png")` vs `open("pkg/tips/a.png")`）报 `FileNotFoundError` |
| **5. 测试框架发现机制** | 在 `.idea/<module>.iml`（`PROJECT_TEST_RUNNER`）中绑定 `Unittests` 或 `pytest` 并自动挂载根目录。 | 需在 `.vscode/settings.json` 显式开启 `python.testing.unittestEnabled` 或 `pytestEnabled` 并对齐 `python.testing.cwd`。 | 行号旁无绿色测试箭头，或点击测试箭头报脱离包上下文导入错误 |

---

## 2. 安全边界（Safety Boundary）

- **只读优先**：先读取 `.idea/`、`.vscode/` 与 IDE 状态库定位根因，严禁盲目执行 `pip install` 污染全局裸 Python 环境。
- **不改业务代码**：严禁为了迁就 IDE 配置而在业务源码中硬编码绝对路径或随意插入 `sys.path.append`。
- **Git 卫生保护**：写入 `.vscode/settings.json` 与 `.vscode/launch.json` 前，确认 `.gitignore` 是否已忽略 `.vscode/`；若团队仓库刻意跟踪 `.vscode/`，需遵循仓库既有约定。

---

## 3. 标准化四步诊断与修复工作流（4-Step Workflow）

### Step 1：提取 PyCharm 真实运行基线（Extract PyCharm Baseline）

如果项目存在 `.idea/` 目录，直接读取以下文件获取 PyCharm 能正常运行的“黄金参数”：

1. **项目级 SDK 名称与 Test Runner**：
   - 读取 `.idea/misc.xml` 中的 `project-jdk-name`（例如 `Python 3.8` 或某个 Conda/venv 名称）。
   - 读取 `.idea/*.iml` 中的 `jdkName`、`sourceFolder` 以及 `PROJECT_TEST_RUNNER`（如 `Unittests`）。
   - 读取 `.idea/workspace.xml` 中的 `<component name="RunManager">`，查看历史运行配置的 `WORKING_DIRECTORY`、`ADD_CONTENT_ROOTS`、`ADD_SOURCE_ROOTS` 与 `<envs>`。
2. **解析 SDK 名称对应的真实 `python.exe` 绝对路径**：
   ```powershell
   # Windows: 从 JetBrains 全局 jdk.table.xml 中提取所有已注册的 Python SDK 名称与 homePath
   Get-Content "$env:APPDATA\JetBrains\PyCharm*\options\jdk.table.xml" -ErrorAction SilentlyContinue |
     Select-String -Pattern '<name value=|<homePath value=' -Context 0,1
   ```

### Step 2：盘点本机多套 Python 环境并探针验证（Probe Local Interpreters）

当没有 `.idea/` 或需交叉验证时，盘点本机所有可用解释器并对目标脚本执行非侵入式导入/运行验证：

```powershell
# 1. 列出 PATH、py 启动器、Conda 及常见虚拟环境目录中的解释器
where.exe python 2>$null
py -0p 2>$null
conda info --envs 2>$null
Get-ChildItem "$env:USERPROFILE\.venvs\*\Scripts\python.exe", "$env:USERPROFILE\venv*\Scripts\python.exe" -ErrorAction SilentlyContinue | Select-Object FullName
```

使用候选解释器直接从项目根目录运行目标测试或导入探针，确认哪个解释器已装齐项目依赖。

### Step 3：核查 VS Code / Antigravity / Cursor 当前状态与终端隐患（Inspect Target IDE State）

检查目标 IDE 的全局设置与当前工作区的 SQLite 状态库（`state.vscdb`），定位为何选错环境或终端报错：

```powershell
# 1. 检查全局默认终端（如是否设为 Git Bash）
# 将 <IDE_NAME> 替换为 Antigravity、Code 或 Cursor
Get-Content "$env:APPDATA\<IDE_NAME>\User\settings.json" -ErrorAction SilentlyContinue

# 2. 检查当前工作区在 state.vscdb 中缓存的自动选择解释器
Get-ChildItem "$env:APPDATA\<IDE_NAME>\User\workspaceStorage\*\workspace.json" -ErrorAction SilentlyContinue | ForEach-Object {
    $c = Get-Content $_.FullName -Raw
    if ($c -match "<project_folder_name>") {
        $db = Join-Path $_.DirectoryName "state.vscdb"
        Write-Host "Workspace DB: $db"
    }
}
```

可用 Python `sqlite3` 只读查询 `state.vscdb` 中的 `ItemTable`（`key LIKE '%python%'`），检查 `autoSelectedWorkspacePythonInterpreter-*` 是否指向了错误的全局裸环境。

> **关键机制陷阱**：
> 一旦 `workspaceStorage/<hash>/state.vscdb` 已经缓存了某个解释器，仅在 `.vscode/settings.json` 中设置 `"python.defaultInterpreterPath"` **可能不会自动覆盖状态栏已缓存的解释器**。
> 因此必须在 `.vscode/launch.json` 中**显式写入 `"python": "${config:python.defaultInterpreterPath}"`**，才能保证按 `F5` 调试时 100% 强制使用指定解释器。

### Step 4：生成对齐 PyCharm 的 `.vscode` 配置文件（Apply Surgical Configuration）

在项目根目录创建或更新 `.vscode/settings.json` 与 `.vscode/launch.json`（路径统一使用正斜杠 `/` 以避免跨 Shell 转义问题）：

#### 1. `.vscode/settings.json` 标准模板

```json
{
    "python.defaultInterpreterPath": "C:/path/to/verified/python.exe",
    "python.terminal.activateEnvironment": false,
    "python.terminal.executeInFileDir": false,
    "terminal.integrated.env.windows": {
        "PYTHONPATH": "${workspaceFolder}"
    },
    "terminal.integrated.env.osx": {
        "PYTHONPATH": "${workspaceFolder}"
    },
    "terminal.integrated.env.linux": {
        "PYTHONPATH": "${workspaceFolder}"
    },
    "python.analysis.extraPaths": [
        "${workspaceFolder}"
    ],
    "python.testing.unittestEnabled": true,
    "python.testing.pytestEnabled": false,
    "python.testing.cwd": "${workspaceFolder}",
    "python.testing.unittestArgs": [
        "-v",
        "-s",
        ".",
        "-p",
        "test*.py"
    ]
}
```

*(注：若项目使用 `pytest`，则将 `pytestEnabled` 设为 `true`、`unittestEnabled` 设为 `false`。)*

#### 2. `.vscode/launch.json` 标准模板（兼顾根目录 CWD、脚本目录 CWD 与内置控制台）

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: 调试当前文件 (PyCharm同款内置控制台)",
            "type": "debugpy",
            "request": "launch",
            "python": "${config:python.defaultInterpreterPath}",
            "program": "${file}",
            "console": "internalConsole",
            "cwd": "${workspaceFolder}",
            "justMyCode": false,
            "env": {
                "PYTHONPATH": "${workspaceFolder};${fileDirname}",
                "PYTHONUNBUFFERED": "1"
            }
        },
        {
            "name": "Python: 调试当前文件 (以脚本所在目录为CWD)",
            "type": "debugpy",
            "request": "launch",
            "python": "${config:python.defaultInterpreterPath}",
            "program": "${file}",
            "console": "internalConsole",
            "cwd": "${fileDirname}",
            "justMyCode": false,
            "env": {
                "PYTHONPATH": "${workspaceFolder};${fileDirname}",
                "PYTHONUNBUFFERED": "1"
            }
        },
        {
            "name": "Python: 调试当前文件 (集成终端)",
            "type": "debugpy",
            "request": "launch",
            "python": "${config:python.defaultInterpreterPath}",
            "program": "${file}",
            "console": "integratedTerminal",
            "cwd": "${workspaceFolder}",
            "justMyCode": false,
            "env": {
                "PYTHONPATH": "${workspaceFolder};${fileDirname}",
                "PYTHONUNBUFFERED": "1"
            }
        }
    ]
}
```

*(注：在 macOS / Linux 下，将 `env.PYTHONPATH` 中的分号 `;` 替换为冒号 `:`。)*

---

## 4. 闭环验证与用户操作指引（Validation & Handoff Checklist）

完成配置后，必须执行以下验证并向用户交代清楚操作方式：

1. **命令行仿真验证**：使用锁定的 `python.exe`、相同的 `cwd` 和 `PYTHONPATH` 实际运行一次用户报错的脚本或测试，确保退出码为 `0`。
2. **Git 状态核查**：运行 `git status -s .vscode`，确认不会意外引入不该提交的本地路径配置。
3. **告知用户两步丝滑操作法**：
   - **直接按 `F5` 调试**：默认命中 `Python: 调试当前文件 (PyCharm同款内置控制台)`，由 `internalConsole` 直接输出到 **Debug Console（调试控制台）**，彻底绕过 Git Bash 转义问题，且强制绑定 `python.defaultInterpreterPath`。
   - **刷新状态栏缓存解释器**：按 `Ctrl+Shift+P`（macOS 为 `Cmd+Shift+P`）执行 `Python: Select Interpreter`，手动点选一次与 PyCharm 一致的解释器，以刷新 `state.vscdb` 缓存，使右上角运行按钮与单测行号旁的绿色按钮同步生效。
