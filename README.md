# Wandershots

An earthy green travel and adventure photography platform

## Features
- User registration & authentication
- Public / private photo albums
- Bulk photo uploads
- Collaborator roles (viewer / contributor / admin)
- Full-text album search

## Quick Start

```bash
cd wandershots
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver 8006
```

Open http://localhost:8006

## Deploy (Render / Railway)
This project is ready for deployment on Render, Railway, or any Python web host that supports Django.

Recommended environment variables:
- `SECRET_KEY` — secure Django secret
- `DATABASE_URL` — Postgres connection URL
- `DEBUG=False`
- `ALLOWED_HOSTS` — space-separated hostnames, for example `myapp.onrender.com`

Render/CICD setup:
1. Create a new Web Service.
2. Choose `Python` environment.
3. Use the repository root for the app.
4. Set the build command:

```bash
pip install -r requirements.txt && python manage.py collectstatic --noinput && python manage.py migrate
```

5. Set the start command:

```bash
gunicorn config.wsgi --log-file -
```

6. Add environment variables in the dashboard.

Notes:
- `render.yaml` is included for Render-managed deployment.
- Static files are handled by Whitenoise.
- For file uploads in production, use an external storage service instead of local disk.
