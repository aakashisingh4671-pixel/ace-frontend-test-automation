# Farmer-Facing ACE (Ajrasakha) — End-to-End Frontend Test Automation

**Organisation:** Annam.ai – IIT Ropar  
**Project:** Original Project 2 – Web App Frontend Testing Using Playwright, TypeScript and GitHub Actions  
**Integrated Original Repository:** [vicharanashala/ajrasakha](https://github.com/vicharanashala/ajrasakha) (`main`, commit `3868236f48e71af76e94cb77bd72d772478c7e8e`)

---

## 1. Project Overview
This repository provides an automated End-to-End (E2E) frontend testing framework built with **Playwright**, **TypeScript**, and **GitHub Actions**, integrated directly with the original **Ajrasakha** web application (`http://localhost:5173`).

## 2. Technology Stack
- **Playwright (`@playwright/test`)** — Cross-browser & mobile viewport automation (`Desktop Chrome`, `Mobile Chrome`), network interception, and HTML/trace reporting.
- **TypeScript** — Strict type-safe Page Object Model and test suites.
- **Node.js & npm** — Runtime and package management.
- **GitHub Actions** — Automated CI execution and artifact uploads (`.github/workflows/playwright.yml`).

## 3. Project Structure
```text
ace-frontend-testing/
├── .github/workflows/playwright.yml   # GitHub Actions CI pipeline
├── fixtures/test-fixtures.ts          # Custom Playwright fixtures
├── pages/ace-home.page.ts             # Verified Ajrasakha Page Object Model
├── reports/
│   ├── BUG-REPORT.md                  # Genuine defects discovered in Ajrasakha
│   ├── FINAL-PROJECT-SUMMARY.md       # Complete internship summary
│   ├── MOCK-VS-ORIGINAL-TESTING.md    # Phase 1 (Mock) vs Phase 2 (Original) comparison
│   ├── ORIGINAL-APP-INTEGRATION.md    # Selector mapping & monorepo architecture
│   ├── TEST-CASE-CATALOGUE.md         # Catalogue of all 64 unique test cases
│   ├── TEST-EXECUTION-REPORT.md       # Actual execution metrics
│   ├── CONTRIBUTION-SUMMARY.md        # Individual technical contributions
│   └── html-report/index.html         # Interactive Playwright HTML report
├── submission-evidence/               # Genuine screenshots of app, bugs & reports
├── test-data/                         # English & Hindi agricultural test datasets
├── tests/                             # 64 unique E2E tests across 10 modules (A–J)
├── utils/test-helpers.ts              # Auth session, MediaRecorder & API error helpers
├── playwright.config.ts
└── tsconfig.json
```

## 4. Setup & Execution

### Step 1: Start the Original Ajrasakha Frontend
```bash
cd ../ajrasakha/frontend
cp .env.example .env
pnpm install
npx vite build
npx vite preview --port 5173 --strictPort
```

### Step 2: Run the Playwright Test Suite
```bash
cd ace-frontend-testing
npm install
npx playwright install chromium
npx tsc --noEmit
npx playwright test --project="Desktop Chrome" --project="Mobile Chrome"
```

### Step 3: View the HTML Report
```bash
npm run report
```

## 5. Latest Verified Execution Results (Original Ajrasakha Frontend)
- **Unique Test Cases:** 64 (**128 executions** across Desktop Chrome & Mobile Chrome)
- **Passed:** **98** (49 Desktop Chrome + 49 Mobile Chrome)
- **Failed:** **18** (uncovering **3 genuine defects**: `AJR-BUG-001` disabled language selector, `AJR-BUG-002` raw HTTP 500 toast leak, `AJR-BUG-003` Firebase 400 console errors)
- **Skipped / Blocked:** **12** (Module F: 2-hour disclaimer is server-side Python in `ai/ajrasakha/agents/answer_footers.py`)
- **Duration:** `5.4 minutes`

## 6. Known Limitations
1. **Backend & AI Credentials:** MongoDB (`DB_URL`), Firebase Admin keys, and `SARVAM_API_KEY` were not provided locally, so `/api/users/me` and `/api/context` endpoints are intercepted in Playwright while testing the real `ajrasakha/frontend` build.
2. **Two-Hour Disclaimer:** Implemented server-side in Python (`ai/ajrasakha/agents/answer_footers.py`), not in `frontend/`.
3. **GitHub Actions Remote Push:** Workflow is configured at `.github/workflows/playwright.yml` and ready to run upon pushing to GitHub.

## 7. Individual Internship Contribution
- Designed and implemented the standalone Playwright + TypeScript end-to-end test automation framework (`ace-frontend-testing`) using the Page Object Model (`AceHomePage`), custom Playwright fixtures, and externalized English/Hindi agricultural datasets.
- Integrated the framework with the live local **Ajrasakha** frontend (`http://localhost:5173`), replacing placeholder locators with verified DOM selectors and engineering authenticated session & `MediaRecorder` Speech-to-Text test helpers without modifying original application code.
- Executed cross-device suites (`Desktop Chrome` and `Mobile Chrome`), separated test-harness timing issues from real defects, and documented 3 genuine defects (`AJR-BUG-001`–`003`) with failure traces and evidence screenshots.
- Configured GitHub Actions CI, HTML reporting, and complete handover/evaluation documentation.

## 8. Attribution & Original Application Credit
This test automation repository tests the **Ajrasakha (ACE)** application developed by **Annam.ai / Vicharanashala.ai – IIT Ropar**:
- Original Repository: https://github.com/vicharanashala/ajrasakha
- No confidential original application source code or secrets are copied into this testing repository.
