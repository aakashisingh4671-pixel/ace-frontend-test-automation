# Final Project Summary — Web App Frontend Testing (Annam.ai – IIT Ropar)

## 1. Project Overview
- **Organisation:** Annam.ai – IIT Ropar
- **Project:** Original Project 2 – Web App Frontend Testing Using Playwright, TypeScript and GitHub Actions
- **Original Application Repository:** `https://github.com/vicharanashala/ajrasakha` (`main`, commit `3868236f48e71af76e94cb77bd72d772478c7e8e`)
- **Testing Framework Repository:** `ace-frontend-testing` (Playwright + TypeScript + POM + GitHub Actions)

## 2. Objectives Achieved
1. Built a modular Playwright + TypeScript E2E automation framework using the Page Object Model (`pages/ace-home.page.ts`), custom fixtures (`fixtures/test-fixtures.ts`), and externalized test data (`test-data/*.json`).
2. Cloned, built, and booted the original **Ajrasakha** frontend (`http://localhost:5173`) locally without modifying the original repository's source code.
3. Replaced placeholder selectors with verified DOM locators from `ajrasakha/frontend` (`/auth` and `/home` `VoiceRecorderCard`).
4. Executed **64 unique E2E test cases (128 total executions across Desktop Chrome and Mobile Chrome)** against the live original frontend:
   - **98 Passed** (49 Desktop Chrome + 49 Mobile Chrome)
   - **18 Failed** (uncovering **3 genuine defects**: `AJR-BUG-001` disabled language selector, `AJR-BUG-002` raw HTTP 500 toast leak, `AJR-BUG-003` Firebase 400 console errors)
   - **12 Skipped / Blocked** (Module F 2-hour disclaimer is server-side Python logic in `ai/ajrasakha/agents/answer_footers.py`)
5. Generated Playwright HTML reports, failure traces, and genuine evidence screenshots (`submission-evidence/`).

## 3. Learning Outcomes & Technical Challenges
- **MediaRecorder vs. SpeechRecognition:** Discovered that Ajrasakha's `VoiceRecorderCard` uses `MediaRecorder` + `getUserMedia` + `POST /api/context/speech-to-text`, solved via Chromium fake-media-stream launch flags and multipart route mocking.
- **Vite Dev vs. Preview Bundling:** Resolved dynamic-import timeouts under parallel Playwright workers by building and serving `ajrasakha/frontend` via `vite preview`.
- **Honest QA Reporting:** Separated genuine application bugs from environmental limitations (missing MongoDB/Firebase keys, server-side 2-hour disclaimer) rather than weakening assertions.
