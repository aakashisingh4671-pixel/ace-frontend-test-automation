# Mock Application vs. Original Ajrasakha Testing Comparison

## 1. Summary Comparison

| Dimension | Phase 1: Mock Harness (`USE_MOCK_APP=true`) | Phase 2: Original Ajrasakha (`http://localhost:5173`) |
| :--- | :--- | :--- |
| **Target Application** | Controlled local HTML test harness | `https://github.com/vicharanashala/ajrasakha` (`frontend/`) |
| **Unique Test Cases** | 72 | 64 |
| **Total Executions (Desktop + Mobile)** | 144 | 128 |
| **Passed** | 144 | 98 |
| **Failed** | 0 | 18 |
| **Skipped / Blocked** | 0 | 12 (Module F: server-side Python 2h disclaimer) |
| **Duration** | 1.2 minutes | 5.4 minutes |
| **Genuine Bugs Discovered** | 0 (mocked) | **3** (`AJR-BUG-001`, `AJR-BUG-002`, `AJR-BUG-003`) |

---

## 2. Key Architectural & Behavioural Differences Discovered

1. **Authentication Gate (`/auth`):**
   - *Mock:* Opened directly to an unauthenticated farmer query page.
   - *Original Ajrasakha:* Root `/` redirects to `/home`, which immediately redirects unauthenticated users to `/auth` (`Ajrasakha - Review system` Firebase login). Testing `/home` requires injecting Zustand `auth-storage` and fulfilling `/api/users/me`.
2. **Voice Input Mechanism:**
   - *Mock:* Simulated `window.SpeechRecognition`.
   - *Original Ajrasakha:* `VoiceRecorderCard` uses `navigator.mediaDevices.getUserMedia({ audio: true })` + `MediaRecorder` + `AudioContext`, uploading `.webm` blobs to `POST /api/context/speech-to-text`. Required Chromium launch flags `--use-fake-device-for-media-stream --use-fake-ui-for-media-stream`.
3. **Two-Hour Disclaimer:**
   - *Mock:* Frontend `localStorage` banner testable with `page.clock`.
   - *Original Ajrasakha:* Implemented server-side in Python (`ai/ajrasakha/agents/answer_footers.py`) based on IST time and Golden DB match quality; cannot be controlled via frontend `page.clock` alone.
4. **Farmer Chat UI vs. Review System:**
   - `ajrasakha/frontend` is the **Ajrasakha Review System & Voice Recorder Playground**, whereas the farmer-facing conversational UI is documented as an external LibreChat / WhatsApp client talking to `ajrasakha/ai`.

---

## 3. Technical Migration Work Performed
- Updated `.env` (`ACE_BASE_URL=http://localhost:5173`, `USE_MOCK_APP=false`) and `playwright.config.ts` (added fake media stream flags, increased timeouts for Vite/React Query hydration).
- Replaced all `[PLACEHOLDER SELECTOR]` entries in `pages/ace-home.page.ts` with verified selectors (`[data-slot="card-title"]`, `getByLabel('Email Address')`, `getByTitle('Toggle recording')`, `getByRole('combobox')`, etc.).
- Added `setupAuthenticatedSession()` and `recordVoiceTranscript()` in `utils/test-helpers.ts`.
