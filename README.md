# CampusFlow — Student Task & Deadline Manager

CampusFlow is a responsive student productivity web application built with **Python, Flask, SQLite and SQLAlchemy**. It gives each student a private workspace to organize coursework, track deadlines and monitor progress.

> Intermediate-level academic web development project. Designed as a clean, GitHub-ready portfolio project.

## Features

- Student registration, login and logout
- Secure password hashing with Werkzeug
- Per-user task ownership and access checks
- Create, edit, delete and complete tasks
- Priority levels: Low, Medium and High
- Status tracking: Pending, In Progress and Completed
- Optional due dates and overdue count
- Search by title or description; filter by status
- Dashboard summary cards
- Responsive interface for desktop and mobile
- CSRF protection on forms and state-changing requests
- Automated tests with pytest

## Technology stack

| Layer | Technology |
|---|---|
| Backend | Python 3.10+, Flask |
| Database | SQLite |
| ORM | Flask-SQLAlchemy |
| Authentication | Flask-Login |
| Forms and CSRF | Flask-WTF, WTForms |
| Frontend | HTML5, CSS3, vanilla JavaScript |
| Testing | pytest |

## Project structure

```text
campusflow/
├── app/
│   ├── __init__.py
│   ├── auth.py
│   ├── dashboard.py
│   ├── forms.py
│   ├── models.py
│   ├── templates/
│   │   ├── auth/
│   │   ├── dashboard/
│   │   └── base.html
│   └── static/
│       ├── css/style.css
│       └── js/main.js
├── tests/
│   ├── conftest.py
│   ├── test_auth.py
│   └── test_tasks.py
├── config.py
├── run.py
├── requirements.txt
├── .env.example
└── .gitignore
```

## Run locally

### 1. Requirements

- Python 3.10 or newer
- pip

### 2. Create and activate a virtual environment

**Windows (PowerShell):**
```powershell
python -m venv .venv
.venv\\Scripts\\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure environment

Copy `.env.example` to `.env`, then set a strong random `SECRET_KEY`.

**Windows:**
```powershell
Copy-Item .env.example .env
```

**macOS / Linux:**
```bash
cp .env.example .env
```

The app reads environment variables. To load `.env` automatically during local development, start it with Flask's dotenv support (installed with Flask) or export the variables in your terminal. The development fallback secret is not suitable for deployment.

### 5. Start the application

```bash
flask --app run.py run --debug
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000), create an account and add your first task.

The SQLite database is created automatically in the `instance/` directory.

## Run tests

```bash
pytest -q
```

## GitHub upload

From the project root:

```bash
git init
git add .
git commit -m "Initial commit: build CampusFlow student task manager"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/campusflow.git
git push -u origin main
```

Create an empty repository named `campusflow` on GitHub first. Do not upload your `.env`, database, virtual environment or secrets.

## Production checklist

Before deploying publicly:

- Set a strong, unique `SECRET_KEY` using your hosting provider's environment settings.
- Set `FLASK_DEBUG=0`.
- Use a production WSGI server such as Gunicorn (Linux hosting).
- Configure a persistent database and backups.
- Serve over HTTPS.
- Review dependency versions and update them regularly.
- Add database migrations (for example, Flask-Migrate) before evolving the schema.

This repository is a learning/portfolio starter and is not a substitute for a production security review.

## Future enhancements

- Calendar view and reminders
- Course and subject categories
- Export tasks to CSV
- Email notifications
- Dark mode
- Deployment with PostgreSQL

## License

This project is released under the MIT License. See [LICENSE](LICENSE).
