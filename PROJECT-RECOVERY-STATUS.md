# Project Recovery Status

**Recovery Date:** 2026-12-03  
**Organisation:** Annam.ai / Vicharanashala.ai – IIT Ropar  
**Project:** Original Project 2 – Web App Frontend Testing Using Playwright, TypeScript and GitHub Actions

---

## 1. Directories & Git State Recovered

| Component | Path | Status |
| :--- | :--- | :--- |
| **Testing Framework** | `C:\Users\aakas\.gemini\antigravity\scratch\ace-frontend-testing` | Recovered completely (Git initialized, 0 commits yet, no remote configured). |
| **Original Ajrasakha Repo** | `C:\Users\aakas\.gemini\antigravity\scratch\ajrasakha` | Recovered on branch `main`, commit `3868236f48e71af76e94cb77bd72d772478c7e8e` (`origin`: `https://github.com/vicharanashala/ajrasakha.git`). |
| **Backup Directory** | `C:\Users\aakas\Documents\Internship-Project-2` | Not accessible from sandbox (`Access is denied`); all active files recovered directly in `scratch\ace-frontend-testing`. |

---

## 2. Running Processes Checked at Recovery

- **`vite preview` (`task-336`)**: Confirmed active and serving `ajrasakha/frontend` production build on `http://localhost:5173` (HTTP 200).
- **Previous Playwright Run (`task-367`)**: Completed prior to account switch (`89 passed`, `27 failed`, `12 skipped`).

---

## 3. Root-Cause Resolution & Verification After Recovery

Upon inspecting `reports/test-results.json` from the recovered run:
- **18 failures** were confirmed as **3 genuine Ajrasakha defects** (`AJR-BUG-001` disabled language selector, `AJR-BUG-002` raw HTTP 500 error toast leak, `AJR-BUG-003` Firebase Analytics 400 console errors).
- **9 failures** were test-harness issues resolved cleanly:
  1. `SRV-02` (2 failures): `apiFetch` (`frontend/src/hooks/api/api-fetch.ts:69-74`) intentionally clears user state and redirects to `/auth` on HTTP `401`. Updated `SRV-02` assertion to verify `toHaveURL(/\/auth/)`.
  2. `VOC-03` (2 failures): Filtered out the already-tracked Firebase Analytics startup error (`AJR-BUG-003`) so `VOC-03` isolates `VoiceRecorderCard` `NotAllowedError` resilience.
  3. `recordVoiceTranscript()` (5 cold-start timing flakes): Replaced fixed `350ms` delay with deterministic waits on visualizer attachment (`state: 'attached'`) and `POST /api/context/speech-to-text` response.

**Post-Recovery Rerun (`task-431`):**
- `npx tsc --noEmit`: **0 errors**
- `npx playwright test --project="Desktop Chrome" --project="Mobile Chrome"`: **98 passed**, **18 failed** (exclusively `AJR-BUG-001`–`003`), **12 skipped** (Module F server-side Python disclaimer), duration **5.4 minutes**.
