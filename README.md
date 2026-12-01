# Blood Donation System

A web app to connect blood donors, receivers, and hospitals with location-based matching and request management.

## Features
- Donor, receiver, and hospital registration/login
- Location selection with Google Maps
- Request sending, acceptance, and rejection workflow
- Email notification on request acceptance
- Distance calculation using Haversine formula

## Tech Stack
- **Backend:** Flask, SQLite, Flask-Mail
- **Frontend:** HTML/CSS/JavaScript

## Project Structure
```
backend/
  app.py
  requirements.txt
  schema.sql
frontend/
  index.html
  login.html
  signup_donor.html
  signup_receiver.html
  signup_hospital.html
  dashboard_donor.html
  dashboard_receiver.html
  dashboard_hospital.html
static/
  (images, css, js)
```

## Prerequisites
- Python 3.10+
- Google Maps API key (for signup pages)
- SMTP credentials (for email notifications)

## Environment Variables
Create a `.env` file at the project root:
```
FLASK_SECRET_KEY=your_secret_key
GOOGLE_MAPS_API_KEY=your_google_maps_api_key
MAIL_SERVER=smtp.gmail.com
MAIL_PORT=587
MAIL_USE_TLS=true
MAIL_USERNAME=your_email@gmail.com
MAIL_PASSWORD=your_app_password
PORT=8081
```

> `.env` is ignored by git. See `.env.example` for reference.

## Setup
```bash
# from project root
python -m venv .venv
# Windows
.\.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

pip install -r backend/requirements.txt
```

## Run
```bash
python backend/app.py
```
Open http://localhost:8081

## Deployment Notes

### Deploy on Render
1. Push the repository to GitHub (the project root containing `render.yaml`, `Dockerfile`, `requirements.txt`, `backend/`, `frontend/`, `static/`).
2. In Render, choose **New + -> Blueprint** (uses `render.yaml` automatically) or **New + -> Web Service**:
   - **Build Command:** `pip install -r backend/requirements.txt`
   - **Start Command:** `gunicorn --chdir backend app:app --bind 0.0.0.0:$PORT --workers 2 --threads 4 --timeout 120`
   - **Health Check Path:** `/health`
   - Or select **Docker** runtime to build from `Dockerfile`.
3. Set environment variables (`FLASK_SECRET_KEY`, `GOOGLE_MAPS_API_KEY`, `MAIL_USERNAME`, `MAIL_PASSWORD`, etc.).
4. Note: Render's free tier uses ephemeral storage (`/tmp/blood_donation.db`). For persistent SQLite storage on a paid Render plan, attach a Persistent Disk (e.g. `/var/data`) and set `DATABASE_PATH=/var/data/blood_donation.db`.

### Run with Docker
```bash
# Build and run with Docker Compose (recommended for local persistence)
docker compose up --build

# Or build and run with plain Docker
docker build -t arogya-deeksha .
docker run -p 8081:8081 --env-file .env arogya-deeksha
```
Open http://localhost:8081

- Never commit real API keys or passwords.

## License
MIT
