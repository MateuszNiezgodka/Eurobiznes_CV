# Eurobiznes CV – Project TODO

**Game:** Eurobiznes (Polish version of Monopoly)  
**Constraints:** Classical computer vision only (**no neural networks**, no ready-made game engine libraries).

---

## Grade 3.0 (Core Requirements)

### 1. Project Setup & Structure
- [ ] Add core dependencies to `pyproject.toml` (`opencv-contrib-python`, `numpy`, `matplotlib`).
- [x] Organize the project into simple, readable modules (`src/board/`, `src/elements/`, `src/tracking/`, `src/events/`, `src/visualization/`).
- [ ] Write a short `README.md` with installation and run instructions (plus a link to the dataset once uploaded).

### 2. Dataset Preparation (Own Video Recordings)
Record at least **9 video clips** of real Eurobiznes gameplay (**1–5 minutes** each), split into 3 difficulty levels:
- [ ] **Easy (≥ 3 clips):** Tripod/stable camera, even lighting, top-down/clear view of the board, no hand occlusions.
- [ ] **Medium (≥ 3 clips):** Varying lighting, shadows, and light reflections on the board/cards.
- [ ] **Difficult (≥ 3 clips):** Medium conditions + slightly angled camera, partial hand occlusion, minor camera shake.
- [ ] Make sure clips include pawns moving, dice rolls, and chance cards (so the same dataset works for Grade 4 too).
- [ ] Upload the dataset externally (e.g., Google Drive) so code and report can be submitted without raw videos.

### 3. Game Board Detection
- [ ] Detect the square Eurobiznes board automatically (do **not** hard-code coordinates).
  - Simple approach: grayscale/HSV segmentation or Canny edges → largest 4-corner contour (`cv2.approxPolyDP`) → sort the 4 corners.
- [ ] Warp the detected board to a top-down square view via perspective transform (`cv2.getPerspectiveTransform` + `cv2.warpPerspective`).
  - Also helps handle the slightly angled camera in `difficult` clips.
- [ ] Compute the 40 outer field ROIs (and the inner board ROI for dice & chance cards) mathematically from the warped board dimensions.
- [ ] Add a simple fallback (e.g., reuse the last valid homography matrix if hands briefly occlude a board corner).

### 4. Detection of 3 Game Element Types (Excluding the Board)
All positions must be derived from the detected/warped board coordinates (no hard-coded screen positions). Keep it simple with the 3 clearest elements:
- [ ] **Pawns (2–4 distinct solid colors, e.g., red, blue, yellow, green):**
  - Search within the 40 outer field strip.
  - Detect via HSV color masks + morphological opening/closing + contour area filtering.
  - Map each pawn's center to its current board field index (`0–39`).
- [ ] **Dice (2 standard white six-sided dice with black pips):**
  - Search inside the inner board region.
  - Detect via high-value / low-saturation (white) HSV mask + contour area & squareness (aspect ratio) filtering.
- [ ] **Chance Cards (large blue and red rectangular cards):**
  - Search inside the board area.
  - Detect via blue/red HSV masks + large rectangular contour filtering (easily separated from pawns by size and shape).

*(Optional alternative items from proposal if needed: white houses / red hotels, banknotes / property deeds.)*

### 5. Movement Tracking (At Least 1 Game Element)
**Important requirement:** The tracking algorithm **must be different** from the detection algorithm.
- [ ] Pick at least 1 element to track (recommended: **pawns** or **dice**).
- [ ] Implement a distinct tracker, for example:
  - **Option A (OpenCV tracker):** Initialize `cv2.TrackerCSRT` or `cv2.TrackerKCF` from the HSV detector's bounding box, and periodically re-sync if tracking drifts.
  - **Option B (Simple custom tracker):** Lucas-Kanade optical flow (`cv2.calcOpticalFlowPyrLK`) or a lightweight Kalman filter / nearest-neighbor trajectory tracker.
