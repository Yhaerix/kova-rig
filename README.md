# kova-rig

> Minimal, tool-agnostic **Harness Engineering** starter kit for any AI-assisted workspace.

Turn AI coding agents from lucky guessers into reliable, verifiable collaborators by putting **clear boundaries** (`AGENTS.md` + `docs/`) and **real verification gates** in place before writing application code.

---

## Quick Start

### Option 1 — Use as a GitHub Template (Recommended)
Click **Use this template** → **Create a new repository**, clone it, and open it in your AI IDE (Antigravity, Cursor, Claude Code, Codex, Windsurf).

### Option 2 — Clone Directly
```bash
git clone https://github.com/Yhaerix/kova-rig.git my-project
cd my-project
```

### Option 3 — Let Your AI Agent Set It Up
Open this folder in any AI coding agent and send:
```text
Follow kova.md to set up Harness Engineering for this workspace. Ask me a few quick questions first and do not write application code until I approve the foundation docs.
```

---

## What's Included

```text
kova-rig/
├── AGENTS.md              # Root contract: rules, 5-step execution loop, quality gates
├── kova.md                # Interactive AI bootstrap guide
└── docs/
    ├── ARCHITECTURE.md    # Stack, folder layout, data flow, and non-goals
    └── VERIFICATION.md    # Required build, test, and runtime checks before "done"
```
