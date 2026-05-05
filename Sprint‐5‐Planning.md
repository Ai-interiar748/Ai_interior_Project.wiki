# Sprint 5 Planning

**Sprint Goal:** Final polish, cloud saves, mobile responsiveness, shareable links, and capstone submission prep.  
**Team:** Nirav Borda, Purvam, Jenil, Prashant  
**Planned Story Points:** 42

---

## Stories Committed for Sprint 5

### US-019 — Mobile Responsive UI (8 pts)
**As a user, I want the app to work on mobile and tablet screens so that I can use it from any device.**

**Acceptance Criteria:**
- Given I open the app on a 375px wide screen, then all components stack vertically and remain usable
- Given I open on a 768px tablet, then the layout adapts with no horizontal scroll
- Given I use touch on mobile, then drag-drop upload and compare slider both work correctly

---

### US-020 — Cloud Save Designs (8 pts)
**As a logged-in user, I want to save my favorite designs to my profile so that I can access them from any device.**

**Acceptance Criteria:**
- Given I click "Save to Profile," when logged in, then the design is stored in Firebase Firestore under my user account
- Given I log in on a different device, then my saved designs are visible and can be restored
- Given I am not logged in, then the Save button prompts me to log in first

---

### US-021 — Public Shareable Link (8 pts)
**As a user, I want a shareable public link to my design so that others can view it without logging in.**

**Acceptance Criteria:**
- Given I click "Get Share Link," then a unique URL is generated and copied to clipboard
- Given someone opens that URL without an account, then they can view the design in read-only mode
- Given the link is more than 30 days old, then it shows a graceful expiry message

---

### TECH-10 — Automated End-to-End Test Suite (8 pts)
**As a developer, I want a full automated test suite covering all 14 test cases.**

**Acceptance Criteria:**
- Given the test suite runs, all 14 functional test cases pass without manual intervention
- Given a new feature is merged, the suite detects any regressions in core features
- Given any test fails, a clear error message identifies the broken feature

---

### TECH-11 — Updated Technical Paper + Deployment Manual (5 pts)
**As a developer, I want complete and updated project documentation for capstone submission.**

**Acceptance Criteria:**
- Given a new developer clones the repo and follows the manual, they can run the app in under 30 minutes
- Given the technical paper is reviewed, it accurately reflects all Sprint 4 features and architecture
- Given the deployment manual is followed on Windows, macOS, and Linux, the setup succeeds on all three

---

### TECH-12 — Always-On Production Mode (5 pts)
**As a user, I want the app to generate designs without needing Google Colab running.**

**Acceptance Criteria:**
- Given Colab is not running, when I generate a design, then Replicate API handles the request within 45 seconds
- Given the Replicate token is set, then all 7 endpoints (generate, edit, detect, preview) function correctly
- Given I switch from Colab mode to Replicate mode, the status dot updates automatically

---

## Carryover from Sprint 4
None — Sprint 4 achieved 100% completion with 0 stories carried over.

---

## Sprint 5 Story Point Summary

| Story | Points |
|-------|--------|
| US-019 Mobile Responsive UI | 8 |
| US-020 Cloud Save Designs | 8 |
| US-021 Public Shareable Link | 8 |
| TECH-10 Automated Test Suite | 8 |
| TECH-11 Documentation | 5 |
| TECH-12 Always-On Production | 5 |
| **Total Committed** | **42 pts** |