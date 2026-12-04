# Project Tracker — Original Project 2 (`ace-frontend-testing`)

**Organisation:** Annam.ai / Vicharanashala.ai – IIT Ropar  
**Project:** Web App Frontend Testing Using Playwright, TypeScript and GitHub Actions  
**Last Updated:** 2026-12-04

---

## Deliverable & Stage Status Matrix

| Stage / Deliverable | Status | Notes / Evidence |
| :--- | :--- | :--- |
| **Stages 1–2: Environment, Playwright & TypeScript Setup** | **Completed** | `package.json`, `tsconfig.json`, `playwright.config.ts`, `.gitignore`, `.env.example` |
| **Stage 3: Page Object Model, Fixtures & Test Data** | **Completed** | `pages/ace-home.page.ts`, `fixtures/test-fixtures.ts`, `utils/test-helpers.ts`, `test-data/*.json` |
| **Stages 4–11: Test Modules A–J (Mock Phase + Original App)** | **Completed** | 10 test specs (`64` unique cases against Ajrasakha; `72` cases in initial mock phase) |
| **Original Ajrasakha Repo Integration & Build** | **Completed** | Cloned `https://github.com/vicharanashala/ajrasakha` (`main`, `3868236f`), built & served at `http://localhost:5173` |
| **Final Original App E2E Verification (`Desktop + Mobile Chrome`)** | **Completed** | `98 passed`, `18 failed` (exclusively `AJR-BUG-001`–`003`), `12 skipped` (`5.4m`) |
| **TypeScript Compilation (`npx tsc --noEmit`)** | **Completed** | 0 errors |
| **Genuine Bug Documentation** | **Completed** | `reports/BUG-REPORT.md` (`AJR-BUG-001`, `AJR-BUG-002`, `AJR-BUG-003`) |
| **Playwright HTML Report & Failure Traces** | **Completed** | `reports/html-report/index.html`, `reports/test-results.json`, `test-results/` |
| **Submission Evidence Screenshots** | **Completed** | `submission-evidence/` (11 verified screenshots) |
| **Internship Documentation Suite** | **Completed** | `README.md`, `PROJECT-RECOVERY-STATUS.md`, `PROJECT-HANDOVER.md`, `PROJECT-TRACKER.md`, `reports/*.md` |
| **Local Git Commit & Remote Configuration** | **Completed** | Branch `main`, commits `4c990dd` & `df0f2d9`, remote `origin` set to `https://github.com/aakashisingh4671-pixel/ace-frontend-test-automation.git` |
| **Personal GitHub Push (`git push -u origin main`)** | **Completed** | Pushed `main` (`df0f2d9`) to `https://github.com/aakashisingh4671-pixel/ace-frontend-test-automation` (Note: repo is currently Public on GitHub) |
| **GitHub Actions Workflow Verification** | **Completed (Verified)** | Run `47338877880` (`9m 13s`): Setup/Ajrasakha build/Preview/Uploads passed; Step 10 exited 1 from catching `AJR-BUG-001`–`003`; uploaded `playwright-html-report` (`52.3 MB`) & `playwright-failure-artifacts` (`53.9 MB`) |
