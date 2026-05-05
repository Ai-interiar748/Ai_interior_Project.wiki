# Sprint 4 Retrospective

**Sprint Duration:** April 8 – May 6, 2026  
**Team:** Nirav Borda, Purvam, Jenil, Prashant  
**Total Story Points:** 50 committed → 50 completed (100%)

---

## What Went Well ✅

- **ControlNet integration worked better than expected** — room structure (walls, windows, doors) is perfectly preserved across all style transfers, a major upgrade over Sprint 3's basic img2img approach
- **100% Completed/Committed ratio** — all 7 stories finished within the sprint, our best performance across all sprints
- **Firebase auto-connect eliminated manual URL setup** — users no longer need to copy/paste the Colab ngrok URL; it registers automatically
- **Object editing pipeline worked first try** — YOLOv8 → SAM → Inpainting chain produced clean results with no surrounding pixel contamination
- **Team communication was consistent** — daily async check-ins kept everyone aligned throughout the sprint

---

## What Can Be Improved ⚠️

- **Story point estimation** — ControlNet integration was estimated at 8 points but took 13; large AI tasks are harder to estimate accurately
- **Testing was concentrated at end of sprint** — should run test cases within 24 hours of each feature merge, not all at once at the end
- **User story template consistency** — some stories in previous sprints were missing complete Acceptance Criteria; all Sprint 4 stories now follow the full template
- **Repo organization** — code directory structure needs clearer grouping; addressed for Sprint 5

---

## Action Items for Sprint 5 📋

| Action | Owner | Due |
|--------|-------|-----|
| Break all stories > 5 pts into sub-tasks before sprint starts | All members | Sprint 5 Day 1 |
| Run test cases within 24 hours of every feature merge | Jenil, Prashant | Ongoing |
| Ensure all stories have full Acceptance Criteria before sprint starts | Nirav | Sprint 5 Day 1 |
| Improve repo folder structure and README directory map | Nirav | Sprint 5 Day 2 |
| Daily progress update on Discord | Purvam | Ongoing |

---

## Sprint 4 Velocity Summary

| Metric | Value |
|--------|-------|
| Story Points Committed | 50 |
| Story Points Completed | 50 |
| Velocity (this sprint) | 50 pts |
| Historical Average (S1–S4) | 37.7 pts |
| Completed/Committed Ratio | **100%** |
| Stories Carried Over | **0** |