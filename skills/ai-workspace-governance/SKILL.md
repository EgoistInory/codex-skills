---
name: ai-workspace-governance
description: Audit, synchronize, and govern local multi-vendor AI agent configurations (Antigravity & Codex) including Skills, MCP servers, Plugins, and Rules. Use when auditing context bloat, installing or routing new skills without polluting ~/.agents/skills, syncing latest skill versions between Antigravity and Codex, or cold-archiving unused skills/MCPs. Do NOT use for general coding tasks unrelated to agent configuration or context hygiene.
---

# AI Workspace & Context Governance

Treat the LLM context window as **L1 Cache**, not disk storage. Every resident Skill, MCP server, and Plugin consumes prompt budget and dilutes attention.

## 1. Local Topology & Isolation Rules

| Role | Canonical Path | Policy |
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

## 3. Standard Workflows

### Workflow A: Context & Hygiene Audit (Monthly or When Feeling Bloated)
Run a read-only scan to check:
1. `~/.agents/skills` count == **0** (no cross-tool leakage).
2. `<workspace>/.agents/skills` count == **0** (unless explicitly team-shared).
3. `~/.gemini/config/skills` count <= **25**; flag overlapping domains (UI, OCR, browser, reverse engineering).
4. Compare `SKILL.md` SHA-256 & `LastWriteTime` across `~/.gemini/config/skills` and `~/.codex/skills` for shared skills to catch version drift.
5. Inspect enabled Plugins & `mcp_config.json` / `config.toml` for unused servers.

### Workflow B: Safe Skill Installation & Routing
When installing a new skill (via `find-skills`, `npx skills add`, or manual authoring):
1. **Check overlap**: Does an existing skill already cover this? If yes, merge or archive the old one.
2. **Route by vendor role**:
   - Core engineering / frontend / primary dev -> `~/.gemini/config/skills/<name>`
   - Writing / general / Codex-only -> `~/.codex/skills/<name>`
   - Both need it -> Copy to both canonical dirs, **never** leave it in `~/.agents/skills`.
3. **Purge quarantine**: If an installer wrote to `~/.agents/skills`, move it out immediately.

### Workflow C: Version Sync (Antigravity <-> Codex)
When a skill is updated in one tool and needed in the other:
1. Compare `SKILL.md` SHA-256 and `LastWriteTime` between both directories.
2. Sync only the **newer** version to the target canonical directory (never blindly overwrite newer edits with older copies).
3. Report synced skill names and timestamps.

### Workflow D: Cold Archive (Zero-Loss Slimming)
Never hard-delete working skills unless explicitly confirmed:
1. Move unused Antigravity skills to `~/.gemini/config/skills_archived/<name>`.
2. Re-enable later by moving the folder back into `~/.gemini/config/skills/`.

## 4. Context Budget Guardrails
- **Skill Frontmatter**: `description` must state *exact trigger conditions* and *negative boundaries* ("Do NOT use for...") to prevent false activation.
- **Session Hygiene**: Start a fresh conversation when switching domains; use `agent-handoff-workflow` (`HANDOFF.md`) when context grows long rather than dragging stale tool outputs across phases.
- **Safety Boundary**: Moving or deleting directories outside the active workspace requires explicit user confirmation (or outputting a ready-to-run shell snippet when not pre-authorized).
