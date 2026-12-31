---
name: windows-gitbash-zsh-setup
description: Deploy, migrate, audit, and optimize a macOS/Linux-style Zsh + Oh My Zsh + syntax highlighting + autosuggestions terminal environment on Windows using Git for Windows (Git Bash / MSYS2) without WSL. Use when a user wants to make Windows Git Bash / VS Code / Antigravity / Cursor integrated terminal look and behave like macOS/Linux Zsh, reproduce this setup on a new Windows machine, or troubleshoot slow Zsh startup, broken PATH/Conda hooks, or plugin conflicts in Git Bash. Do NOT use for native WSL2 Linux distributions or PowerShell Oh My Posh / Starship theming.
---

# Windows Git Bash + Zsh (Oh My Zsh) Setup & Optimization

Build a native, zero-WSL, macOS/Linux-style terminal experience on Windows by grafting MSYS2 `zsh` onto Git for Windows (`Git Bash`), layering **Oh My Zsh**, **zsh-autosuggestions**, and **zsh-syntax-highlighting**, and avoiding the classic Windows MSYS2 startup and shell-integration traps.

## 1. Architecture Overview

| Layer | Component | Responsibility |
| :--- | :--- | :--- |
| **1. IDE / Terminal Host** | VS Code / Antigravity / Cursor / Windows Terminal | Launches `Git Bash` (`<GIT_DIR>\bin\bash.exe`) as default profile |
| **2. Safe Shell Handoff** | `~/.bashrc` (bottom) | Exports base `PATH`, then runs `exec zsh` **only** for interactive human TTYs |
| **3. Zsh Binary (MSYS2)** | MSYS2 `zsh` package (`usr/` + `etc/`) | Extracted directly into `<GIT_DIR>` (default `C:\Program Files\Git\`) |
| **4. UX & Highlighting** | Oh My Zsh (`robbyrussell`) + 2 custom plugins | Git branch/dirty prompt (`➜`), real-time command syntax highlighting, gray history autosuggestions |

---

## 2. Clean Deployment Playbook (New Windows Machine)

### Step 1: Install Git for Windows & Set IDE Default Terminal
Install Git for Windows (x64), then set the IDE integrated terminal default profile in `settings.json`:

```json
{
  "terminal.integrated.defaultProfile.windows": "Git Bash"
}
```

### Step 2: Graft MSYS2 Zsh into Git for Windows
Git for Windows uses the MSYS2 runtime (`msys-2.0.dll`) but does not bundle `zsh.exe`.

1. Download the latest MSYS2 `zsh` x86_64 package (`zsh-<ver>-x86_64.pkg.tar.zst`) from:
   `https://packages.msys2.org/package/zsh?repo=msys&variant=x86_64`
2. Extract the archive (using PeaZip, 7-Zip-zstd, or `tar --zstd -xf`) and merge its `etc/` and `usr/` directories directly into `<GIT_DIR>` (e.g., `C:\Program Files\Git\`).
   - Key files added: `usr/bin/zsh.exe`, `usr/bin/msys-zsh-*.dll`, `usr/lib/zsh/`, `usr/share/zsh/`, `etc/zsh/`.
3. Verify inside Git Bash:
   ```bash
   zsh --version
   ```

### Step 3: Install Oh My Zsh
Launch `zsh` inside Git Bash and run:

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

### Step 4: Install Highlighting & Autosuggestions into `custom/plugins/`
Always clone third-party plugins into `${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/` (never into `~/.oh-my-zsh/plugins/`, which dirties the Oh My Zsh Git repo and breaks clean `omz update`):

```bash
ZSH_CUSTOM="${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}"
git clone https://github.com/zsh-users/zsh-autosuggestions "$ZSH_CUSTOM/plugins/zsh-autosuggestions"
git clone https://github.com/zsh-users/zsh-syntax-highlighting "$ZSH_CUSTOM/plugins/zsh-syntax-highlighting"
```

### Step 5: Configure `~/.zshrc` (Ordering + Lazy Conda)
1. Set theme (macOS classic):
   ```zsh
   ZSH_THEME="robbyrussell"
   ```
2. Set `plugins` — **no duplicates**, and **`zsh-syntax-highlighting` MUST be last** (required by its ZLE widget hooks):
   ```zsh
   plugins=(git jsontools zsh-autosuggestions zsh-syntax-highlighting)
   ```
3. If using Conda/Miniconda on Windows, **lazy-load** it instead of eager `eval "$(conda.exe shell.zsh hook)"` (eager init adds ~1.1s–1.8s on every terminal open under MSYS2):
   ```zsh
   # Lazy-load conda to avoid ~1s+ startup latency on Windows Git Bash/Zsh.
   if [ -f '<CONDA_EXE_POSIX_PATH>' ]; then
       conda() {
           unset -f conda
           eval "$('<CONDA_EXE_POSIX_PATH>' 'shell.zsh' 'hook')"
           conda "$@"
       }
   fi
   ```
4. If pinning a default Python venv, prepend it to `PATH` **after** the Conda block using an idempotent guard:
   ```zsh
   case ":$PATH:" in
     *:<VENV_SCRIPTS_POSIX_PATH>:*) ;;
     *) export PATH="<VENV_SCRIPTS_POSIX_PATH>:$PATH" ;;
   esac
   hash -r 2>/dev/null || true
   ```

### Step 6: Configure Safe Bash → Zsh Handoff in `~/.bashrc`
Place the handoff at the **very bottom** of `~/.bashrc` (after any `PATH` exports), guarded for interactive TTYs and non-agent shells:

```bash
# Launch Zsh for interactive terminals after PATH is initialized.
if [ -t 1 ] && [ -z "${ANTIGRAVITY_AGENT:-}" ]; then
  case "$-" in
    *i*) exec zsh ;;
  esac
