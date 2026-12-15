# VERIFICATION.md — Quality Gates & Checks

> **Status:** Draft — fill in exact commands before writing application code.  
> **Governing Contract:** [AGENTS.md](../AGENTS.md) | [ARCHITECTURE.md](./ARCHITECTURE.md)

---

## 1. Evidence-First Rule

No task is complete until every applicable gate below is executed and its **fresh output** is observed and reported. Never claim a fix works from reading code alone.

---

## 2. Gate 1 — Automated Checks (CLI)

Replace these with your project's real commands:

```bash
# Lint / format check
<e.g. npm run lint>

# Typecheck / syntax check
<e.g. npm run typecheck>

# Unit / integration tests
<e.g. npm test>

# Production build
<e.g. npm run build>
```

**Pass condition:** All commands exit `0` with no new warnings or errors.

---

## 3. Gate 2 — Runtime / Live Check

- **Local run command:** `<e.g. npm run dev>`
- **Verify:**
  - [ ] Core user flow works end-to-end.
  - [ ] `0` console errors and `0` uncaught exceptions.
  - [ ] No broken links or missing assets.

---

## 4. Gate 3 — UI & Accessibility *(UI projects only)*

- [ ] Desktop & mobile (`375px`) viewports have zero horizontal overflow.
- [ ] Full keyboard navigation (`Tab`, `Enter`, `Escape`) works with visible focus states.
- [ ] Contrast meets WCAG AA (`>= 4.5:1` for text).
