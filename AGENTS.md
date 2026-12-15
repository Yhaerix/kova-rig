# AGENTS.md — Workspace Harness Contract

> **Status:** Draft — review and approve before writing application code.  
> **Source:** Kova Harness Engineering Method (`kova-rig`)

---

## 1. Project Identity

- **Project:** <Project Name>
- **Goal:** <One-sentence description of what this repository solves>
- **Stack:** <Primary language / framework / runtime>

---

## 2. Harness Principles

1. **Progressive Disclosure:** Keep this root file concise and authoritative. Detailed specs live in `docs/` and are loaded on demand.
2. **Specs Before Code:** Lock in architecture and verification criteria before writing application code.
3. **Minimalism:** Prefer the smallest, cleanest change that satisfies the spec.

---

## 3. Non-Negotiable Operating Rules

1. **Read Before Acting:** Read `AGENTS.md` and the relevant `docs/*.md` before proposing or making edits.
2. **No Silent Assumptions:** If a requirement, stack choice, or edge case is unclear, stop and ask instead of guessing.
3. **Thin Slices:** Implement one small, verifiable slice at a time instead of large unreviewed rewrites.
4. **Keep Docs in Sync:** Any structural or contract change must update its corresponding doc in the same task.

---

## 4. Standard Execution Loop

1. **Load Context** — Read `AGENTS.md` and only the `docs/` relevant to the current task.
2. **Confirm Scope** — State which files will be created or modified and what "done" looks like.
3. **Execute** — Apply the smallest clean change that fulfills the requirement.
4. **Verify** — Run the real build, test, or browser checks defined in `docs/VERIFICATION.md`.
5. **Report** — Summarize what changed with file links and freshly observed verification output.

---

## 5. Quality Gates (Definition of Done)

A change is **not complete** until:

- Behavior matches the approved specs in `docs/`.
- All applicable checks in `docs/VERIFICATION.md` pass with fresh observed output.
- No dead code, broken links, or unapproved third-party dependencies were introduced.

---

## 6. Guardrails

- **Do not** bypass, disable, or weaken verification checks or tests.
- **Do not** add third-party libraries or frameworks without explicit justification and user sign-off.
- **Do not** delete or overwrite foundation specs without confirmation.

---

## 7. Linked Specs

- [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) — Tech stack, folder layout, data flow, and non-goals
- [docs/VERIFICATION.md](./docs/VERIFICATION.md) — Exact build, test, and runtime verification commands
