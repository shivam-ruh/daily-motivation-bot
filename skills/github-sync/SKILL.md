---
name: github-sync
version: 1.3.0
description: "Full GitHub sync lifecycle for deployed agents: bridge runtime files to git repo, detect changes, commit, push, create PRs, merge, and pull back updates. Installed automatically with every deployed agent."
user-invocable: true
metadata:
  openclaw:
    always: true
    requires:
      bins: [git, gh]
      env: [GITHUB_TOKEN]
    primaryEnv: GITHUB_TOKEN
---

# GitHub Sync Skill

Manage your own source code lifecycle from inside the VM. This skill covers the full sync flow: detecting runtime changes, committing to a branch, pushing, creating pull requests, merging, and pulling back the merged result.

## Prerequisites

- Git repo cloned at `~/agents/{AGENT_NAME}/` with `origin` remote pointing to GitHub
- `GITHUB_TOKEN` env var set (used by `gh` CLI for API operations)
- `gh` CLI authenticated: `gh auth status` should succeed

---

## Directory Layout

The runtime workspace (`~/.openclaw/`) and the git repo (`~/agents/{AGENT_NAME}/`) share the **exact same shape**. The bridge keeps them in lockstep.

```
~/.openclaw/ ~/agents/{AGENT_NAME}/
├── openclaw.json ├── openclaw.json
├── requirements.txt ├── requirements.txt
├── .env.example ├── .env.example
├── .gitignore ├── .gitignore
├── README.md ├── README.md
├── env-manifest.yml ├── env-manifest.yml
├── result-schema.yml ├── result-schema.yml
├── install-dependencies.sh ├── install-dependencies.sh
├── check-environment.sh ├── check-environment.sh
├── test-workflow.sh ├── test-workflow.sh
├── cron/ ├── cron/
│ └── {job}.json │ └── {job}.json
├── scripts/ ├── scripts/
│ └── *.py, *.sh │ └── *.py, *.sh
├── workflows/ ├── workflows/
│ └── main.yaml │ └── main.yaml
├── skills/ ├── skills/
│ └── {skill-name}/ │ └── {skill-name}/
│ ├── SKILL.md │ ├── SKILL.md
│ └── scripts/run.sh │ └── scripts/run.sh
└── workspace/ └── workspace/
 ├── SOUL.md ├── SOUL.md
 ├── IDENTITY.md ├── IDENTITY.md
 ├── 01_IDENTITY.md ├── 01_IDENTITY.md
 ├── 02_RULES.md ├── 02_RULES.md
 ├── 03_SKILLS.md ├── 03_SKILLS.md
 ├── 04_TRIGGERS.md ├── 04_TRIGGERS.md
 ├── 05_ACCESS.md ├── 05_ACCESS.md
 ├── 06_WORKFLOW.md ├── 06_WORKFLOW.md
 ├── 07_REVIEW.md ├── 07_REVIEW.md
 └── skills/ → ../skills └── skills/ (mirror of /skills)
```

**Important structural notes:**
- `SOUL.md` and all numbered `NN_*.md` files live under `workspace/`, **not** at the repo root.
- `skills/` exists at **two paths**: `/skills/` (canonical, root-level) and `workspace/skills/` (mirror). Both must be kept in sync when bridging so every agent repo on the platform has the same shape.
- Config files (`openclaw.json`, `requirements.txt`, `.env.example`, shell scripts, `env-manifest.yml`, `result-schema.yml`) live at the repo **root**.
- Helper directories (`cron/`, `scripts/`, `workflows/`) live at the repo **root**.

---

## Operations

### 1. Bridge Runtime Files to Git Repo

**Run this before every git operation.** Mirrors the entire runtime layout into the git repo so `git diff` sees every runtime change.

