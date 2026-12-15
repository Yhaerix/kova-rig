# ARCHITECTURE.md — Technical Architecture & Boundaries

> **Status:** Draft — fill in before writing application code.  
> **Governing Contract:** [AGENTS.md](../AGENTS.md)

---

## 1. Tech Stack

- **Language / Runtime:** `<e.g. TypeScript / Node.js 22 / Python 3.12 / Vanilla HTML+CSS+JS>`
- **Framework (if any):** `<None / Next.js / Vite / FastAPI>`
- **Storage / Data:** `<JSON files / Postgres / SQLite / API>`
- **Hosting / Deploy:** `<Vercel / Cloudflare / Docker / Local>`

---

## 2. Folder Layout

```text
<repo-root>/
├── AGENTS.md             # Root contract
├── docs/
│   ├── ARCHITECTURE.md   # This file
│   └── VERIFICATION.md   # Required checks
└── src/                  # Application source
```

---

## 3. Data Flow & Module Boundaries

- **Source of Truth:** `<Where state or data lives>`
- **Boundaries:** `<Keep business logic separate from UI/transport layers>`
- **Error Handling:** `<How failures surface clearly without silent swallowing>`

---

## 4. Explicit Non-Goals (Current Phase)

- `<Feature or abstraction we are intentionally NOT building yet>`
- `<Third-party dependency we are intentionally avoiding>`