- [ ] Draw the tracked bounding box and movement trail (recent centroid history) on the video.

### 6. Output Visualization & Intermediate Step Exports
- [ ] Generate annotated output video(s) showing:
  - Detected board outline / warped top-down view & 40 field grid.
  - Bounding boxes and labels for detected pawns, dice, and chance cards.
  - Active tracker box and movement path.
- [ ] Add a `--save-debug` / debug mode that saves **intermediate processing images** for an example frame (original → edges/masks → detected board corners → warped board → element masks → final detections) for the report.

### 7. Report (`.pdf` or `.html`) & Presentation
- [ ] Include **Milestone 1 info**: team members, chosen game (Eurobiznes), short description, in-game items, and 5 gameplay events.
- [ ] Add **Dataset section**: recording conditions for easy/medium/difficult, clip list/lengths, and a few sample frames.
- [ ] Add **Methodology & Intermediate Results**: explain each classical CV step and include the saved intermediate step images for an example frame.
- [ ] Add **Analysis & Conclusions**: discuss what worked on easy clips vs. issues on medium/difficult clips (glare, shadows, hand occlusion, camera angle) and possible improvements.
- [ ] Add **References** (e.g., OpenCV documentation, Canny edge detection, perspective transform, CSRT/KCF or optical flow).
- [ ] Prepare a **max 5-minute live presentation** with a couple of short annotated demo clips.

---

## Grade 4.0 (Optional Extensions if we decide to go for 4)

Everything from Grade 3.0, plus:

### 1. Six-Sided Die Pip Recognition
- [ ] Crop each detected die from the warped frame (once the die is roughly stationary for a few frames).
- [ ] Segment dark pips inside the white die face using grayscale thresholding (e.g., Otsu or adaptive threshold) inside an eroded inner crop (to ignore die borders).
- [ ] Count pips using `cv2.SimpleBlobDetector` (or contour filtering by area & circularity, clamped to `1–6`).
- [ ] Compute the total roll value (sum of pips on both dice) and display it on screen.

### 2. Detection of at Least 2 Gameplay Events (With On-Screen Messages)
Pick the 2 most straightforward events from our proposal:
- [ ] **Event 1 – Dice Roll (`dice_roll`):**
  - Trigger when dice transition from moving/absent → stationary for *N* consecutive frames, and read the pip sum.
  - Display an on-screen banner/message for a few seconds (e.g., `EVENT: Dice rolled (sum = 7)`).
- [ ] **Event 2 – Pawn Move (`pawn_move`):**
  - Trigger when a tracked pawn's field index changes and stays stable on the new field for *N* frames.
  - Display an on-screen message (e.g., `EVENT: Blue pawn moved (Field 0 -> Field 7)`).
- [ ] *(Alternative event if easier in recorded clips: `chance_card_drawn` when a blue/red chance card appears/moves outside the deck area.)*
- [ ] Export detected events with timestamps to a CSV file (e.g., `outputs/<video>_predicted_events.csv`).

### 3. Ground-Truth Annotations (CSV)
- [ ] Watch the dataset clips and record ground-truth events in CSV format:
  - Columns: `video_name,event_type,timestamp_sec,details`
  - Example: `easy_01.mp4,dice_roll,14.5,7`
  - Example: `easy_01.mp4,pawn_move,19.0,blue:0->7`

### 4. Event Detection Evaluation
- [ ] Write a small `evaluate.py` script that matches predicted events against ground-truth CSV events within a fixed time tolerance window (e.g., `±2.5s` or `±3.0s`, 1-to-1 matching).
- [ ] Compute **Precision, Recall, and F1-score separately for each event type** (`dice_roll`, `pawn_move`).
- [ ] Optionally break down metrics by difficulty level (`easy`, `medium`, `difficult`).
- [ ] Add the evaluation methodology, metric tables, and error analysis to the final report.