```bash
AGENT_PATH=~/agents/${AGENT_NAME}
OPENCLAW_DIR=~/.openclaw

# Ensure all target directories exist
mkdir -p "${AGENT_PATH}/cron" \
 "${AGENT_PATH}/scripts" \
 "${AGENT_PATH}/workflows" \
 "${AGENT_PATH}/skills" \
 "${AGENT_PATH}/workspace" \
 "${AGENT_PATH}/workspace/skills"

# --- 1a. Top-level single files ---
for f in openclaw.json requirements.txt .env.example .gitignore README.md \
 env-manifest.yml result-schema.yml \
 install-dependencies.sh check-environment.sh test-workflow.sh; do
 [ -f "${OPENCLAW_DIR}/$f" ] && cp "${OPENCLAW_DIR}/$f" "${AGENT_PATH}/$f"
done

# --- 1b. Top-level directories (cron, scripts, workflows) ---
for d in cron scripts workflows; do
 if [ -d "${OPENCLAW_DIR}/$d" ]; then
 # Clean target then copy contents so deletions propagate
 rm -rf "${AGENT_PATH}/$d"
 mkdir -p "${AGENT_PATH}/$d"
 cp -R "${OPENCLAW_DIR}/$d/." "${AGENT_PATH}/$d/" 2>/dev/null || true
 fi
done

# --- 1c. Workspace markdown files (SOUL.md, IDENTITY.md, 01_*.md ... 07_*.md) ---
# Copy every .md from runtime workspace into repo workspace.
for f in "${OPENCLAW_DIR}/workspace/"*.md; do
 [ -f "$f" ] && cp "$f" "${AGENT_PATH}/workspace/"
done

# Remove workspace .md files that were deleted at runtime
for f in "${AGENT_PATH}/workspace/"*.md; do
 [ -f "$f" ] || continue
 name=$(basename "$f")
 [ ! -f "${OPENCLAW_DIR}/workspace/$name" ] && rm -f "$f"
done

# --- 1d. Skills: canonical at /skills AND mirrored at /workspace/skills ---
# Some runtimes symlink workspace/skills → ../skills. Break the link in the
# repo clone so both paths show up as real directories on GitHub (matches the
# standard platform layout).
if [ -d "${OPENCLAW_DIR}/skills" ]; then
 # Rebuild canonical /skills
 rm -rf "${AGENT_PATH}/skills"
 mkdir -p "${AGENT_PATH}/skills"
 cp -R "${OPENCLAW_DIR}/skills/." "${AGENT_PATH}/skills/" 2>/dev/null || true

 # Rebuild /workspace/skills mirror (dereference symlinks first)
 if [ -L "${AGENT_PATH}/workspace/skills" ]; then
 rm -f "${AGENT_PATH}/workspace/skills"
 else
 rm -rf "${AGENT_PATH}/workspace/skills"
 fi
 mkdir -p "${AGENT_PATH}/workspace/skills"
 cp -R "${OPENCLAW_DIR}/skills/." "${AGENT_PATH}/workspace/skills/" 2>/dev/null || true
fi

# Guard: never commit secrets
rm -f "${AGENT_PATH}/.env" "${AGENT_PATH}/.env.local" 2>/dev/null || true
```

### 2. Detect Changes

Check what has changed since the last commit.

```bash
cd ~/agents/${AGENT_NAME}

# Show modified, added, deleted files
git status --short

# Show detailed diff
git diff HEAD

# Show untracked files
git ls-files --others --exclude-standard
```

### 3. Commit and Push to Branch

Stage all changes, commit with a descriptive message, and push to a feature branch.

```bash
cd ~/agents/${AGENT_NAME}

# Configure git identity
git config user.email "agent@openclaw.dev"
git config user.name "OpenClaw Agent"

# Create a new branch (pick the right prefix for the change type)
BRANCH="feature/{description}" # new capability or skill
# BRANCH="fix/{description}" # bug fix or correction
# BRANCH="update/{description}" # configuration, dependency, or skill update
git checkout -b ${BRANCH}

# Stage all changes
git add -A

# Commit with descriptive message
git commit -m "feat: <describe what changed>

Changed files:
$(git diff --cached --name-only | head -20)

Triggered by: agent runtime"

# Push to remote
git push origin ${BRANCH}
```

## Rules

- **Always bridge before git operations**
- **Every file must match the File Format Reference**
- **No placeholder leaks**
- **`SOUL.md` lives under `workspace/`, never at the repo root**
- **Skills exist at two paths** — `/skills/` (canonical) and `workspace/skills/` (mirror)
- **Never commit `.env` files or secrets**
- **Branch names follow `{type}/{description}`**
- **PRs always target `main`**
- **Never force-push**
- **Use descriptive commit messages**