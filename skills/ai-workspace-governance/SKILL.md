---
name: ai-workspace-governance
description: Audit, synchronize, and govern local multi-vendor AI agent configurations (Antigravity & Codex) across macOS, Linux, and Windows, covering Skills, MCP servers, Plugins, and Rules. Use when auditing context bloat, installing or routing new skills without polluting ~/.agents/skills, syncing latest skill versions between Antigravity and Codex, or cold-archiving unused skills/MCPs. Do NOT use for general coding tasks unrelated to agent configuration or context hygiene.
---

# AI Workspace & Context Governance (macOS / Linux / Windows)

Treat the LLM context window as **L1 Cache**, not disk storage. Every resident Skill, MCP server, and Plugin consumes prompt budget and dilutes attention.

## 1. Cross-Platform Topology & Isolation Rules

Use `~` as the canonical user home (`$HOME` on macOS/Linux, `%USERPROFILE%` on Windows).

| Role | Canonical Path (`macOS / Linux` & `Windows`) | Policy |
| :--- | :--- | :--- |
| **Antigravity (Primary Dev)** | `~/.gemini/config/skills` | **Single Global Pool** for active dev skills (keep <= 25). Avoid scattered project-level `.agents/skills` unless explicitly required for team Git sharing. |
| **Antigravity Cold Archive** | `~/.gemini/config/skills_archived` | Cold storage for disabled/redundant skills. Always **Move** here instead of hard-deleting. |
| **Antigravity MCP & Plugins** | `~/.gemini/config/mcp_config.json`, `~/.gemini/config/plugins/` | Disable unused plugins in Plugins Manager; keep MCP servers minimal. |
| **Codex (General / Writing / Side)** | `~/.codex/skills`, `~/.codex/config.toml` | Independent pool for Codex-specific or non-dev workflows. Never let Codex workflows leak into Antigravity. |
| **Quarantine Zone (KEEP EMPTY)** | `~/.agents/skills` | **MUST remain 0 skills.** Installers like `npx skills add` write here by default and cross-pollute both Antigravity and Codex. Immediately route out after install. |

## 2. Four-Layer Extension Decision Matrix

Before adding any capability, place it in the right layer:

1. **Global Rules (`user_rules` / `AGENTS.md`)**: Always-on behavioral constraints, safety redlines, code style, communication preferences. Keep ultra-short (< 1 page).
2. **Skills (`SKILL.md`)**: On-demand domain SOPs, project conventions, debugging workflows. Only loaded into context when triggered. **Max 1 primary skill per overlapping domain** (e.g., 1 primary UI aesthetic skill).
3. **MCP Servers**: Live external state, authenticated APIs, or stateful tools that local CLI/scripts cannot cleanly replace. Avoid installing MCPs that duplicate built-in browser/shell capabilities.
4. **Plugins**: Bundled multi-skill/tool packs. Keep only actively used bundles enabled; disable idle packs to cut tool/skill injection noise.

## 3. Platform-Specific Pitfalls (macOS / Linux vs Windows)

- **Symlink Dereferencing (Critical on macOS/Linux)**: CLI installers on macOS/Linux frequently symlink `~/.gemini/config/skills/<name>` or `~/.codex/skills/<name>` to `~/.agents/skills/<name>`. Before clearing `~/.agents/skills`, **always inspect for symlinks** (`find ... -maxdepth 1 -type l` on macOS/Linux; `ReparsePoint` attribute in PowerShell on Windows). Materialize symlinks into real directories (`cp -RL`) before moving/archiving the quarantine target to prevent dangling links.
- **Line-Ending Normalization (CRLF vs LF)**: When syncing skills across macOS and Windows via Git, raw file hashes may differ solely due to CRLF/LF. Normalize line endings (or compare with `git diff --ignore-cr-at-eol`) before declaring version drift.
- **macOS Metadata Noise**: Ignore `.DS_Store` and AppleDouble `._*` files when counting directories or comparing skill folders.
- **Shell Tooling**:
  - **macOS / Linux (`zsh` / `bash`)**: Use `shasum -a 256` (macOS) / `sha256sum` (Linux), `stat -f %m` (macOS) / `stat -c %Y` (Linux), `mv`, `cp -RL`.
  - **Windows (`PowerShell 5.1+`)**: Use `Get-FileHash -Algorithm SHA256`, `(Get-Item ...).LastWriteTime`, `Move-Item`, `Copy-Item -Recurse -Force`.

## 4. Standard Workflows

### Workflow A: Context & Hygiene Audit (Monthly or When Feeling Bloated)
Run a read-only scan to verify:
1. `~/.agents/skills` count == **0** (no cross-tool leakage; verify no active symlinks point into it first).
2. `<workspace>/.agents/skills` count == **0** (unless explicitly team-shared).
3. `~/.gemini/config/skills` count <= **25**; flag overlapping domains (UI, OCR, browser, reverse engineering).
4. Compare `SKILL.md` content (LF-normalized) & mtime across `~/.gemini/config/skills` and `~/.codex/skills` for shared skills to catch version drift.
5. Inspect enabled Plugins & `mcp_config.json` / `config.toml` for unused servers.

### Workflow B: Safe Skill Installation & Routing
When installing a new skill (via `find-skills`, `npx skills add`, or manual authoring):
1. **Check overlap**: Does an existing skill already cover this? If yes, merge or cold-archive the old one.
2. **Route by vendor role**:
   - Core engineering / frontend / primary dev -> `~/.gemini/config/skills/<name>`
   - Writing / general / Codex-only -> `~/.codex/skills/<name>`
   - Both need it -> Copy independent real directories to both canonical dirs; **never** symlink to or leave files in `~/.agents/skills`.
3. **Purge quarantine**: If an installer wrote to `~/.agents/skills`, dereference any symlinks and move it out immediately.

### Workflow C: Version Sync (Antigravity <-> Codex & Remote Repo)
When a skill is updated in one tool and needed in the other or in a public Git repo:
1. Compare `SKILL.md` (ignoring CRLF/LF differences) and modification times between both local directories.
2. Sync only the **newer** version to the target canonical directory (never blindly overwrite newer edits with older copies).
3. Before pushing to a public skills repository, strip any machine-specific absolute paths, usernames, internal URLs, or secrets.

### Workflow D: Cold Archive (Zero-Loss Slimming)
Never hard-delete working skills unless explicitly confirmed:
1. Move unused Antigravity skills to `~/.gemini/config/skills_archived/<name>`.
2. Re-enable later by moving the folder back into `~/.gemini/config/skills/`.

## 5. Context Budget Guardrails
- **Skill Frontmatter**: `description` must state *exact trigger conditions* and *negative boundaries* ("Do NOT use for...") to prevent false activation.
- **Session Hygiene**: Start a fresh conversation when switching domains; use `agent-handoff-workflow` (`HANDOFF.md`) when context grows long rather than dragging stale tool outputs across phases.
- **Safety Boundary**: Moving or deleting directories outside the active workspace requires explicit user confirmation (or outputting a ready-to-run shell snippet when not pre-authorized).
