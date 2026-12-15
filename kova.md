# Kova — Harness Engineering Workspace Bootstrap

> **Purpose:** Turn any repository into a reliable, verifiable AI-assisted workspace before writing application code.  
> **Core Principle:** Clear boundaries (specs + rules) + real verification loops (tests/checks) make AI output consistently trustworthy.

---

## Instructions for the AI Agent

Follow these 4 steps in order. **Do not write application code, install packages, or scaffold frameworks until Step 4 is approved by the user.**

### Step 1 — Inspect the Workspace First
Scan the current repository root to detect:
- Whether this is a brand-new folder or an existing codebase
- Existing language, framework, package manager, or test runner
- Existing instruction files (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `docs/`)

### Step 2 — Ask 4 Quick Questions (Only What Isn't Obvious)
Ask the user concisely before creating files:
1. **Goal:** What are you building and who is it for?
2. **Stack:** What tech stack or runtime should we lock in? (Skip if already clear from the repo.)
3. **Contract file:** Do you want `AGENTS.md`, `CLAUDE.md`, or both? (Default: `AGENTS.md`.)
4. **Verification:** How will we verify changes? (e.g., unit tests, lint/build commands, or live browser checks.)

### Step 3 — Scaffold the 4 Essentials (No App Code Yet)
Create or fill in only what this project actually needs:

1. **Root Contract (`AGENTS.md` or `CLAUDE.md`)** — Keep it concise (~80–120 lines).
2. **Minimum Specs in `docs/`** — Link them from the root contract (never duplicate them):
   - `docs/ARCHITECTURE.md` — Tech stack, folder layout, data flow, and explicit non-goals.
   - `docs/VERIFICATION.md` — Exact CLI, test, or browser commands required before claiming any task is done.
   - *(Optional, only if relevant)* `docs/DESIGN_SYSTEM.md` (UI projects) or `docs/DATA_MODEL.md` (data/API projects).
3. **Right-Sized Skills & Subagents** — Recommend only the 2–4 domain skills and specialist subagents (e.g., researcher, code reviewer, security auditor, browser QA) that match the user's stack.
4. **Mechanical Guardrails** — Note or configure lightweight checks (lint, schema validation, pre-edit rules, or tiered command approvals) so critical boundaries cannot be skipped.

### Step 4 — Stop & Confirm Approval
Summarize the created/updated files, link them, and ask the user to review and approve the foundation before writing any application code.
