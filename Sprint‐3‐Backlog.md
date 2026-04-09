# Sprint 3 Backlog

> **Sprint Goal:** Enhance the user experience with real-time progress feedback, multiple design previews, advanced image interaction, and download capability.
>
> **Story Points Committed:** 16 SP | **Story Points Completed:** 16 SP | **Completion:** 100%

---

## ✅ Sprint 3 User Stories, Acceptance Criteria, and Test Cases

---

### US-S3-01 — Loading Progress Bar (AI Generation)

**As a user, I want to see a loading progress bar during AI generation so I know the status.**

**Acceptance Criteria:**
- Progress bar is displayed immediately when generation starts
- Steps are shown clearly (e.g., "Analyzing image...", "Applying style...", "Finalizing...")
- Progress updates continuously and does not freeze

**Test Cases:**
| Test ID | Steps | Expected Result | Status |
|---|---|---|---|
| TC-S3-01-01 | Upload a room image and click "Generate" | Progress bar appears with step labels | ✅ Pass |
| TC-S3-01-02 | Wait for generation to complete | Progress bar reaches 100% and disappears | ✅ Pass |
| TC-S3-01-03 | Trigger generation on a slow connection | Steps still display; no blank/frozen screen | ✅ Pass |

---

### US-S3-02 — Loading Indicator for Style Previews

**As a user, I want to see a loading indicator for style previews so I know they are loading.**

**Acceptance Criteria:**
- Loading indicator is visible while style previews are generating
- Indicator disappears automatically once all previews are loaded
- Each preview thumbnail shows a skeleton/spinner until its image is ready

**Test Cases:**
| Test ID | Steps | Expected Result | Status |
|---|---|---|---|
| TC-S3-02-01 | Click "Generate All Styles" | Loading indicator appears over each thumbnail | ✅ Pass |
| TC-S3-02-02 | Wait for previews to finish loading | All indicators disappear and thumbnails are visible | ✅ Pass |

---

### US-S3-03 — Multiple Style Previews (8 Thumbnails)

**As a user, I want to see multiple style options so I can compare designs.**

**Acceptance Criteria:**
- System generates and displays exactly 8 style thumbnails
- Each thumbnail corresponds to a distinct design style
- All 8 thumbnails are visually different from one another

**Test Cases:**
| Test ID | Steps | Expected Result | Status |
|---|---|---|---|
| TC-S3-03-01 | Upload a room image and trigger style previews | Exactly 8 thumbnail images are displayed | ✅ Pass |
| TC-S3-03-02 | Visually inspect the 8 thumbnails | Each thumbnail appears visually distinct | ✅ Pass |
| TC-S3-03-03 | Check thumbnail labels | Labels correctly identify each of the 8 styles | ✅ Pass |

---

### US-S3-04 — Full-Size Modal for Style Preview

**As a user, I want to view a style in full size so I can see details clearly.**

**Acceptance Criteria:**
- Clicking any thumbnail opens a larger modal view of that image
- The image is displayed in full resolution and is clearly visible
- Modal can be closed (via X button or clicking outside)

**Test Cases:**
| Test ID | Steps | Expected Result | Status |
|---|---|---|---|
| TC-S3-04-01 | Click a thumbnail | Full-size modal opens with the selected style image | ✅ Pass |
| TC-S3-04-02 | Click outside the modal or the close button | Modal closes and returns to gallery view | ✅ Pass |

---

### US-S3-05 — Original vs Generated Comparison Modal

**As a user, I want to compare original and generated images so I can see the transformation.**

**Acceptance Criteria:**
- Both original and generated images are displayed side by side
- Both images are clearly labeled ("Original" / "Generated")
- Comparison view is accessible from the result screen

**Test Cases:**
| Test ID | Steps | Expected Result | Status |
|---|---|---|---|
| TC-S3-05-01 | After generation, click "Compare" | A side-by-side modal opens showing both images | ✅ Pass |
| TC-S3-05-02 | Inspect both images in modal | Labels "Original" and "Generated" are clearly shown | ✅ Pass |

---

### US-S3-06 — Zoom & Pan on Generated Image

**As a user, I want to zoom and move the image so I can check specific details.**

**Acceptance Criteria:**
- Scroll wheel zooms in and out on the generated image
- Dragging the image allows panning when zoomed in
- Interaction is smooth without lag

**Test Cases:**
| Test ID | Steps | Expected Result | Status |
|---|---|---|---|
| TC-S3-06-01 | Scroll up over the generated image | Image zooms in smoothly | ✅ Pass |
| TC-S3-06-02 | Scroll down over the generated image | Image zooms out smoothly | ✅ Pass |
| TC-S3-06-03 | Click and drag the image while zoomed in | Image pans correctly following the cursor | ✅ Pass |

---

### US-S3-07 — Download Generated Image

**As a user, I want to download the generated image so I can save it for later use.**

**Acceptance Criteria:**
- A download button is clearly visible on the result screen
- Clicking download saves the generated image to the user's device
- Downloaded file is the correct image with no errors

**Test Cases:**
| Test ID | Steps | Expected Result | Status |
|---|---|---|---|
| TC-S3-07-01 | Click the "Download" button | Browser saves the image to the device | ✅ Pass |
| TC-S3-07-02 | Open the downloaded file | Image opens correctly and matches the generated design | ✅ Pass |
| TC-S3-07-03 | Test download on a slow connection | Download initiates and completes without error | ✅ Pass |

---

## 📊 Stories Completed vs Not Completed

| Category | Count | Items |
|---|---|---|
| ✅ Stories Completed | 7 / 7 | US-S3-01, US-S3-02, US-S3-03, US-S3-04, US-S3-05, US-S3-06, US-S3-07 |
| ❌ Stories Not Completed | 0 | None — 100% of Sprint 3 backlog delivered |
