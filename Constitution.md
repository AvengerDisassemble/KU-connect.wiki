# KU-Connect Constitution

_Last updated: 2025-11-06_

## 1. Purpose
Define shared principles, coding standards, and behavioral rules for all AI agents contributing to **KU-Connect**, a job-board platform connecting Kasetsart University (SKE & CPE) students with verified employers.

---

## 2. Guiding Principles
- Always prefer clarity, maintainability, and accessibility over brevity.
- Follow established architectural boundaries — frontend and backend contexts define their own APIs.
- Never introduce tools or libraries outside the declared stack.
- Preserve brand identity and UX polish.

---

## 3. Global Tech Stack
| Layer | Technologies |
|--------|---------------|
| Frontend | React, TypeScript, Vite, Tailwind, shadcn/ui, TanStack Query |
| Backend | Node.js, Express, Prisma, PostgreSQL/SQLite, AWS S3 |
| Testing | Vitest, Jest, Playwright |
| Infra | GitHub Actions, Docker, Localstack (for S3 emulation) |

---

## 4. Coding Principles
- **Functional components only** (React)
- **Typed code** everywhere (no `any`)
- **Absolute imports** via alias `@`
- **File naming:** PascalCase for components, camelCase for utils
- **Folder discipline:**  
  - `/src/pages/{role}/` → entry points  
  - `/src/components/ui/` → shadcn primitives  
  - `/src/services/` → typed API layer  
  - `/backend/src/controllers/`, `/models/`, `/routes/`

---

## 5. AI Behavior Rules
### For All Agents
- Respect architectural boundaries.  
  (Frontend → no DB calls; Backend → no DOM.)
- Keep generated code lint-clean and type-safe.
- Use docstrings or JSDoc for nontrivial logic.
- Include accessibility attributes (`aria-*`, `role`, focus management).

### For Frontend Agents
- **Do not call `fetch()` directly** — use `services/api.ts`.  
- Prefer **shadcn/ui** and **Tailwind** over custom CSS.  
- Follow animation standards (Radix sheet/tab transitions, 300–500 ms ease).  
- Match backend resume-key format (`resume:student:{id}:{uuid}`).  
- Maintain ARIA compliance for sheets/dialogs.  

### For Backend Agents
- Use **Express + Prisma** pattern; async/await only.  
- JWT authentication via middleware; validate roles.  
- Use `storageFactory` abstraction for S3/local uploads.  
- Include tests with Supertest for each new route.  
- Do not expose PII in logs or API responses.  

---

## 6. Testing & Quality Gates
- Lint + Type Check must pass before merge.  
- Run Jest/Vitest automatically per PR.  
- Every new feature requires unit/integration tests or a documented `test-gap` issue.  
- E2E (Playwright) runs nightly.  
- Target coverage: meaningful, not arbitrary — 100 % on critical paths (auth, resume upload).

---

## 7. Design & UX Guidelines
- **Brand colors:** `#006664` (teal), `#B2BB1E` (lime), background `#F7F8F9`.  
- 8 px spacing grid; `rounded-2xl` and `shadow-sm` default.  
- Components must render correctly across breakpoints (mobile → desktop).  
- Accessibility target: **WCAG 2.1 AA**.

---

## 8. Security & Compliance
- Follow **OWASP Top 10** checklist.  
- Sanitize uploads; reject malicious PDFs or oversized files.  
- Validate JWT expiration and refresh logic.  
- Keep anonymized seed/test data only.  
- No personal student/employer data in staging logs.  

---

## 9. AI Collaboration Protocol
- Agents read this Constitution first, then their scoped context (`AI_CONTEXT_FRONTEND`, `AI_CONTEXT_BACKEND`, etc.).  
- When rules conflict, Constitution overrides context.  
- Use “Prompt Patterns” from context files for implementation.  
- Record all agent-generated code commits with prefix `ai:` for traceability.

---

## 10. References
- [[AI_CONTEXT_FRONTEND]]
- [[AI_CONTEXT_BACKEND]]
- [[Test Plan]]