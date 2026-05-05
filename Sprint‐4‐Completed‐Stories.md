# Sprint 4 — Completed Stories & Acceptance Criteria

**Sprint Duration:** April 8 – May 6, 2026  
**Total Committed:** 50 story points  
**Total Completed:** 50 story points (100%) ✅

---

## US-008 — Object Editor (13 pts) ✅

**As a user, I want to edit individual furniture items in the generated image so that I can customize specific objects without changing the whole room.**

**Acceptance Criteria:**
- Given a styled image is generated, when I click "Edit Objects," then YOLOv8 detects furniture and displays clickable chips (sofa, chair, table, lamp, etc.)
- Given I select an object chip and type a description, when I click Apply, then only that object is replaced using SAM masking + Inpainting — all surrounding pixels remain unchanged
- Given I complete one edit, then I can select another object and continue editing (chain editing)
- Given I made an edit I don't like, when I press Ctrl+Z, then the image reverts to the pre-edit version

**Implementation:** YOLOv8 (15% confidence threshold) → SAM pixel-precise mask → SD Inpainting

---

## US-012 — FurnishRoom Feature (8 pts) ✅

**As a user, I want to furnish an empty room with specific furniture items so that I can see how it would look fully decorated.**

**Acceptance Criteria:**
- Given I click "Furnish Room," then I can select from 5 room types: Living Room, Bedroom, Kitchen, Home Office, Dining Room
- Given I select a room type, then category-specific furniture options appear (Seating, Tables, Lighting, Storage, Decor, Plants)
- Given I select furniture items and click Generate, then the AI places those items naturally in the room
- Given I want an item not in the list, then I can type it in the custom input field and it is included in the generation

---

## US-014 — Undo Last Edit (3 pts) ✅

**As a user, I want to undo my last object edit so that I can revert a change I don't like.**

**Acceptance Criteria:**
- Given I have made an object edit, when I press Ctrl+Z, then the image reverts to the version before that edit
- Given I have not made any edits, then Ctrl+Z shows a toast "Nothing to undo"
- Given I undo an edit, then I can apply a different edit to the same object

---

## TECH-04 — ControlNet + Canny Edge Detection (13 pts) ✅

**As a developer, I want to integrate ControlNet so that the AI preserves the room's structural layout during style transfer.**

**Acceptance Criteria:**
- Given a room photo is uploaded and a style is selected, when generation completes, then the walls, windows, and doors in the output match the original photo exactly
- Given ControlNet is active, then the structural SSIM score between input edges and output edges is > 0.85
- Given Colab is connected, then ControlNet mode is used automatically for all generations

**Implementation:** Canny edge filter → ControlNet conditioning → Stable Diffusion 1.5 (~25 steps, strength 0.75)

---

## TECH-05 — StyleComparison 3-Panel Component (5 pts) ✅

**As a user, I want to compare my current design side-by-side with another style so that I can make an informed choice.**

**Acceptance Criteria:**
- Given a design has been generated, when I click "Compare Styles," then a 3-panel view shows: original room | current style | selected comparison style
- Given I click a style thumbnail in the comparison view, then the third panel updates to show that style
- Given I close the comparison view, then I return to the standard result view

---

## TECH-06 — Error Handling Overhaul (5 pts) ✅

**As a user, I want clear, non-blocking error messages so that I am not interrupted by browser alert popups.**

**Acceptance Criteria:**
- Given any API request fails, then a toast notification appears (not an alert() popup) with a clear error message
- Given the backend returns an HTML 500 error (not JSON), then the app catches it and shows "Server error — please try again"
- Given Colab disconnects mid-session, then a toast shows "Connection lost — please restart Colab" without crashing the app

---

## TECH-07 — Colab Health Status Fix (3 pts) ✅

**As a developer, I want the health check to correctly detect both old and new Colab response formats.**

**Acceptance Criteria:**
- Given Colab returns `{ status: "Full" }`, then the frontend shows the green "Live" indicator
- Given Colab returns `{ status: "ok" }` (new format), then the frontend correctly shows the green "Live" indicator
- Given Flask is running but Colab is not connected, then the frontend shows "Partial" (yellow) status

---

## Sprint 4 Summary Table

| Story ID | Feature | Story Points | Status |
|----------|---------|-------------|--------|
| US-008 | Object Editor (YOLOv8 + SAM + Inpainting) | 13 | ✅ Complete |
| US-012 | FurnishRoom Feature | 8 | ✅ Complete |
| US-014 | Undo Last Edit (Ctrl+Z) | 3 | ✅ Complete |
| TECH-04 | ControlNet + Canny Edge Detection | 13 | ✅ Complete |
| TECH-05 | StyleComparison 3-Panel Component | 5 | ✅ Complete |
| TECH-06 | Error Handling Overhaul | 5 | ✅ Complete |
| TECH-07 | Colab Health Status Fix | 3 | ✅ Complete |
| **Total** | | **50 pts** | **100%** |