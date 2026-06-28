# 🏙️ CivicFix — Citizen Issue Reporting System

CivicFix is a web platform that gives citizens a single, centralized place to report local civic issues (potholes, broken streetlights, garbage, etc.) with a photo and location, and lets local government staff track each issue from report → assignment → resolution → citizen-verified closure.

The goal is to replace scattered phone calls and unanswered complaints with one transparent pipeline that both citizens and the department can see.

## Features

- **Citizen portal** — report an issue with a photo, a description, and a map location (defaults to a fallback location if GPS isn't available)
- **Admin dashboard** — view all incoming reports, assign them to a field worker, and message the citizen back
- **Worker portal** — each worker sees only their assigned tasks, uploads a "proof of completion" photo + comment to close them out
- **Citizen verification loop** — once a worker marks a task complete, the citizen (or admin) can verify it before it's archived
- **Role-based login** — separate `citizen` / `worker` / `admin` access via session-based auth

## Tech Stack

- **Backend:** Python, Flask
- **Database:** SQLite
- **Frontend:** Server-rendered HTML/CSS/JS (Jinja2 templates), Leaflet.js for the map view
- **File handling:** Werkzeug `secure_filename` for safe image uploads

## Project Structure

```
civicfix/
├── app.py              # Flask app: all routes (citizen, admin, worker, auth)
├── setup_db.py          # Creates the SQLite schema + seeds demo accounts
├── requirements.txt
├── templates/
│   ├── index.html        # Citizen-facing report form + live feed
│   ├── admin.html        # Admin dashboard (assign / message / clear history)
│   ├── worker.html        # Worker task list + proof-of-completion upload
│   └── login.html         # Shared login screen for all roles
└── static/
    └── uploads/          # Uploaded report & proof-of-completion photos
```

## How It Works

1. A **citizen** submits a report with a photo, description, and location → stored with status `Pending`.
2. An **admin** reviews the queue and assigns it to a worker → status becomes `Assigned`.
3. The **worker** completes the fix in the field, uploads a proof photo and comment → status becomes `Completed`.
4. The **citizen/admin verifies** the fix → status becomes `Verified` and it moves into history.

All of this lives in one SQLite table (`Reports`), so the full lifecycle of an issue is always auditable.

## Getting Started

### Prerequisites
- Python 3.9+

### Installation

```bash
git clone https://github.com/<your-username>/civicfix.git
cd civicfix
pip install -r requirements.txt
python setup_db.py      # creates civicfix.db with demo accounts
python app.py
```

The app will be running at `http://localhost:5000`.

### Demo Accounts

`setup_db.py` seeds these accounts so you can try every role immediately:

| Role   | Username | Password |
|--------|----------|----------|
| Admin  | admin    | admin123 |
| Worker | Worker1  | pass1    |
| Worker | Worker2  | pass2    |
| Worker | Worker3  | pass3    |

> ⚠️ **These are demo credentials for local testing only.** See [Known Limitations](#known-limitations--roadmap) below — do not deploy this as-is with these credentials on a public server.

## Known Limitations & Roadmap

This was built as a learning project to practice full-stack development end-to-end. Things I'd tackle next to make it production-ready:

- **Password hashing** — passwords are currently stored as plain text; the next step is `werkzeug.security.generate_password_hash` / `check_password_hash`
- **Secret management** — `app.secret_key` should come from an environment variable, not be hardcoded
- **Auth on every route** — a couple of internal routes (e.g. `delete_report`, `assign_task`) should explicitly re-check the session role server-side, not just rely on the UI hiding buttons
- **File upload hardening** — validate file size/extension server-side beyond MIME-type sniffing, and store uploads outside the web-served static path in production
- **Pagination** — the report feed currently loads all rows; this should be paginated for a city-scale deployment

## License

MIT — see [LICENSE](LICENSE).
