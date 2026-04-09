# Application Test Cases

> Test cases are written for Sprint 3 user stories only, as per the Sprint 3 submission requirements.
> For Sprint 1 and Sprint 2 test cases, see the respective sprint backlog pages.

---

## Sprint 3 Test Cases

| Test ID | Story ID | Test Description | Preconditions | Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|---|
| TC-S3-01-01 | US-S3-01 | Progress bar appears on generation start | App loaded, image uploaded | Click "Generate" | Progress bar appears with step labels | Progress bar appeared with steps | ✅ Pass |
| TC-S3-01-02 | US-S3-01 | Progress bar completes and disappears | Generation in progress | Wait for generation to finish | Progress bar reaches 100% and hides | Progress bar reached 100% and hid | ✅ Pass |
| TC-S3-01-03 | US-S3-01 | Progress bar works on slow connection | Slow network simulated | Trigger generation | Steps display without blank/frozen screen | Steps displayed correctly | ✅ Pass |
| TC-S3-02-01 | US-S3-02 | Loading indicator visible during preview generation | Image uploaded | Click "Generate All Styles" | Spinner appears over each thumbnail | Spinners appeared per thumbnail | ✅ Pass |
| TC-S3-02-02 | US-S3-02 | Loading indicator disappears after previews load | Previews loading | Wait for all 8 to load | All spinners disappear; thumbnails show | All spinners disappeared | ✅ Pass |
| TC-S3-03-01 | US-S3-03 | Exactly 8 thumbnails generated | Image uploaded | Trigger style previews | 8 thumbnails displayed in the gallery | 8 thumbnails displayed | ✅ Pass |
| TC-S3-03-02 | US-S3-03 | Each thumbnail is visually distinct | 8 thumbnails shown | Visual inspection of thumbnails | Each thumbnail looks different from others | Each thumbnail was visually distinct | ✅ Pass |
| TC-S3-03-03 | US-S3-03 | Thumbnail labels are correct | 8 thumbnails shown | Read each thumbnail's label | Labels match the 8 style names correctly | Labels matched correctly | ✅ Pass |
| TC-S3-04-01 | US-S3-04 | Full-size modal opens on thumbnail click | 8 thumbnails visible | Click any thumbnail | Modal opens displaying the selected style image | Modal opened with selected image | ✅ Pass |
| TC-S3-04-02 | US-S3-04 | Modal closes on X click or outside click | Modal is open | Click X button or outside modal | Modal closes and returns to gallery | Modal closed correctly | ✅ Pass |
| TC-S3-05-01 | US-S3-05 | Comparison modal shows both images side by side | Generation complete | Click "Compare" button | Side-by-side modal opens with both images | Both images displayed side by side | ✅ Pass |
| TC-S3-05-02 | US-S3-05 | Images are clearly labeled in comparison modal | Comparison modal open | Inspect the modal | "Original" and "Generated" labels visible | Labels were clearly visible | ✅ Pass |
| TC-S3-06-01 | US-S3-06 | Scroll up zooms in on image | Generated image displayed | Scroll up with mouse wheel | Image zooms in smoothly | Image zoomed in smoothly | ✅ Pass |
| TC-S3-06-02 | US-S3-06 | Scroll down zooms out on image | Image zoomed in | Scroll down with mouse wheel | Image zooms out smoothly | Image zoomed out smoothly | ✅ Pass |
| TC-S3-06-03 | US-S3-06 | Drag pans the image when zoomed | Image zoomed in | Click and drag the image | Image pans following cursor | Image panned correctly | ✅ Pass |
| TC-S3-07-01 | US-S3-07 | Download button saves image to device | Generated image visible | Click "Download" button | Browser saves image file to device | Image downloaded successfully | ✅ Pass |
| TC-S3-07-02 | US-S3-07 | Downloaded file is correct and openable | Image downloaded | Open the downloaded file | File opens and matches the generated design | File opened correctly | ✅ Pass |
| TC-S3-07-03 | US-S3-07 | Download works without errors | App loaded normally | Click download | No error messages appear; download initiates | No errors occurred | ✅ Pass |
