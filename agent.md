# Repository Agent Ledger — `student-attendance-system_PBL`

> Single-file repository ledger for AI agents and developers connected via GitHub.

## 1. Repository & Contact Metadata
- **Repository Name:** `student-attendance-system_PBL`
- **GitHub URL:** https://github.com/ayushkushwaha020/student-attendance-system_PBL
- **Default Branch:** `main`
- **Visibility:** Public
- **Primary Language:** Python
- **Description:** No repository description set on GitHub.
- **GitHub Created At:** `2026-10-01T14:19:53Z`
- **Last Pushed At:** `2026-10-22T18:01:18Z`

### Maintainer & Contributor Contacts
- `Ayush kushwaha <ayushkush880@gmail.com>`

## 2. Creation Details & Commit History
- **Total Commits (on `main` prior to ledger commit):** `120`
- **Initial Commit:** `ff8a16f` on `2026-10-01 20:07:14 +0530` by `Ayush kushwaha <ayushkush880@gmail.com>` — *Initialize attendance system repository*

### Commit Log
  1. `ff8a16f` | `2026-10-01 20:07:14 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Initialize attendance system repository
  2. `64c0749` | `2026-10-01 20:09:06 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add deployable attendance application
  3. `3954552` | `2026-10-01 20:09:12 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add Python dependencies
  4. `a74b465` | `2026-10-01 20:09:15 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add Render deployment configuration
  5. `c7f4364` | `2026-10-01 20:09:17 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add project gitignore
  - *... (95 intermediate commits omitted; run `git log` for full list) ...*
  101. `c559af6` | `2026-10-17 21:46:45 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Containerize the separate face inference service
  102. `f261721` | `2026-10-17 21:46:55 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Document FaceNet and InsightFace service setup
  103. `1914f2c` | `2026-10-17 21:47:44 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Integrate FaceNet and InsightFace recognition into attendance workflow
  104. `073b6f0` | `2026-10-17 21:48:19 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Connect live camera feeds to dual-model recognition and active lecture attendance
  105. `a1a5d47` | `2026-10-17 21:48:49 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Harden dual-model attendance matching and prevent duplicate audit events
  106. `78d56ff` | `2026-10-17 22:01:38 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Fix Render dynamic port expansion for inference container
  107. `c9b5450` | `2026-10-17 22:02:30 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Fix camera lecture selector Python syntax
  108. `7c08e4d` | `2026-10-17 22:03:14 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add admin control to process existing student face enrollments
  109. `cd6ae54` | `2026-10-17 22:04:40 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Escape recognition review script braces for Flask template
  110. `f72f078` | `2026-10-17 22:35:07 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Place lecture selector beside admin camera preview
  111. `364e812` | `2026-10-17 22:40:46 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add safe demo attendance mode and improve camera detector fallback
  112. `619dfcc` | `2026-10-22 22:53:21 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Allow longer cold-start face recognition requests
  113. `c5a8c1c` | `2026-10-22 22:58:34 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Remove dual-model face recognition
  114. `17df011` | `2026-10-22 22:58:46 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Use single-model InsightFace recognition
  115. `da6595d` | `2026-10-22 22:58:56 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Remove FaceNet dependencies
  116. `9259811` | `2026-10-22 22:59:07 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Document single-model recognition service
  117. `970535f` | `2026-10-22 23:08:25 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Allow arbitrary lecture selection in teacher demo branch
  118. `634ee42` | `2026-10-22 23:12:29 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Enable teacher demo attendance behavior
  119. `4d023bc` | `2026-10-22 23:27:04 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Show demo attendance below live camera feed
  120. `0b3d884` | `2026-10-22 23:31:17 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Fix demo attendance lecture selection

## 3. Commands & Scripts
```bash
pip install -r requirements.txt
pip install -r inference_service\requirements.txt
python app.py
```

## 4. Repository Structure
- **Top-Level Entries:** `data/`, `inference_service/`, `static/`, `.gitignore`, `48cb53a0-da4a-41b4-aa5a-727184d6d598.png`, `app.py`, `README.md`, `render.yaml`, `requirements.txt`, `UPGRADE_NOTES.md`
- `data/`: `semester_3_c.json`, `timetable_3_c.json`
- `inference_service/`: `Dockerfile`, `README.md`, `app.py`, `requirements.txt`
- `static/`: `attendai-logo.b64`, `attendai-logo.svg`

## 5. Architecture, Deployment & SEO Notes
- `requirements.txt` packages: `Flask>=3.1`, `Flask-SQLAlchemy>=3.1`, `psycopg[binary]>=3.2`, `pypdf>=6.0`, `gunicorn>=23.0`, `PyMuPDF>=1.26.0`, `pdfplumber>=0.11.0`
- `inference_service\requirements.txt` packages: `fastapi>=0.115,<1`, `uvicorn[standard]>=0.30,<1`, `numpy>=1.26,<2`, `opencv-python-headless>=4.10,<5`, `insightface==0.7.3`, `onnxruntime>=1.19,<2`
- Contains `render.yaml` Blueprint configuration for Render deployment.

## 6. README Excerpt
```markdown
# AI-Based Student Attendance System

Flask + SQLAlchemy university attendance platform with PostgreSQL support and SQLite local fallback.

## Live Demo

**Student Attendance System:** https://student-attendance-system-pbl.onrender.com

## Core Workflow

```text
Login
 │
 ├── Admin ──────► University / Attendance Management
 ├── Teacher ────► Assigned Lecture Attendance
 └── Student ────► Personal Attendance Dashboard
                         │
                         ▼
                 Recognition / Manual Review
                         │
                         ▼
                  Attendance + Audit Logs
                         │
                         ▼
                    CSV Reports
```