fi
```

Why `exec zsh` with guards instead of bare `zsh` on line 1:
- **Zero truncated lines**: Everything above it in `~/.bashrc` executes and exports into `zsh`.
- **Single `exit`**: `exec` replaces `bash` instead of nesting `bash -> zsh` (no double `exit` needed).
- **Safe for scripts & IDE agents**: Non-interactive `bash -c ...` and automated agent shells stay in `bash` without breaking shell integration.

---

## 3. Troubleshooting & Performance Audit Checklist

When auditing an existing Windows Git Bash + Zsh setup, check these 5 common defects:

| Defect | Symptom | Fix |
| :--- | :--- | :--- |
| Bare `zsh` at line 1 of `~/.bashrc` | Lines below it never run; double `exit` required; breaks `bash -c` | Move to bottom as `if [ -t 1 ] && [ -z "${ANTIGRAVITY_AGENT:-}" ]; then case "$-" in *i*) exec zsh ;; esac; fi` |
| Eager `conda.exe shell.zsh hook` in `~/.zshrc` | Terminal takes 2.5s–4s+ to open | Replace with lazy-load `conda()` shim (~1.2s startup) |
| Duplicate or misordered `zsh-syntax-highlighting` | Slower startup or broken highlight refresh with autosuggestions | Deduplicate and place `zsh-syntax-highlighting` last in `plugins=(...)` |
| Plugins cloned into `~/.oh-my-zsh/plugins/` | `git -C ~/.oh-my-zsh status` shows untracked `?? plugins/...` | Move folders to `~/.oh-my-zsh/custom/plugins/` |
| Running `Git\usr\bin\zsh.exe` directly from PowerShell | `command not found: mkdir / cygpath / rm` | Always launch via `Git\bin\bash.exe` (or prepend `<GIT_DIR>\usr\bin` to `PATH`) |

---

## 4. Verification & Startup Benchmark

Run from PowerShell to validate syntax, non-interactive Bash, interactive Zsh plugins, lazy Conda, and startup latency:

```powershell
# 1. Syntax check
& "C:\Program Files\Git\usr\bin\bash.exe" -n "$HOME/.bashrc"
& "C:\Program Files\Git\usr\bin\zsh.exe"  -n "$HOME/.zshrc"

# 2. Non-interactive Bash check (must not hang or enter zsh)
& "C:\Program Files\Git\bin\bash.exe" -c 'source ~/.bashrc; echo "BASH_OK"; which python'

# 3. Interactive Zsh plugin + highlight + autosuggest verification
@'
DISABLE_AUTO_UPDATE=true zsh -i -c 'echo "PLUGINS: $plugins"; echo "THEME: $ZSH_THEME"; typeset -f _zsh_highlight >/dev/null && echo "HIGHLIGHT_OK"; typeset -f _zsh_autosuggest_start >/dev/null && echo "AUTOSUGGEST_OK"' </dev/null
'@ | & "C:\Program Files\Git\bin\bash.exe"

# 4. Startup latency benchmark (3 runs)
1..3 | ForEach-Object {
  $sw = [System.Diagnostics.Stopwatch]::StartNew()
  & "C:\Program Files\Git\bin\bash.exe" -c 'DISABLE_AUTO_UPDATE=true zsh -i -c "exit" </dev/null'
  $sw.Stop()
  "Run ${_}: $($sw.ElapsedMilliseconds) ms"
}

# 5. Oh My Zsh repo cleanliness
git -C "$HOME\.oh-my-zsh" status --short
```
