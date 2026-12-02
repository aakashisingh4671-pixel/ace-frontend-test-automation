# Original Application Integration Guide (`ajrasakha`)

## 1. Repository Details
- **Repository URL:** `https://github.com/vicharanashala/ajrasakha`
- **Local Clone Directory:** `C:\Users\aakas\.gemini\antigravity\scratch\ajrasakha`
- **Branch:** `main`
- **Commit Hash:** `3868236f48e71af76e94cb77bd72d772478c7e8e`

## 2. Monorepo Architecture Identified
- `frontend/` — React 19 + TypeScript + Vite + TanStack Router + Tailwind CSS + Firebase Auth (`http://localhost:5173`).
- `backend/` — Node.js + Express + MongoDB + Firebase Admin (`http://localhost:4000` / `3141`).
- `ai/` — Python LangGraph AI Agent (`ajrasakha_agent`) with Golden DB, PoP, weather/market MCP tools, Sarvam translation, and time-aware 2-hour disclaimer.
- `testers-dashboard/` — Linked sibling dashboard for QA/tester logging.

## 3. Selector Mapping (Placeholder → Verified Ajrasakha DOM)

| Purpose | Previous Placeholder Selector | Verified Ajrasakha Selector |
| :--- | :--- | :--- |
| Main Heading | `getByRole('heading', { level: 1 })` | `locator('[data-slot="card-title"]')` (`/auth`) |
| Email / Password | `getByRole('textbox', ...)` | `getByLabel('Email Address')`, `getByLabel('Password', { exact: true })` |
| Auth Submit | `getByRole('button', { name: /submit/i })` | `getByRole('button', { name: /^Sign In$/i })` |
| Voice Mic Button | `getByRole('button', { name: /voice\|mic/i })` | `getByTitle('Toggle recording')` |
| Language Selector | `getByLabel(/language/i)` | `getByRole('combobox').first()` |
| Transcript Submit | `getByRole('button', { name: /submit/i })` | `getByRole('button', { name: /Submit\|Sending/i })` |
| Transcript Clear | *(new)* | `getByRole('button', { name: /Clear/i })` |
| Validation Errors | `getByTestId('validation-error')` | `locator('p.text-red-500')` + HTML5 `validity.typeMismatch` |
