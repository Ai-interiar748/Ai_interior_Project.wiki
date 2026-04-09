# User Stories — Full Product Backlog

> All user stories are written in the format: **"As a [user role], I want to [action] so that [benefit]."**
> Acceptance Criteria are listed within each story.

---

## Sprint 1 Stories (Completed)

| ID | User Story | Acceptance Criteria | Status |
|---|---|---|---|
| US-S1-01 | As a user, I want to upload a photo of my room so that the AI can analyze it | Photo uploads successfully; file size and type are validated | ✅ Done |
| US-S1-02 | As a user, I want the AI to generate a redesigned version of my room so that I can see a new look | Generated image is returned within a reasonable time | ✅ Done |
| US-S1-03 | As a user, I want to select a design style before generating so that the result matches my preference | Dropdown shows available styles; selection is passed to the AI correctly | ✅ Done |
| US-S1-04 | As a developer, I want the backend to expose a REST API so that the frontend and AI pipeline are decoupled | POST /generate-design endpoint returns image data | ✅ Done |

---

## Sprint 2 Stories (Completed)

| ID | User Story | Acceptance Criteria | Status |
|---|---|---|---|
| US-S2-01 | As a user, I want to see a before/after slider so that I can compare my original room and the redesign | Slider divides original and generated images; dragging changes the split | ✅ Done |
| US-S2-02 | As a user, I want the UI to look professional and polished so that the app feels trustworthy | Consistent color theme, GSAP animations, and responsive layout applied | ✅ Done |
| US-S2-03 | As a user, I want drag-and-drop image upload so that uploading is more intuitive | Image can be dropped onto the upload zone and processes correctly | ✅ Done |
| US-S2-04 | As a developer, I want improved error handling on the backend so that failed generations do not crash the app | Errors return descriptive messages; frontend shows user-friendly fallback | ✅ Done |

---

## Sprint 3 Stories (Completed)

| ID | User Story | Acceptance Criteria | Status |
|---|---|---|---|
| US-S3-01 | As a user, I want to see a loading progress bar during AI generation so I know the status | Progress bar shown with step labels; updates continuously | ✅ Done |
| US-S3-02 | As a user, I want to see a loading indicator for style previews so I know they are loading | Spinner shows per thumbnail; disappears when loaded | ✅ Done |
| US-S3-03 | As a user, I want to see multiple style options so I can compare designs | 8 distinct style thumbnails are generated and displayed | ✅ Done |
| US-S3-04 | As a user, I want to view a style in full size so I can see details clearly | Clicking thumbnail opens full-size modal; closable via X or outside click | ✅ Done |
| US-S3-05 | As a user, I want to compare original and generated images so I can see changes | Side-by-side modal shows both images clearly labeled | ✅ Done |
| US-S3-06 | As a user, I want to zoom and move the image so I can check details | Scroll zooms in/out; drag pans the image; smooth interaction | ✅ Done |
| US-S3-07 | As a user, I want to download the generated image so I can save it | Download button saves image to device without errors | ✅ Done |

---

## Sprint 4 Stories (Planned)

| ID | User Story | Acceptance Criteria | Status |
|---|---|---|---|
| US-S4-01 | As a user, I want a side-by-side comparison view so that I can easily compare designs | 3-panel layout with download option | 🔄 Planned |
| US-S4-02 | As a user, I want an undo option so that I can revert my last change | Undo button restores the previous image state correctly | 🔄 Planned |
| US-S4-03 | As a user, I want to share generated images so that I can reuse or send them | Share button allows copy image and copy caption | 🔄 Planned |
| US-S4-04 | As a user, I want to enter custom prompts so that I can personalize designs | Input box accepts prompts and shows example chips | 🔄 Planned |
| US-S4-05 | As a user, I want to furnish a room using AI so that I can add furniture to my design | Furnish feature works using inpainting and updates the image | 🔄 Planned |
| US-S4-06 | As a user, I want room-specific furniture options so that suggestions match my room | Furniture categories change based on selected room type | 🔄 Planned |
| US-S4-07 | As a user, I want color palettes applied to previews so that I see accurate results | Selected palette is reflected in preview thumbnails | 🔄 Planned |
| US-S4-08 | As a user, I want stronger color control so that designs match my selection better | Higher guidance scale enforces palette consistency | 🔄 Planned |
| US-S4-09 | As a user, I want to view my past generations so that I can revisit designs | History panel displays previously generated images | 🔄 Planned |
