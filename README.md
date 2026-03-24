# 🩸 Blood Donation System

A full-stack web application that connects **blood donors**, **receivers**, and **hospitals** through location-based matching, request management, and automated email notifications.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [Prerequisites](#prerequisites)
- [Environment Variables](#environment-variables)
- [Setup & Installation](#setup--installation)
- [Running the App](#running-the-app)
- [Docker Deployment](#docker-deployment)
- [How It Works](#how-it-works)
- [Deployment Notes](#deployment-notes)
- [License](#license)

---

## Overview

The Blood Donation System simplifies the process of finding blood donors by allowing receivers and hospitals to locate nearby donors based on blood group and geographic proximity. The platform handles the full request lifecycle — from sending a donation request to acceptance/rejection — and sends automated email notifications to keep all parties informed.

---

## ✨ Features

- **Multi-role registration & login** — Separate portals for Donors, Receivers, and Hospitals
- **Google Maps integration** — Interactive map for location selection during signup
- **Location-based donor search** — Uses the Haversine formula to calculate distances and display nearby donors
- **Blood group filtering** — Search and filter donors by compatible blood group
- **Request workflow** — Receivers can send donation requests; donors can accept or reject them
- **Email notifications** — Automated emails sent to donors and receivers upon request acceptance (via Flask-Mail / SMTP)
- **Role-specific dashboards** — Tailored views and actions for each user type
- **Secure authentication** — Passwords stored as SHA-256 hashes; session-based login
- **SQLite database** — Lightweight, file-based storage with indexed queries for performance
- **Docker support** — Ready-to-deploy container via the included Dockerfile

---

## 🛠 Tech Stack

| Layer     | Technology                        |
|-----------|-----------------------------------|
| Backend   | Python 3.10, Flask 3, Gunicorn    |
| Database  | SQLite (via Python `sqlite3`)     |
| Email     | Flask-Mail, SMTP (Gmail)          |
| Frontend  | HTML5, CSS3, JavaScript           |
| Maps      | Google Maps JavaScript API        |
| Config    | python-dotenv (`.env` file)       |
| Container | Docker                            |

---

## 📁 Project Structure

```
blooddonation/
├── backend/
│   ├── app.py              # Flask application — routes, logic, DB interactions
│   ├── requirements.txt    # Python dependencies
│   ├── schema.sql          # Database schema (DDL)
│   └── Dockerfile          # Docker image definition
├── frontend/
│   ├── index.html              # Landing page
│   ├── login.html              # Unified login page
│   ├── signup_donor.html       # Donor registration
│   ├── signup_receiver.html    # Receiver registration
│   ├── signup_hospital.html    # Hospital registration
│   ├── dashboard_donor.html    # Donor dashboard
│   ├── dashboard_receiver.html # Receiver dashboard
│   └── dashboard_hospital.html # Hospital dashboard
├── blood_donation.db       # SQLite database file (auto-created on first run)
├── .env.example            # Example environment variables
├── .gitignore
└── README.md
```

---

## 🗄 Database Schema

The database is automatically initialised on first run using the embedded schema (or `backend/schema.sql`).

| Table       | Key Columns                                                                                     |
|-------------|-------------------------------------------------------------------------------------------------|
| `donors`    | `id`, `name`, `email`, `password`, `contact`, `blood_group`, `age`, `latitude`, `longitude`, `last_donation_month` |
| `receivers` | `id`, `name`, `email`, `password`, `contact`, `hospital_name`, `latitude`, `longitude`         |
| `hospitals` | `id`, `hospital_id`, `name`, `email`, `password`, `contact`, `latitude`, `longitude`           |
| `requests`  | `id`, `donor_id`, `receiver_id`, `status` (`pending` / `accepted` / `rejected`)                |

Indexes are created on email columns and request foreign keys for query performance.

---

## ✅ Prerequisites

- **Python 3.10+**
- **Google Maps API key** — required for the location picker on signup pages
- **SMTP credentials** — required for email notifications (Gmail recommended)

---

## 🔐 Environment Variables

Create a `.env` file at the **project root** (next to `backend/`). Use `.env.example` as a template:

```env
# Flask
FLASK_SECRET_KEY=change_this_in_production

# Mail settings
MAIL_SERVER=smtp.gmail.com
MAIL_PORT=587
MAIL_USE_TLS=true
MAIL_USERNAME=your_email@gmail.com
MAIL_PASSWORD=your_app_password

# Google Maps
GOOGLE_MAPS_API_KEY=your_google_maps_api_key

# App
PORT=8081
```

> ⚠️ `.env` is listed in `.gitignore` — never commit real secrets to version control.

**Gmail tip:** First enable 2-Step Verification on your Google account, then create an [App Password](https://support.google.com/accounts/answer/185833) (use the App Password, not your regular Gmail password).

---

## ⚙️ Setup & Installation

```bash
# 1. Clone the repository
git clone https://github.com/Godesivaramakrishna/blooddonation.git
cd blooddonation

# 2. Create and activate a virtual environment
python -m venv .venv

# Windows
.\.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

# 3. Install dependencies
pip install -r backend/requirements.txt

# 4. Copy and fill in environment variables
cp .env.example .env
# Edit .env with your actual values
```

---

## ▶️ Running the App

```bash
python backend/app.py
```

Open your browser at: **http://localhost:8081**

---

## 🐳 Docker Deployment

A `Dockerfile` is provided inside `backend/`. It uses **Gunicorn** as the production WSGI server and exposes port **8080** (standard for platforms like Google Cloud Run).

```bash
# Build the image (run from the backend/ directory)
cd backend
docker build -t blood-donation-app .

# Run the container (pass env vars via --env-file or -e flags)
docker run -p 8080:8080 --env-file ../.env blood-donation-app
```

Open your browser at: **http://localhost:8080**

---

## 🔄 How It Works

1. **Registration** — Users sign up as a Donor, Receiver, or Hospital. Location is captured via the Google Maps picker and stored as latitude/longitude.
2. **Login** — Role-based login redirects each user type to their dedicated dashboard.
3. **Donor Search** — Receivers/Hospitals search for donors filtered by blood group. The Haversine formula calculates straight-line distances to rank results by proximity.
4. **Request Workflow**
   - Receiver sends a blood donation request to a donor.
   - Donor sees pending requests on their dashboard and can **accept** or **reject**.
   - On acceptance, both parties receive an automated **email notification** with contact details.
5. **Hospital View** — Hospitals can view registered donors and manage their own requests.

---

## 🚀 Deployment Notes

- Set all `.env` variables in your hosting platform's environment configuration (e.g., Google Cloud Run, Heroku, Railway, Render).
- Never commit real API keys, passwords, or secrets.
- For production, replace the default `FLASK_SECRET_KEY` with a long, random string.
- The SQLite database file (`blood_donation.db`) is created automatically — for persistent cloud deployments consider attaching a volume or migrating to PostgreSQL.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
