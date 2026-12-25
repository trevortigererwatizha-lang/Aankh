# Aankh - exam proctoring with a human in the loop

Django 5 + PostgreSQL (SQLite fallback). Students sit timed multiple-choice exams; examiners get **evidence to review**:
browser signals, periodic webcam snapshots and computer-vision checks. **Nothing is ever penalised automatically.**

## What is in the box (and what was actually run)

| Capability | Status in this build |
|---|---|
| Exams, timed attempts, auto-marking, roles (student / proctor / admin), consent screen | Built and tested (67 tests, SQLite and PostgreSQL 16) |
| Browser signals: tab hidden, window blur, full-screen exit, copy/cut/paste, right-click, camera denied/lost | Built; exercised in headless Chromium with a fake webcam (blur and paste events reached the server) |
| Webcam snapshots: upload, validation, EXIF stripping, downscale, private storage, retention purge | Built and tested |
| Quality checks (camera covered, blurry, **frozen frame**) | Built, NumPy only, tested |
| Person counting with OpenCV HOG | Built, runs with no weights. **Weak**: it only fired on some test images and missed others, so it only ever raises a low-severity "more than one person" flag |
| **YOLOv5** object detection (phone, book, laptop, extra people) | Letterbox / decode / NMS / flag mapping are tested with synthetic tensors. **The ONNX session was never run** - no weights were available. Needs `ml_models/yolov5s.onnx` |
| **MediaPipe** face landmarks -> gaze and head-turn | Gaze geometry tested with synthetic landmarks. **The MediaPipe call was never run** - no `.task` model was available (API class names were checked to exist in mediapipe 0.10.32). Needs `ml_models/face_landmarker.task` |
| **Keras** | **Not used.** TensorFlow/Keras were not available. The `Detector` interface (`.name`, `.analyse(rgb) -> (findings, metrics)`) is where a Keras model would plug in |
| **Emotion recognition** | **Deliberately not built** (see below) |
| Windows / macOS | Not tested (developed and tested on Linux) |

The demo data uses drawn pictures, and the multiple-people / phone flags on "ben" are **seeded**, labelled as such. Only the
"camera covered" flag on "chipo" comes from the real pipeline.

### Why there is no emotion recognition
Inferring emotion from faces has weak scientific support, performs unevenly across people, and would mark nervous or neurodivergent
students as "suspicious". It is also prohibited for education settings under the EU AI Act. Gaze is likewise approximate (reading a long
question looks like "looking away"), so gaze flags need several consecutive snapshots (3 of the last 4) before a flag is raised.

## Quick start (VS Code)
```
python -m venv .venv && .venv\Scripts\activate        # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python scripts/setup_local.py --seed                  # creates .env, the database, migrations, demo data
python manage.py runserver
```
Set `POSTGRES_PASSWORD` in `.env` first (or blank `POSTGRES_DB` to use SQLite). Open http://localhost:8000. Demo logins (password `demo12345`):
`examiner` (proctor), `admin`, students `asha`, `ben`, `chipo`, `dev`. Tests: `pytest`.
The camera needs `localhost` or HTTPS.

### Enabling the vision models (optional)
`pip install -r requirements-vision.txt`, then:
- **OpenCV HOG** works immediately.
- **YOLOv5:** in the ultralytics/yolov5 repo run `python export.py --weights yolov5s.pt --include onnx --imgsz 640` and copy the result to `ml_models/yolov5s.onnx` (output shape `[1, 25200, 85]`).
- **MediaPipe:** download the *Face Landmarker* `face_landmarker.task` bundle from Google's MediaPipe model page into `ml_models/`.
The reviewer sees which backend produced each flag. A backend that fails to load is reported and skipped; it can never break an exam.

## Privacy and safety design
- Explicit consent screen listing exactly what is recorded; no consent, no camera, no attempt.
- Snapshots are re-encoded (EXIF/GPS and trailing bytes dropped), max 640px, stored outside any public URL and served only to the examiner who owns the exam, admins and the student themselves (`Cache-Control: no-store`).
- Examiners see only their own exams' attempts; every view of an attempt and every deletion is written to an access log.
- `python manage.py purge_proctoring_data` deletes snapshots older than `RETENTION_DAYS` (default 30) - schedule it daily. Examiners can also delete an attempt's snapshots at once.
- Students can see a summary of what was flagged after submitting.
- Strict CSP (no inline scripts), CSRF on the JSON APIs, rate limits and caps on events and snapshots, event kinds whitelisted.
- The review "priority" score caps repeats of one signal so noise can't dominate. It is a guide to where to look, not a measure of guilt.

## Known limits
- Browser signals can be evaded (second device, virtual machine) and cause false alarms (a notification stealing focus). That is why they are flags, not penalties.
- Snapshots are periodic (default 20 s), so short events can be missed. There is no audio and no screen recording.
- Analysis runs inside the upload request; with YOLO/MediaPipe on slow machines move it to a task queue.
- One attempt per student per exam; questions lock once anyone has started.
