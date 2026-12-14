# WasteFlow

WasteFlow is a full-stack marine-waste circular-economy platform prototype built for the NIMASA-BEAP Hackathon Track 6: Blue Circular Economy.

It connects waste sellers, independent weighers, and buyers through a role-based interface. The frontend provides AI-assisted hotspot scanning, dashboards, listings, and trade tracking, while a Django REST API provides authentication and persistent marketplace data.

> **Prototype status:** WasteFlow is functional for local demonstration and development. The current payment flow is a simulated escrow event in the backend, not an integration with a real payment provider or regulated escrow service.

## Table of Contents

- [Project Summary](#project-summary)
- [How It Works](#how-it-works)
- [Implemented Features](#implemented-features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Quick Start](#quick-start)
- [Running with the Django Backend](#running-with-the-django-backend)
- [Frontend Demo Mode](#frontend-demo-mode)
- [Demo Accounts](#demo-accounts)
- [API Reference](#api-reference)
- [AI Hotspot Scanner](#ai-hotspot-scanner)
- [Data Model](#data-model)
- [Environment and Configuration](#environment-and-configuration)
- [Available Commands](#available-commands)
- [Testing and Validation](#testing-and-validation)
- [NIMASA-BEAP Alignment](#nimasa-beap-alignment)
- [Known Limitations](#known-limitations)
- [Production Checklist](#production-checklist)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

## Project Summary

WasteFlow supports the recovery and reuse of waste from Nigerian coastal and inland waterways by providing:

- A live rule-based hotspot risk interface powered by Open-Meteo weather data.
- Seller listings for waste type, estimated weight, price, location, and coordinates.
- Weigher verification of listed waste.
- Buyer reservation, meeting scheduling, inspection, payment, and completion actions.
- A trade timeline for traceability.
- Role-specific notifications and dashboards.
- Blue Credits awarded to the seller after trade completion.
- A Django admin interface for platform records.
- Light and dark themes with responsive layouts.

## How It Works

```text
AI hotspot scan
      |
      v
Seller creates listing
      |
      v
Weigher verifies weight and condition
      |
      v
Buyer reserves listing
      |
      v
Buyer and seller schedule and attend an inspection
      |
      v
Buyer confirms agreed weight
      |
      v
Buyer submits a payment action
      |
      v
Seller confirms payment received
      |
      v
Listing completes and seller receives Blue Credits
```

The main status lifecycle is:

```text
available -> verified -> reserved -> payment_pending -> completed
                                      \
                                       -> cancelled
```

Additional status values include `inspecting` and `cancelled`.

## Implemented Features

### Seller

- View AI risk alerts and coastal monitoring locations.
- Create waste listings.
- Track listing status and the trade timeline.
- Receive role-specific notifications.
- View completed-trade Blue Credit totals.
- Cancel listings owned by the seller.

### Weigher

- View listings awaiting verification.
- Record verified weight, waste condition, and verification notes.
- Trigger verified-listing notifications for buyers.

### Buyer

- Browse listings that have left `available` status.
- Express interest in verified listings.
- Schedule an inspection.
- Confirm the agreed weight.
- Submit an in-app payment action using card, transfer, USSD, or wallet selection.
- Complete the purchase flow after the seller confirms receipt.

### Platform

- JWT-based authentication.
- Registration and profile endpoints.
- Waste report submission.
- User notifications.
- Role-specific Django administration.
- Dark and light UI themes.
- Responsive desktop, tablet, and mobile layouts.
- Protected frontend dashboard routes.

## Technology Stack

| Area | Technology |
|---|---|
| Frontend | React 18 |
| Language | TypeScript 5 |
| Build tool | Vite 5 |
| Styling | Tailwind CSS 3 |
| Routing | React Router 6 |
| Icons | Lucide React |
| Map | Leaflet and React Leaflet |
| Weather data | Open-Meteo |
| Backend | Django 5.2 |
| API | Django REST Framework 3.16+ |
| Authentication | JWT through djangorestframework-simplejwt |
| CORS | django-cors-headers |
| Database | SQLite for local development |
| Admin | Django administration |

## Project Structure

```text
WasteFlow/
├── src/
│   ├── App.tsx                 # Routes and top-level providers
│   ├── components/
│   │   ├── auth/               # Authentication layout and route protection
│   │   ├── dashboard/          # Maps, listings, trade flow, and dashboard UI
│   │   ├── layout/             # Navbar and footer
│   │   ├── sections/           # Landing-page sections
│   │   └── trading/            # Trading UI components
│   ├── context/
│   │   ├── AuthContext.tsx     # Session, login, registration, demo fallback
│   │   ├── ThemeContext.tsx    # Theme persistence
│   │   └── TradingContext.tsx  # Frontend listing and trade state
│   ├── pages/
│   │   ├── admin/              # Admin dashboard
│   │   └── dashboard/          # Role dashboards and market pages
│   ├── services/
│   │   ├── api.ts              # Django REST API client
│   │   └── wasteAI.ts          # Open-Meteo hotspot scanning and scoring
│   └── data/                   # Landing-page content
├── backend/
│   ├── manage.py
│   ├── requirements.txt
│   ├── seed.py                 # Creates local demo users
│   ├── db.sqlite3              # Local development database
│   ├── accounts/               # Custom user model and authentication API
│   ├── listings/               # Listings, reports, trade events, notifications
│   └── wasteflow_api/          # Django project settings and URLs
├── docs/
│   └── SPEC_EXTENSIONS.md
├── pitch/
├── public/
├── package.json
├── vite.config.ts
└── tailwind.config.js
```

## Requirements

- Node.js 18 or newer
- npm 9 or newer
- Python 3.10 or newer
- A modern browser
- Internet access for Open-Meteo hotspot data and map tiles

## Quick Start

Run the frontend from the repository root:

```powershell
npm install
npm run dev
```

Open `http://localhost:5173`.

The frontend can be used before the Django backend is configured. When the backend is unavailable, authentication falls back to local demo mode.

## Running with the Django Backend

Open a second terminal in the repository root.

```powershell
cd backend
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python manage.py migrate
python seed.py
python manage.py runserver 8000
```

Then start the frontend in another terminal:

```powershell
npm run dev
```

The Django backend will be available at `http://127.0.0.1:8000`, with the admin at `http://127.0.0.1:8000/admin/`.

To create an additional administrator:

```powershell
python manage.py createsuperuser
```

## Frontend Demo Mode

The login form accepts a role and attempts a real Django login first. If the backend cannot be reached, it creates a demo session in browser local storage.

Demo mode is suitable for inspecting the interface and role dashboards. It does not persist marketplace data on the Django server. Use the demo accounts below when the backend is running for the full API-backed experience.

## Demo Accounts

The seed script creates these accounts:

| Role | Email | Password |
|---|---|---|
| Admin | `admin@wasteflow.com` | `admin123` |
| Seller | `seller@wasteflow.com` | `seller123` |
| Buyer | `buyer@wasteflow.com` | `buyer123` |
| Weigher | `weigher@wasteflow.com` | `weigher123` |

The seeded credentials are intended only for local development. Replace or remove them before deployment.

## API Reference

All API responses use JSON.

### Authentication

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/auth/login/` | Public | Obtain JWT access and refresh tokens |
| `POST` | `/api/auth/register/` | Public | Register a new user |
| `POST` | `/api/auth/refresh/` | Public | Refresh an access token |
| `GET` | `/api/auth/me/` | Authenticated | Get the current user |
| `PATCH` | `/api/auth/me/` | Authenticated | Update the current user |

### Listings

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/listings/` | Authenticated | List listings |
| `POST` | `/api/listings/` | Authenticated | Create a listing |
| `GET` | `/api/listings/<id>/` | Authenticated | Retrieve a listing |
| `POST` | `/api/listings/<id>/verify/` | Weigher | Verify weight and condition |
| `POST` | `/api/listings/<id>/interest/` | Buyer | Reserve a verified listing |
| `POST` | `/api/listings/<id>/schedule/` | Reserved buyer | Schedule an inspection |
| `POST` | `/api/listings/<id>/inspect/` | Reserved buyer | Confirm the agreed weight |
| `POST` | `/api/listings/<id>/pay/` | Reserved buyer | Record a payment action |
| `POST` | `/api/listings/<id>/confirm/` | Seller | Confirm receipt and complete the trade |
| `POST` | `/api/listings/<id>/cancel/` | Seller | Cancel an owned listing |

### Reports and Notifications

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/listings/reports/` | Authenticated | List waste reports |
| `POST` | `/api/listings/reports/` | Authenticated | Submit a waste report |
| `GET` | `/api/listings/notifications/` | Authenticated | List role notifications |
| `POST` | `/api/listings/notifications/read/` | Authenticated | Mark role notifications as read |

### Example Login

```powershell
curl -X POST "http://127.0.0.1:8000/api/auth/login/" `
  -H "Content-Type: application/json" `
  -d '{\"email\":\"seller@wasteflow.com\",\"password\":\"seller123\"}'
```

## AI Hotspot Scanner

The hotspot engine is implemented in `src/services/wasteAI.ts`.

It monitors 18 Nigerian coastal and waterway points and requests current weather from Open-Meteo for:

- Precipitation
- Wind speed
- Wind direction
- Relative humidity

The rule-based score starts at 20 and is adjusted using rainfall, wind, onshore wind direction, humidity, water-hyacinth conditions, and known high-risk points. The maximum score is 100.

| Score | Risk level |
|---|---|
| 75–100 | Critical |
| 55–74 | High |
| 35–54 | Medium |
| 0–34 | Low |

The service fetches points in batches of six and treats failed or unavailable API requests as baseline estimates. Its result is an accumulation-risk estimate, not confirmation that waste is physically present. All unverified AI-derived locations should be clearly distinguished from reports and weighers' verified records.

## Data Model

### User

The custom Django user model includes:

- Email and hashed password
- Full name
- Role: `seller`, `buyer`, `weigher`, or `admin`
- Region
- Approval status
- Staff and superuser flags
- Optional recycling-company fields

### WasteListing

Listings store waste type, estimated and verified weights, price, location, status, buyer, weigher, meeting details, payment method, and earned Blue Credits.

### TradeEvent

Trade events create an ordered audit trail for creation, verification, interest, meetings, inspections, payments, completion, and cancellation.

### WasteReport

Reports store coordinates, waste type, location description, reporter, resolution status, and creation time.

### Notification

Notifications are associated with a role or a specific recipient and can reference a listing.

## Environment and Configuration

The frontend currently has a hard-coded development API base:

```ts
const BASE = 'http://127.0.0.1:8000/api'
```

Open-Meteo does not require an API key.

Django currently uses:

- SQLite database: `backend/db.sqlite3`
- Development secret key
- `DEBUG = True`
- Wildcard `ALLOWED_HOSTS`
- CORS origins for `localhost:5173` and `127.0.0.1:5173`
- An access-token lifetime of one day
- A refresh-token lifetime of 30 days

These settings are intended for local development, not production.

## Available Commands

### Frontend

| Command | Purpose |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check and create a production build |
| `npm run preview` | Preview the production build locally |

### Backend

| Command | Purpose |
|---|---|
| `python manage.py migrate` | Apply database migrations |
| `python manage.py runserver 8000` | Start Django locally |
| `python manage.py check` | Run Django system checks |
| `python manage.py test` | Run Django tests |
| `python seed.py` | Create the local demo accounts |
| `python manage.py createsuperuser` | Create an admin account |

## Testing and Validation

The project currently has Django test modules and frontend TypeScript/Vite checks, but no comprehensive automated test suite has been documented.

Frontend verification:

```powershell
npm run build
```

Backend verification:

```powershell
cd backend
python manage.py check
python manage.py test
```

Recommended additional tests:

- Role authorization for every listing action.
- Listing status-transition rules.
- Buyer cannot act on another buyer's reservation.
- Seller cannot complete an unpaid listing.
- Token expiration and refresh behavior.
- Registration validation and duplicate emails.
- AI scanner behavior when the weather API fails.
- Mobile and desktop navigation and form behavior.

## NIMASA-BEAP Alignment

WasteFlow is designed around Track 6: Blue Circular Economy objectives:

- Reduces marine-waste visibility gaps through live-risk hotspot presentation.
- Connects community waste supply to recycling demand.
- Adds weight verification before buyer interest.
- Creates a traceable trade timeline.
- Rewards completed collection with Blue Credits.
- Supports informal collectors and registered recycling organizations.
- Provides admin-managed records and role dashboards.

The current implementation is a prototype and should not yet be represented as a verified environmental-impact measurement system.

## Known Limitations

- The weather-based score is rule-based; it is not a trained waste-detection or computer-vision model.
- Estimated waste quantities are not physical observations.
- Payment actions are not connected to Paystack, Flutterwave, banks, or a real escrow provider.
- Password reset is currently a UI placeholder.
- Password updates in settings are currently UI-only and are not sent to Django.
- User deletion does not currently delete the backend account.
- `TradingContext` and local storage may contain demo state that can differ from database state.
- The frontend API base URL is hard-coded for local development.
- There is no production-grade secret or environment-variable configuration.
- The backend notification queryset includes notifications for the user's role or `all`, but specific-recipient notifications are not included.
- Django admin and public API permissions should be reviewed before a production deployment.
- The project has no automated end-to-end test suite.
- The production build emits a bundle-size warning and would benefit from route-level code splitting.

## Production Checklist

Before deployment:

1. Replace the Django secret key and load secrets through environment variables.
2. Set `DEBUG=False`.
3. Restrict `ALLOWED_HOSTS` and CORS origins.
4. Use PostgreSQL or another managed database.
5. Move static and media files to persistent, production storage.
6. Configure HTTPS and secure cookies.
7. Implement real, idempotent payment and escrow integration.
8. Add password reset and authenticated password-change endpoints.
9. Remove seeded accounts or replace them with strong credentials.
10. Add server-side authorization tests and end-to-end browser tests.
11. Add rate limiting, logging, backups, monitoring, and API pagination.
12. Configure environment variables for frontend and backend URLs.
13. Introduce ground-truth waste reporting to validate hotspot predictions.
14. Review Nigerian privacy and financial-compliance requirements.

## Troubleshooting

### Frontend will not start

```powershell
node --version
npm install
npm run dev
```

Delete `node_modules` and reinstall if dependencies are inconsistent.

### Backend will not start

```powershell
cd backend
python manage.py check
python manage.py migrate
python manage.py runserver 8000
```

Activate the virtual environment before installing or running dependencies.

### Login works only with demo mode

Confirm that Django is running at `http://127.0.0.1:8000` and that the frontend is able to reach it. Check browser developer tools for CORS or network errors.

### CORS errors

For the standard Vite setup, the frontend URL must remain `http://localhost:5173` or `http://127.0.0.1:5173`. Both are allowed in the current Django settings.

### Database migration changes

Run:

```powershell
python manage.py makemigrations
python manage.py migrate
```

Do not manually edit migration files unless a migration change is intentional.

## Contributing

1. Create a feature branch.
2. Keep frontend and backend types aligned.
3. Add focused tests for behavior changes.
4. Run `npm run build` and `python manage.py check`.
5. Do not commit production secrets or real credentials.

## License

No open-source license is currently specified for this repository. All usage and redistribution should be agreed with the WasteFlow project team until a license is added.
