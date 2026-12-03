# Face-Based Attendance Prototype

A Python prototype for face detection, face matching, and attendance reporting from a local camera.

> **Status:** Educational prototype. It has not been validated for real-world attendance decisions, and no accuracy or fairness evaluation is included.

## What it does

- Enrolls a person using several camera captures.
- Extracts face embeddings with InsightFace.
- Detects faces in camera frames using OpenCV.
- Compares embeddings with a locally stored gallery using cosine similarity.
- Requires a configurable match threshold and a margin over the second-best match.
- Confirms a match across multiple processed frames before recording attendance.
- Stores attendance records in SQLite.
- Produces a daily report and optional CSV export.
- Supports a teacher-confirmed manual attendance entry.

The current implementation uses the `buffalo_l` model and the CPU execution provider.

## Project structure

| File | Purpose |
| --- | --- |
| `attendance.py` | Camera loop, matching, and attendance marking |
| `enroll.py` | Enrollment and embedding capture |
| `face_engine.py` | InsightFace initialization, face filtering, and matching |
| `db.py` | SQLite schema and database operations |
| `report.py` | Attendance reports, CSV export, and manual confirmation |
| `config.py` | Camera, model, and matching configuration |
| `requirements.txt` | Python dependencies |

## Requirements

- Python 3
- A working webcam or supported camera
- A desktop environment capable of displaying OpenCV windows
- The packages listed in `requirements.txt`

Install dependencies:

```bash
python -m venv .venv
```

Activate the environment:

**Windows PowerShell**
```powershell
.venv\\Scripts\\Activate.ps1
```

**Linux / macOS**
```bash
source .venv/bin/activate
```

Install packages:

```bash
python -m pip install -r requirements.txt
```

## Basic usage

1. Review `config.py`, especially `CAMERA_INDEX` and the matching parameters.
2. Enroll an authorized participant:

   ```bash
   python enroll.py
   ```

3. Start the camera attendance prototype:

   ```bash
   python attendance.py
   ```

4. View today's report:

   ```bash
   python report.py
   ```

5. Export a CSV report:

   ```bash
   python report.py --csv
   ```

6. Record a manual attendance entry after human verification:

   ```bash
   python report.py --present STUDENT_CODE
   ```

The report script also accepts `--day YYYY-MM-DD` to report on a specified date.

## Configuration

The main settings are in `config.py`:

- `CAMERA_INDEX`: camera device index.
- `MODEL_NAME`: InsightFace model pack.
- `DET_SIZE`: detector input size.
- `MIN_DET_SCORE` and `MIN_FACE_SIZE`: face filtering thresholds.
- `MATCH_THRESHOLD`: minimum similarity for a candidate match.
- `MARGIN`: minimum difference between the best and second-best candidate.
- `CONFIRM_FRAMES`: consecutive processed frames required before marking attendance.
- `PROCESS_EVERY_N`: process one frame out of this many frames.
- `MAX_FACES`: maximum number of faces retained per frame.

These values are configuration parameters, not evidence of measured accuracy. They should not be treated as validated thresholds.

## Data and privacy

This project processes face images into biometric embeddings and stores participant details and attendance records locally. These are sensitive personal data.

- Use the system only with explicit, informed consent and the required institutional and legal authorization.
- Do not enroll classmates, staff, or other people without permission.
- Do not publish real face images, biometric embeddings, names, student identifiers, attendance databases, or exported attendance reports.
- Keep generated databases and embeddings outside version control.
- Restrict access to local data and delete it when it is no longer needed.
- Provide a non-biometric attendance option; a face match should never be the sole basis for an important decision.
- Test only with synthetic or consented sample data.

**Important repository note:** database and embedding files have previously been committed to this repository. If they contain real people's information, make the repository private immediately and remove those files from the repository and its history. Adding a `.gitignore` does not remove files that are already tracked.

## Limitations and future work

- No benchmark, accuracy report, or false-acceptance / false-rejection evaluation is included.
- Lighting, camera quality, pose, occlusion, and enrollment quality can affect matching.
- The current implementation is CPU-based.
- The prototype has not been assessed for demographic performance or suitability for consequential decisions.
- Automated tests and a reproducible evaluation protocol would be useful next steps.

## License

No license is currently specified. Unless a license is added, do not assume that reuse, modification, or redistribution is permitted.
