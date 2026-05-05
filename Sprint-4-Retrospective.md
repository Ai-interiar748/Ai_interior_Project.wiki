# Sprint 4 Retrospective — Final Sprint

> ⭐ This is the **final retrospective** for the AI Interior Designer v2 project.
> Sprint 4 is the last sprint. The project is now complete.

---

## Sprint 4 Final Stats

| Metric | Value |
|--------|-------|
| Sprint | Sprint 4 — Final Sprint |
| Story Points Committed | 34 pts |
| Story Points Completed | 34 pts |
| C/C Ratio | **100%** ✅ |
| Bugs During Demo | **0** ✅ |
| Stories Carried Over | **0** ✅ |

---

## What Went Well ✅

| # | What Went Well | Impact |
|---|---------------|--------|
| 1 | **Mobile responsive CSS completed faster than expected on Days 4-9** — Once the core media queries were set up for one component, the pattern applied quickly to the rest | Saved ~1 day of estimated work |
| 2 | **Firebase Cloud Save implementation was straightforward** — The Firestore schema we established in Sprint 1 made adding `savedDesigns` subcollection clean and fast | Zero refactoring needed |
| 3 | **100% Completed/Committed ratio for second consecutive sprint** — Team's planning accuracy improved significantly from Sprint 1-2 | Demonstrates team maturity |
| 4 | **Replicate API fallback worked reliably** — The 24/7 deployment mode allows the app to work even without Colab running | App is now production-ready |
| 5 | **Automated test suite caught 2 regressions before demo** — The CI workflow flagged a broken `/edit-object` endpoint that would have failed during the live demo | Prevented demo failure |
| 6 | **Team communication was excellent throughout the final sprint** — Clear daily Discord standups, no blockers went unaddressed for more than 24 hours | Smooth sprint execution |
| 7 | **Public share link feature completed with full read-only view** — Well-received feature that adds real sharing value to the app | Strong usability improvement |

---

## What Could Be Improved 🔧

| # | Area to Improve | Lesson Learned |
|---|----------------|----------------|
| 1 | **Day 1 had 0 story points burned** — Mobile responsive work needed more upfront planning. The team underestimated how many individual CSS files needed updating | Break CSS tasks into per-component sub-tasks in future sprints |
| 2 | **Test suite setup took longer than the 5-point estimate** — Writing the GitHub Actions CI workflow and configuring pytest required additional environment setup | CI/CD setup should be its own dedicated story with buffer |
| 3 | **User story template was not fully followed in earlier sprints** — Retroactively updated backlog stories in Sprint 3 and 4 to meet all acceptance criteria requirements | Apply template strictly from Sprint 0 in future projects |
| 4 | **Repo organization was noted as needing improvement in professor feedback** — Code structure was improved in Sprint 4 but should have been enforced from Sprint 1 | Establish directory structure conventions at project kickoff |
| 5 | **Colab free tier GPU limits caused delays in Sprint 2-3 testing** — Multiple sessions hit the 90-minute idle timeout and the occasional quota limit | For future projects, consider budgeting for Colab Pro or a dedicated GPU server |

---

## Action Items Completed From Sprint 3 Retrospective

| Action Item from Sprint 3 | Status |
|---------------------------|--------|
| Ensure ALL user stories follow exact template with full AC | ✅ Done — All Sprint 4 stories have complete AC |
| Improve repo organization and README directory map | ✅ Done — README updated, directory structure cleaned |
| Break 8pt+ stories into sub-tasks | ✅ Done — Each story broken into 2-3 sub-tasks on scrum board |
| Add mobile responsive CSS | ✅ Done — US-016 completed in Sprint 4 |

---

## Final Project Retrospective — All Sprints

### Overall What Went Well
- ✅ **ControlNet integration** was the standout technical achievement — preserving room structure while changing style is what differentiates the app
- ✅ **Firebase auto-connect** eliminated all manual URL setup for users — Colab registers itself automatically
- ✅ **Team velocity improved every sprint** (Sprint 0: 18 → Sprint 3: 50 points)
- ✅ **Zero critical bugs** in the final release demo
- ✅ **Professor scored 4/4** on Usability, Installation/Security, Deliverables, and Scrum Board Organization
- ✅ **Complete production deployment** — app runs on Vercel, available 24/7

### Overall What Could Be Better
- ⚠️ **User story consistency** took until Sprint 3 to fully standardize — should be enforced from Sprint 0
- ⚠️ **Repo organization** was improved iteratively rather than planned upfront
- ⚠️ **Time estimation for AI tasks** was difficult in early sprints — ControlNet and SAM integration took longer than estimated

---

## Sprint Velocity Progression

![Team Velocity](images/team_velocity.png)

---

## Completed/Committed Ratio Progress

![C/C Ratio](images/cc_ratio.png)

---

## Final Project Summary

| Category | Delivered |
|----------|-----------|
| **Total Sprints** | 5 (Sprint 0 → Sprint 4) |
| **Total User Stories** | 34 stories completed |
| **Total Story Points** | 165 points across all sprints |
| **AI Models Integrated** | 5 (SD 1.5, ControlNet, YOLOv8, SAM, Inpainting) |
| **Design Styles** | 8 built-in + custom prompt |
| **React Components** | 10 frontend components |
| **API Endpoints** | 7 Flask REST endpoints |
| **Test Cases** | 14+ automated test cases |
| **Platforms Supported** | Web (desktop + mobile + tablet) |
| **Deployment** | Live on Vercel — 24/7 available |
| **Live URL** | https://ai-interior-designer-v2-m4z5.vercel.app |

---

> **Project Status: COMPLETE** ✅
> The AI Interior Designer v2 has been successfully designed, developed, tested, and deployed over 5 sprints as part of CS 691/692 Capstone Project, Spring 2026.

---

*AI Interior Designer v2 — CS 691/692 Capstone Project, Spring 2026 — Group 4*
