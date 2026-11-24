---
name: git-private-backup-sync
description: Configure a secondary `backup` Git remote pointing to a newly created private GitHub repository and mirror all branches and tags without touching `origin`. Use when an existing Git repository (with an internal or primary `origin`) needs a private GitHub backup remote, optional custom/sanitized repository naming, SSH host alias reuse, and full-branch/tag synchronization.
---

# Git Private Backup Sync

Attach an independent `backup` remote (backed by a new private GitHub repository) to an existing Git project and synchronize all branches and tags without modifying `origin` or rewriting history.

## Safety Rules

- **Never modify or overwrite `origin`** or any existing tracking branch configuration.
- **Always create the backup repository as `--private`** unless the user explicitly specifies otherwise.
- **Never expose secrets, tokens, private keys, or internal URLs/credentials** in commit messages, repository descriptions, or logs.
- **Never force-push (`--force`)** or overwrite an existing non-empty GitHub repository without explicit user confirmation.
- **Confirm repository absence** before creation; treat authentication or network errors as blockers, not absence.

## Workflow

### 1. Inspect Local Repository & Existing Remotes

From the target repository root:

```bash
git status -sb
git remote -v
git branch -a
```

- Verify `backup` remote does not already exist. If `backup` already exists, stop and inspect its URL before making any change.
- Confirm the working tree state. Do not auto-commit unrelated dirty changes unless the user asks.

### 2. Detect SSH Host Alias & Verify GitHub CLI

1. Check GitHub CLI authentication:

```bash
command -v gh
gh auth status
```

If `gh` is missing or unauthenticated, stop and ask the user to install or run `gh auth login`.

2. Resolve the authenticated GitHub owner cleanly:

```bash
gh api user --jq .login
```

3. Determine the remote protocol / SSH host alias:
   - If the user references another local repository as a template, inspect its `backup` remote URL (`git -C <ref-repo> remote get-url backup`) to reuse the same SSH host alias pattern (for example, `git@<ssh-host-alias>:<owner>/<repo>.git`).
   - Otherwise, use standard SSH (`git@github.com:<owner>/<repo>.git`) or HTTPS (`https://github.com/<owner>/<repo>.git`) matching the user's environment.

### 3. Choose Repository Name & Create Private GitHub Repo

1. Choose a valid repository name:
   - Use the user-provided name if specified.
   - If the user asks for a name distinct from the original project (e.g., for neutral/sanitized backup naming), pick a concise, neutral slug (e.g., `<domain>-ops-hub` or `<project>-mirror`).
2. Check whether `<owner>/<backup-repo>` already exists:

```bash
gh repo view <owner>/<backup-repo> --json nameWithOwner,isPrivate,url
```

   - If it exists, stop and confirm with the user before attaching it.
3. Create the private repository (without altering `origin`):

```bash
gh repo create <owner>/<backup-repo> --private --description "Private backup repository"
```

### 4. Attach `backup` Remote & Sync All Branches and Tags

Add the `backup` remote and push all local branches and tags:

```bash
git remote add backup <remote-url>
git push backup --all
git push backup --tags
```

- Using `git remote add backup ...` keeps `origin` untouched as the primary remote.
- Do not pass `-u` / `--set-upstream` so local branches keep tracking `origin`.

### 5. Verify & Report

Run decisive verification checks:

```bash
git remote -v
git ls-remote --heads backup
```

Report concisely to the user:
- Private repository URL and visibility (`Private`).
- Configured `origin` and `backup` remotes.
- List of synchronized branches and tags.
- One-line command for future incremental sync:

```bash
git push backup --all && git push backup --tags
```
