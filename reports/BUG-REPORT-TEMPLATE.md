# Bug Report Template — Farmer-Facing ACE Web Application

Use this template to document any genuine defect discovered during live or staging test execution.
**Important:** Only record issues actually observed during real test execution. Do not fabricate bugs.

---

## Bug Report Fields

| Field | Description |
| :--- | :--- |
| **1. Bug ID** | Unique identifier (e.g., `ACE-BUG-001`) |
| **2. Bug Title** | Concise summary of the defect |
| **3. Module** | Affected test module (e.g., Module C: Hindi Query, Module G: Mobile) |
| **4. Environment** | URL, Browser + Version, OS, Viewport size (e.g., Desktop Chrome 1280x720) |
| **5. Steps to Reproduce** | Numbered, exact steps to trigger the issue |
| **6. Expected Result** | What the application should do according to requirements |
| **7. Actual Result** | What actually happened (include error text / HTTP status) |
| **8. Severity** | `Critical` / `High` / `Medium` / `Low` |
| **9. Priority** | `P1 (Immediate)` / `P2 (Next Sprint)` / `P3 (Backlog)` |
| **10. Screenshot or Evidence** | Link to Playwright screenshot, trace `.zip`, or console log |
| **11. Status** | `New` / `Open` / `In Progress` / `Fixed` / `Verified` / `Closed` |

---

## Hypothetical Example (For Reference Only — Not an Actual Observed Bug)

> [!NOTE]
> The example below is **strictly hypothetical** to demonstrate how a completed bug report should look for your internship documentation.

- **Bug ID:** `ACE-BUG-EXAMPLE-01` *(Hypothetical Example)*
- **Bug Title:** Submit button overlaps Voice Input button on 320px mobile screen
- **Module:** Module G — Mobile Responsiveness Testing (`tests/responsive/mobile-view.spec.ts`)
- **Environment:** Staging (`ACE_BASE_URL`), Mobile Chrome (Pixel 5 / 320x568 viewport), Windows 11
- **Steps to Reproduce:**
  1. Open ACE application at `ACE_BASE_URL` on a 320x568 viewport.
  2. Scroll to the query action buttons (`Submit` and `Voice Input`).
- **Expected Result:** Both buttons stack or wrap cleanly with spacing and no overlap.
- **Actual Result:** The right edge of the `Submit` button overlaps the left edge of the `Voice Input` button by 12px.
- **Severity:** Medium
- **Priority:** P2
- **Screenshot or Evidence:** `test-results/responsive-mobile-view-MOB-02/test-failed-1.png`
- **Status:** New (Example)
