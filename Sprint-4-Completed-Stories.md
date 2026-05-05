# Sprint 4 Completed Stories — Final Sprint

> ⭐ Sprint 4 is the **final sprint** of the AI Interior Designer v2 project.
> All 5 stories were completed. **100% Completed/Committed ratio.**

---

## Sprint 4 Summary

| | |
|--|--|
| **Sprint** | Sprint 4 — Final Sprint |
| **Total Stories** | 5 |
| **Total Points Committed** | 34 story points |
| **Total Points Completed** | 34 story points |
| **Stories Carried Over** | 0 — None |
| **Sprint Status** | ✅ FULLY COMPLETE |

---

## Completed Stories

---

### ✅ US-016 — Mobile Responsive UI

**Story:**
> As a user, I want the application to work on mobile and tablet screens so that I can use it on any device.

**Story Points:** 8

**Acceptance Criteria:**
- Given I open the app on a 375px wide (mobile) screen, then all components stack vertically and remain fully usable with no horizontal scroll
- Given I open on a 768px wide (tablet) screen, then the layout adapts appropriately
- Given I interact with the upload, style selector, and result views on mobile, then all buttons and sliders remain reachable and functional
- Given I resize the browser from desktop to mobile width, then the UI transitions responsively without requiring a page reload

**What Was Built:**
- Added responsive CSS media queries across all 10 React components
- Mobile-first layout for Upload, StyleSelector, ResultView, ObjectEditor
- Touch-friendly compare slider (react-compare-slider works on mobile)
- Hamburger-style collapsible history panel on small screens
- Tested on 375px (iPhone), 414px (iPhone Plus), 768px (iPad), 1024px (iPad Pro)

---

### ✅ US-017 — Cloud Save Designs to Profile

**Story:**
> As a user, I want to save my favorite designs to my profile so that I can access them from any device.

**Story Points:** 8

**Acceptance Criteria:**
- Given I click "Save to Profile" on a generated image, when logged in, then the design is stored in Firebase Firestore under my user account
- Given I log in on a different device, then my saved designs are visible in my profile
- Given I have more than 10 saved designs, then older designs are paginated
- Given I click "Delete" on a saved design, then it is permanently removed from my profile

**What Was Built:**
- Firebase Firestore collection: `users/{uid}/savedDesigns`
- Save button added to ResultView component
- Profile page shows saved designs as a grid of thumbnails
- Delete functionality with confirmation toast
- Designs stored as: `{ imageBase64, style, savedAt, originalImageBase64 }`

---

### ✅ US-018 — Public Shareable Link

**Story:**
> As a user, I want to share a public link to my design so that others can view it without needing to log in.

**Story Points:** 8

**Acceptance Criteria:**
- Given I click "Get Share Link", then a unique URL is generated that displays my design when opened by anyone
- Given someone opens the share link without being logged in, then they can view the before/after design but cannot edit or save it
- Given the share link is opened, then it shows the original room and the styled version with a compare slider
- Given I copy the link, then it is saved to clipboard with a success toast notification

**What Was Built:**
- Public share route: `/share/{shareId}` 
- Firestore collection: `public_shares/{shareId}` with TTL of 30 days
- Share ID generated as a random 8-character alphanumeric string
- Public view page: read-only compare slider, no auth required
- "Copy Link" button with clipboard API + toast confirmation
- Share link includes style name and creation date in page title

---

### ✅ TECH-08 — 24/7 App Without Google Colab

**Story:**
> As a developer, I want the app to function 24/7 without requiring Google Colab to be running, so that users can always generate designs.

**Story Points:** 5

**Acceptance Criteria:**
- Given Colab is not running, when a user generates a design, then Replicate API handles the request within 45 seconds
- Given Replicate API returns an error, then a clear toast message explains the issue and suggests starting Colab for better quality
- Given the backend has a valid `REPLICATE_API_TOKEN` set, then all 6 generation endpoints fall back to Replicate automatically
- Given both Colab and Replicate fail, then the user sees a helpful error: "AI service temporarily unavailable — try again in a moment"

**What Was Built:**
- Improved fallback routing logic in `backend/app.py`
- All 5 endpoints (`/generate`, `/detect-objects`, `/edit-object`, `/preview-styles`, `/furnish-room`) now have full Replicate fallback
- Added retry logic: 2 retries with 5-second delay before failing
- Health check `/health` now returns estimated wait time per mode
- Frontend status dot now shows "24/7 Mode" when only Replicate is active

---

### ✅ TECH-09 — Full End-to-End Test Suite

**Story:**
> As a developer, I want a complete automated test suite covering all 14+ test cases so that regressions are caught before deployment.

**Story Points:** 5

**Acceptance Criteria:**
- Given the test suite runs, then all 14 test cases from the test plan pass without manual intervention
- Given a new feature is added, then the test template makes it easy to add new cases
- Given a test fails, then the failure message clearly identifies which feature broke and what the expected vs actual result was
- Given the suite completes, then a summary report shows pass/fail per test case

**What Was Built:**
- `backend/tests/test_api.py` — pytest test suite for all 7 Flask endpoints
- `frontend/src/__tests__/` — React Testing Library tests for key components
- Test cases cover: upload, generate, detect-objects, edit-object, auth flows, error states
- GitHub Actions CI workflow (`.github/workflows/test.yml`) runs tests on every push to `main`
- Test report output: pass/fail per TC with timing

---

## Stories NOT Completed

| Story | Reason |
|-------|--------|
| **None** | All 5 committed stories were completed ✅ |

> **0 stories carried over.** Sprint 4 is the final sprint — all work is complete.

---

## Sprint 4 Points Distribution

![Sprint 4 Distribution](images/sprint4_stories_velocity.png)

---

## Full Sprint History — Completed Stories Count

| Sprint | Stories Completed | Points Completed | Notes |
|--------|------------------|-----------------|-------|
| Sprint 0 | 7 | 18 pts | Project setup, auth, basic UI |
| Sprint 1 | 7 | 27 pts | Core MVP — upload, generate, compare |
| Sprint 2 | 8 | 36 pts | Customization — palettes, history, share |
| Sprint 3 | 7 | 50 pts | Advanced AI — ControlNet, SAM, FurnishRoom |
| **Sprint 4 (Final)** | **5** | **34 pts** | Polish — mobile, cloud save, 24/7, tests |
| **Total** | **34 stories** | **165 pts** | **Full project complete** |

---

*AI Interior Designer v2 — CS 691/692 Capstone Project, Spring 2026 — Group 4*
