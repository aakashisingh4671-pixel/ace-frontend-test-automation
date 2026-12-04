# Project Handover Document (`ace-frontend-testing`)

This document enables any engineer or AI agent in a fresh Antigravity session to continue or demonstrate this project without prior conversation history.

---

## 1. Essential Project Identifiers
- **Organisation:** Annam.ai / Vicharanashala.ai – IIT Ropar
- **Project:** Original Project 2 – Web App Frontend Testing Using Playwright, TypeScript and GitHub Actions
- **Original Repository URL:** `https://github.com/vicharanashala/ajrasakha`
- **Original Local Clone:** `C:\Users\aakas\.gemini\antigravity\scratch\ajrasakha` (`main`, commit `3868236f48e71af76e94cb77bd72d772478c7e8e`)
- **Testing Framework Directory:** `C:\Users\aakas\.gemini\antigravity\scratch\ace-frontend-testing`
- **Running Original Frontend URL:** `http://localhost:5173` (served via `vite preview --port 5173 --strictPort`)
- **Personal GitHub Repository URL:** `https://github.com/aakashisingh4671-pixel/ace-frontend-test-automation` *(Currently Public on GitHub — switch to Private in GitHub Settings → Danger Zone if private visibility is required)*
- **Local Git Author (Repo-Scoped):** `Aakashi Singh <aakashisingh4671-pixel@users.noreply.github.com>`
- **Git Branch & Verified Pushed Commits:** `main` (`4c990dd`, `df0f2d9`)
- **GitHub Actions CI Run:** `https://github.com/aakashisingh4671-pixel/ace-frontend-test-automation/actions/runs/47338877880` (`9m 13s` — Steps 1–9 & artifact uploads 11–12 passed; Step 10 exited 1 as expected from catching genuine Ajrasakha defects `AJR-BUG-001`–`003`; uploaded `playwright-html-report` `52.3 MB` & `playwright-failure-artifacts` `53.9 MB`)

---

## 2. Startup & Execution Commands

### Start Original Ajrasakha Frontend
```powershell
cd C:\Users\aakas\.gemini\antigravity\scratch\ajrasakha\frontend
npx vite preview --port 5173 --strictPort
```
*(If rebuilding after upstream pulls: `npx --yes pnpm install` then `npx vite build`.)*

### Run Verification & Playwright Tests
```powershell
cd C:\Users\aakas\.gemini\antigravity\scratch\ace-frontend-testing
npx tsc --noEmit
npx playwright test --project="Desktop Chrome" --project="Mobile Chrome"
```

### View HTML Report
```powershell
npm run report
```

---

## 3. Architecture & Environment Scope
- **Testing Mode:** **Original frontend (`ajrasakha/frontend` production build) with Playwright route interception for unconfigured backend endpoints** (`/api/users/me`, `/api/notifications`, `/api/context`, `/api/context/speech-to-text`).
- **Why backend is intercepted:** MongoDB (`DB_URL`), Firebase Admin private keys, and `SARVAM_API_KEY` are not present locally.
- **Configuration (`.env`):** `ACE_BASE_URL=http://localhost:5173`, `USE_MOCK_APP=false`, `DEFAULT_TIMEOUT=45000`, `EXPECT_TIMEOUT=15000`.

---

## 4. Latest Verified Results (`Desktop Chrome` + `Mobile Chrome`)
- **Unique Test Cases:** 64 (**128 executions**)
- **Passed:** **98** (49 Desktop Chrome + 49 Mobile Chrome)
- **Failed:** **18** (9 Desktop Chrome + 9 Mobile Chrome — 100% attributable to the 3 genuine Ajrasakha defects below)
- **Skipped / Blocked:** **12** (Module F: 2-hour disclaimer is server-side Python in `ai/ajrasakha/agents/answer_footers.py`)
- **Duration:** **5.4 minutes**

### Genuine Defects Discovered
1. **`AJR-BUG-001` (High / P1):** `VoiceRecorderCard` language `<Select>` in `ajrasakha/frontend/src/components/voice-recorder-card.tsx:312` is hardcoded as `disabled`, preventing users from switching to Hindi or other regional languages (`HIQ-01`, `HIQ-04`, `LNG-01`–`LNG-04`, `REG-04`).
2. **`AJR-BUG-002` (High / P1):** Raw backend HTTP 500 error strings are rendered verbatim in visible Sonner toast notifications (`SRV-06`).
3. **`AJR-BUG-003` (Medium / P2):** Unconfigured Firebase Analytics/Installations throws 3 unhandled 400 console errors on `/auth` startup (`SMK-02`).

---

## 5. Key Artifact & Report Locations
- **HTML Report:** `reports/html-report/index.html`
- **JSON Results:** `reports/test-results.json`
- **Failure Traces & Screenshots:** `test-results/*/trace.zip`
- **Submission Evidence Screenshots:** `submission-evidence/` (11 verified captures)
- **Documentation Suite:** `README.md`, `PROJECT-TRACKER.md`, `PROJECT-RECOVERY-STATUS.md`, `PROJECT-HANDOVER.md`, `reports/BUG-REPORT.md`, `reports/TEST-EXECUTION-REPORT.md`, `reports/TEST-CASE-CATALOGUE.md`, `reports/FINAL-PROJECT-SUMMARY.md`, `reports/ORIGINAL-APP-INTEGRATION.md`, `reports/MOCK-VS-ORIGINAL-TESTING.md`, `reports/CONTRIBUTION-SUMMARY.md`
- **GitHub Actions CI:** `.github/workflows/playwright.yml`

---

## 6. Remaining Tasks
1. **Recommended:** Switch `https://github.com/aakashisingh4671-pixel/ace-frontend-test-automation` visibility from **Public** to **Private** in GitHub Repository Settings if private submission is required.
2. Optional: Supply live staging `DB_URL`, Firebase credentials, and `SARVAM_API_KEY` if full backend + AI LangGraph E2E testing is later authorized.
