# Blog with Django

A simple blog built with Django to practice backend development. As a frontend developer at heart, I integrated custom templates.

## Features
- Post creation and listing.
- Authentication via Django admin.
- Responsive and minimalist interface.

## How to run
1. Clone this repository
2. Create and activate a virtual environment:
   - Windows (PowerShell): `python -m venv env; .\env\Scripts\Activate.ps1`
   - Linux/macOS: `python -m venv env && source env/bin/activate`
3. `pip install -r requirements.txt`
4. Set the environment variables (development):
   - Windows (PowerShell): `$env:DJANGO_DEBUG = "true"`
   - Linux/macOS: `export DJANGO_DEBUG=true`
5. `cd blog_project`
6. `python manage.py migrate`
7. `python manage.py createsuperuser`
8. `python manage.py runserver`

### Environment variables
| Variable | Purpose | Default |
|---|---|---|
| `DJANGO_DEBUG` | `true` for local development | `false` |
| `DJANGO_SECRET_KEY` | Secret key; required when `DJANGO_DEBUG` is not `true` | dev-only key in debug |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated host names | `localhost,127.0.0.1` |

## Tech Stack
- Backend: Django 5.2
- Frontend: Django templates + Bootstrap 5
- Database: SQLite (use another database in production)

Thanks!