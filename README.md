# Remote Job Agent

Remote Job Agent is a local, human-in-the-loop system that discovers remote and freelance opportunities, ranks them against a configurable career profile, stores matches in SQLite, optionally sends alerts through Telegram, and provides a React dashboard for review and application tracking.

The agent does **not** submit applications, upload resumes, answer custom application questions, bypass CAPTCHA, or enter credentials. It prepares information and opens supported application pages so that every final action remains under the user's control.

## Table of Contents

- [What It Does](#what-it-does)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Repository Layout](#repository-layout)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Agent](#running-the-agent)
- [Running the Dashboard](#running-the-dashboard)
- [Job Sources](#job-sources)
- [Matching and Scoring](#matching-and-scoring)
- [Application Review Workflow](#application-review-workflow)
- [Telegram Notifications](#telegram-notifications)
- [SQLite Data](#sqlite-data)
- [HTTP API](#http-api)
- [Greenhouse Autofill](#greenhouse-autofill)
- [Logging](#logging)
- [Troubleshooting](#troubleshooting)
- [Security and Privacy](#security-and-privacy)
- [Customization](#customization)
- [Limitations](#limitations)
- [Development and Validation](#development-and-validation)
- [License](#license)

## What It Does

During each scan, the agent:

1. Fetches listings from public APIs and RSS feeds.
2. Normalizes titles, companies, locations, job types, descriptions, URLs, and sources.
3. Requires a role-specific AI relevance signal.
4. Scores remaining listings against the candidate profile.
5. Filters listings below the configured minimum score.
6. Saves new matches to SQLite to prevent repeated alerts.
7. Optionally sends individual Telegram alerts.
8. Optionally sends a Telegram scan summary.
9. Exposes saved jobs and a high-fit application queue to the React dashboard.

The dashboard provides text search, source and job-type filters, match-score sorting, application-review actions, editable cover-letter drafts, and limited Greenhouse form assistance.

## Architecture

```text
Public job APIs and RSS feeds
            |
            v
Source scraper modules
            |
            v
Job normalization
            |
            v
AI-role relevance check + profile matcher
            |
            v
SQLite database
      |             |
      |             +--> Telegram HTTP API
      |
      v
Flask API on 127.0.0.1:5050
      |
      v
React dashboard on localhost:3000
```

The Python agent and Flask API are separate processes. The dashboard is a client-side React application that reads data from the API.

## Technology Stack

**Backend and automation**

- Python 3
- HTTPX for HTTP requests
- Beautiful Soup and lxml for parsed data
- APScheduler for the daily blocking schedule
- Flask and Flask-CORS for the local dashboard API
- `python-telegram-bot` HTTP integration
- Playwright for optional visible-browser Greenhouse assistance

**Data and frontend**

- SQLite
- React 18
- Create React App

**Notifications**

- Telegram Bot API

## Repository Layout

```text
.
├── job_agent/
│   ├── agent.py                 # Scan orchestrator and command-line entry point
│   ├── api_server.py            # Flask HTTP API
│   ├── config.py                # Profile, credentials, thresholds, schedule, weights
│   ├── database.py              # SQLite schema and application queue operations
│   ├── matcher.py               # Role, skill, location, and type scoring
│   ├── telegram_bot.py          # Telegram message and connection helpers
│   ├── greenhouse_autofill.py   # Optional visible-browser Greenhouse helper
│   ├── data/
│   │   ├── jobs.db              # Generated SQLite database
│   │   └── agent.log            # Generated log file
│   └── scrapers/
│       ├── remoteok.py
│       ├── remotive.py
│       ├── himalayas.py
│       ├── weworkremotely.py
│       ├── arbeitnow.py
│       ├── freelancer_rss.py
│       └── otta.py
├── dashboard/
│   ├── public/
│   ├── src/
│   │   ├── App.js               # Dashboard UI and application workflow
│   │   └── index.js
│   ├── build/                   # Existing Create React App build
│   └── package.json
├── requirements.txt
├── .gitignore
└── README.md
```

Generated database and log files are excluded from Git.

## Requirements

- Windows PowerShell or another Python-capable terminal
- Python 3.10 or newer recommended
- Node.js and npm
- Internet access
- A Telegram bot token and chat ID for Telegram notifications
- Microsoft Edge or Google Chrome for the most convenient Greenhouse browser workflow

Python dependencies are declared in `requirements.txt`:

| Package | Purpose |
| --- | --- |
| HTTPX | Public API and RSS HTTP requests |
| Beautiful Soup 4 | HTML parsing support |
| APScheduler | Daily scheduled scans |
| Flask | Dashboard API |
| Flask-CORS | Local dashboard CORS support |
| python-telegram-bot | Telegram integration dependency |
| lxml | XML and HTML parsing |
| Playwright | Optional visible-browser autofill |

## Installation

Open PowerShell in the project root.

### 1. Create a Python environment

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If PowerShell blocks the activation script:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### 2. Install the React dependencies

```powershell
cd dashboard
npm install
cd ..
```

### 3. Optional: install Playwright Chromium

The browser helper first tries installed Microsoft Edge or Chrome channels. Playwright Chromium can be used as a fallback:

```powershell
python -m playwright install chromium
```

## Configuration

Credentials are read from process environment variables. Profile and matching settings are maintained in `job_agent/config.py`.

### Telegram credentials

1. Open Telegram and search for `@BotFather`.
2. Run `/newbot` and copy the bot token.
3. Open `@userinfobot` or a chat with the bot to obtain the chat ID.

Set credentials for the current PowerShell session:

```powershell
$env:TELEGRAM_BOT_TOKEN="123456789:replace-with-your-bot-token"
$env:TELEGRAM_CHAT_ID="987654321"
```

Set credentials for future terminals for the current Windows user:

```powershell
[Environment]::SetEnvironmentVariable(
  "TELEGRAM_BOT_TOKEN",
  "123456789:replace-with-your-bot-token",
  "User"
)
[Environment]::SetEnvironmentVariable(
  "TELEGRAM_CHAT_ID",
  "987654321",
  "User"
)
```

Open a new terminal after setting persistent variables.

### Application email

The optional email is used only when the Greenhouse browser helper fills a recognized email field:

```powershell
$env:APPLICATION_EMAIL="you@example.com"
```

The email is read from the environment and is not stored in SQLite or returned by the profile API.

### Candidate profile

Edit `job_agent/config.py` to change:

- Candidate name
- Portfolio URL
- Target roles
- Skills and portfolio projects
- Experience level hints
- Preferred locations
- Preferred job types
- Minimum match threshold
- Application-review threshold
- AI coding, business-development, and business-analysis terms
- AI-tool restriction phrases
- Daily UTC schedule time
- Role, skill, location, and type weights

The default profile is configured for Yanom David and includes Python, Django, Flask, full-stack, business development, and business analysis roles.

### Schedule

The default schedule is:

- **Hour:** 8
- **Minute:** 0
- **Timezone:** UTC

Change `SCHEDULE_HOUR` and `SCHEDULE_MINUTE` in `job_agent/config.py`.

## Running the Agent

Run all agent commands from the project root.

### Test Telegram

```powershell
python job_agent/agent.py --test-bot
```

This verifies the bot token. It does not send a test message.

### Dry run

```powershell
python job_agent/agent.py --dry-run
```

Dry-run behavior:

- Fetches and scores listings
- Saves new qualifying listings to SQLite
- Does not send Telegram alerts
- Does not mark saved listings as sent
- Prints the matching listings to the console

### Run once

```powershell
python job_agent/agent.py --once
```

This performs one live scan and exits. Telegram notifications are sent and new matches are marked as sent.

### Run on the UTC schedule

```powershell
python job_agent/agent.py --schedule
```

This performs an immediate scan, then remains running and scans at the configured UTC time. Keep the terminal open or run the process through Windows Task Scheduler or a service manager.

### Running with no mode

```powershell
python job_agent/agent.py
```

With no `--dry-run`, `--once`, `--schedule`, or `--test-bot` mode, the current implementation enters scheduled mode, performs an immediate scan, and starts the blocking scheduler.

Press `Ctrl+C` to stop a scheduled agent.

## Running the Dashboard

Start the Flask API:

```powershell
python job_agent/api_server.py
```

The API listens on:

- `http://127.0.0.1:5050`

In a second terminal, start React:

```powershell
cd dashboard
npm start
```

Open:

- `http://localhost:3000`

The dashboard can read from a custom API origin:

```powershell
$env:REACT_APP_API_URL="http://127.0.0.1:5050"
npm start
```

Restart the React process after changing `REACT_APP_API_URL`.

To build a static React bundle:

```powershell
cd dashboard
npm run build
```

Output is written to `dashboard/build/`.

## Job Sources

The agent registers seven scraper modules. The freelancer module contains two feeds; the We Work Remotely module contains four feeds.

| Source module | Feed or API | State |
| --- | --- | --- |
| RemoteOK | `https://remoteok.com/api` | Active |
| Remotive | `https://remotive.com/api/remote-jobs` | Active |
| Himalayas | `https://himalayas.app/jobs/api` | Active |
| We Work Remotely | Four programming RSS feeds | Active |
| Arbeitnow | Public job-board JSON API | Active |
| Freelancer RSS | Upwork and Freelancer RSS feeds | Active |
| Otta | Otta public search page | Intentionally skipped; JS-heavy SPA |

Scraper failures are isolated. One unavailable source does not stop the remaining scrapers. Source availability and response formats can change because the project depends on public endpoints.

## Matching and Scoring

The matcher in `job_agent/matcher.py` produces a value from `0.0` to `1.0`.

### AI relevance gate

Before weighted scoring, the listing must contain a role-specific AI term.

| Role family | Required signal examples |
| --- | --- |
| Backend / software development | AI-assisted coding, GitHub Copilot, Cursor, Claude Code, Windsurf, Codeium, Tabnine |
| Business development | AI-assisted sales, AI prospecting, AI lead generation, AI market research, partnership tools |
| Business analysis | AI business analysis, AI analytics, AI reporting, AI business intelligence, AI insights |

If no relevant role and AI signal is found, the matcher returns `0.0`.

Backend listings containing a configured AI-tool restriction can receive a 0.20-point penalty. Strong title matches can receive a 0.10-point boost, and every passing role match receives a 0.15-point base boost.

### Weighted components

| Component | Default weight |
| --- | ---: |
| Role match | 35% |
| Skill match | 35% |
| Location match | 20% |
| Job type match | 10% |

Additional behavior:

- Role score is derived mostly from title hits and partly from description hits.
- Skill score is based on a normalized count of recognized technology and business keywords.
- Remote, worldwide, global, or anywhere listings receive the full location score.
- A recognized configured location receives a lower location score.
- Unknown locations receive a neutral 0.2 location component.
- A recognized full-time, contract, or freelance type receives the full type score.
- Unknown types receive a neutral 0.5 type component.

The default score threshold is `0.60`. Jobs below this threshold are not saved or alerted.

### Dashboard labels

| Label | Score |
| --- | ---: |
| Hot | 80% or more |
| Good | 65% to below 80% |
| Fair | Below 65% |

The listing is saved and sorted by the stored 0.0–1.0 value.

Scores are ranking aids, not suitability or hiring predictions. Always inspect the original listing.

## Application Review Workflow

Jobs at or above the configured `application_fit_threshold`, defaulting to 90%, are stored with `pending_review` status and appear in the dashboard application-review queue.

Available actions:

- Open the employer listing.
- Prepare an editable cover letter for a Greenhouse listing.
- Copy the cover-letter draft.
- Open a supported Greenhouse form.
- Attempt safe, recognized field autofill.
- Mark the listing as applied.
- Dismiss the listing.

When a listing is marked applied or dismissed, the API updates its status and removes it from the pending queue.

Statuses:

- `not_queued` — below the application-fit threshold
- `pending_review` — eligible for manual review
- `applied` — reviewed and marked as submitted by the user
- `dismissed` — removed from the pending queue

## Telegram Notifications

Telegram is optional for collection and dashboard use. Each live match alert contains:

- Match percentage
- Application queue notice for 90%+ matches
- Role title
- Company
- Location
- Job type
- Source
- Apply link

A live scan also attempts to send a summary containing:

- Raw jobs scanned
- Number of new matches sent

An individual send failure does not stop the remaining scan loop. The summary is still sent as a separate Telegram request.

The Telegram API uses HTML formatting and escapes listing text before sending.

## SQLite Data

The database is created at `job_agent/data/jobs.db`.

The `jobs` table contains:

| Column | Meaning |
| --- | --- |
| `id` | SQLite primary key |
| `job_id` | Stable source-derived deduplication key |
| `title` | Job title |
| `company` | Company or source name |
| `location` | Location text |
| `job_type` | Full-time, contract, freelance, or source value |
| `url` | Original listing URL |
| `source` | Scraper/source name |
| `score` | Match score from 0.0 to 1.0 |
| `sent` | 1 after a Telegram alert succeeds, otherwise 0 |
| `application_status` | Review lifecycle status |
| `created_at` | UTC-style SQLite timestamp |

The database file is initialized automatically by the agent and API.

Inspect jobs with Python:

```powershell
python -c "import sqlite3; c=sqlite3.connect('job_agent/data/jobs.db'); print(c.execute('SELECT title, company, score, sent, application_status FROM jobs ORDER BY score DESC').fetchall())"
```

Count jobs and application statuses:

```powershell
python -c "import sqlite3; c=sqlite3.connect('job_agent/data/jobs.db'); print(c.execute('SELECT application_status, COUNT(*) FROM jobs GROUP BY application_status').fetchall())"
```

## HTTP API

The Flask API listens only on `127.0.0.1:5050` and permits React from localhost ports 3000.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/health` | API health check |
| `GET` | `/jobs.json` | Up to 500 stored jobs, score descending |
| `GET` | `/application-queue.json` | Up to 100 pending 90%+ review items |
| `GET` | `/profile.json` | Candidate name and portfolio URL |
| `PATCH` | `/application-queue/<job_id>` | Mark a pending item `applied` or `dismissed` |
| `POST` | `/greenhouse/autofill` | Open and fill a supported HTTPS Greenhouse form |

Example requests:

```powershell
Invoke-RestMethod "http://127.0.0.1:5050/health"
Invoke-RestMethod "http://127.0.0.1:5050/jobs.json"
Invoke-RestMethod "http://127.0.0.1:5050/application-queue.json"
```

Update queue status:

```powershell
$body = @{ status = "dismissed" } | ConvertTo-Json
Invoke-RestMethod `
  -Method Patch `
  -Uri "http://127.0.0.1:5050/application-queue/<job_id>" `
  -ContentType "application/json" `
  -Body $body
```

The API starts no background browser process until a valid Greenhouse autofill request is made.

## Greenhouse Autofill

The optional browser workflow is available only for HTTPS URLs whose host is `greenhouse.io` or a subdomain.

The helper attempts to fill recognized fields:

- First name
- Last name
- Email
- Portfolio URL
- Cover-letter text

Browser behavior:

1. Tries Microsoft Edge.
2. Tries Google Chrome.
3. Falls back to Playwright Chromium.
4. Opens a visible browser page.
5. Redirect verifies the application remains on Greenhouse.
6. Fills first visible, enabled, recognized fields.
7. Returns fields filled and fields missing.

The helper does not:

- Upload a resume
- Answer custom questions
- Submit the application
- Agree to terms
- Solve CAPTCHA
- Enter a password
- Store application credentials

The browser waits for the user to close the page. Custom Greenhouse field layouts may require manual completion.

## Logging

The agent writes runtime output to both the terminal and:

```text
job_agent/data/agent.log
```

Typical log entries include:

- Scan start and completion
- Raw jobs found
- Jobs passing the score threshold
- Source fetch failures
- Telegram delivery failures
- Sent listing IDs
- Greenhouse browser errors

For a live inspection:

```powershell
Get-Content job_agent/data/agent.log -Tail 100 -Wait
```

## Troubleshooting

### Telegram credentials are missing

Check the current process environment:

```powershell
echo $env:TELEGRAM_BOT_TOKEN
echo $env:TELEGRAM_CHAT_ID
```

Keep the bot token secret. If it is exposed, revoke or regenerate it with `@BotFather`.

### Telegram connection test fails

- Verify the token is complete.
- Start a conversation with the bot.
- Confirm the chat ID belongs to the intended recipient.
- Check firewall and proxy settings.
- Confirm internet access to `api.telegram.org`.

### No jobs appear in the dashboard

1. Run a dry run or live scan:

   ```powershell
   python job_agent/agent.py --dry-run
   ```

2. Confirm `job_agent/data/jobs.db` exists.
3. Start the API:

   ```powershell
   python job_agent/api_server.py
   ```

4. Check the API:

   ```powershell
   Invoke-RestMethod "http://127.0.0.1:5050/health"
   ```

5. Inspect `job_agent/data/agent.log`.

### React cannot reach the Flask API

Confirm the API is running:

```powershell
Invoke-RestMethod "http://127.0.0.1:5050/health"
```

Restart React after setting `REACT_APP_API_URL`.

The default API is not exposed outside `127.0.0.1`.

### Public sources do not return jobs

Public APIs and RSS feeds may:

- Change URLs or response formats
- Require updated anti-bot behavior
- Temporarily rate-limit requests
- Remove or relocate feeds

Inspect the source-specific log entries and update the scraper module if the response contract has changed.

### Greenhouse browser does not open

Install Chromium:

```powershell
python -m playwright install chromium
```

Set the application email:

```powershell
$env:APPLICATION_EMAIL="you@example.com"
```

Confirm that the listing URL uses HTTPS and ends at `greenhouse.io` or a Greenhouse subdomain. Also confirm that local browser or proxy policies permit automation.

### Greenhouse fields remain empty or are missing

Greenhouse pages vary by employer. The helper only recognizes known selectors and visible enabled fields. Complete custom questions and unsupported fields manually.

### Scheduler starts but does not keep running

Keep the PowerShell terminal open or configure Windows Task Scheduler or a service to launch:

```powershell
python C:\path\to\job-agent\job_agent\agent.py --schedule
```

Use the absolute path appropriate to the installation. Scheduler state depends on the process remaining alive.

## Security and Privacy

- Store credentials in environment variables, not source files.
- Do not commit `.env` files or Telegram tokens.
- Review `.gitignore` before adding generated files.
- Public listing descriptions and URLs are stored in a local SQLite database.
- The profile API exposes only the candidate name and portfolio URL.
- `APPLICATION_EMAIL` is not returned by the API or stored in SQLite.
- The agent has no application-submission capability.
- Review every listing for legitimacy and terms before applying.
- Public scraping and API use should remain within source terms and reasonable request rates.

## Customization

### Change matching behavior

Edit:

- `PROFILE["roles"]`
- `PROFILE["skills"]`
- `PROFILE["portfolio_projects"]`
- `PROFILE["locations"]`
- `PROFILE["job_types"]`
- `PROFILE["min_match_score"]`
- `PROFILE["application_fit_threshold"]`
- `WEIGHTS`
- The role and AI keyword lists in `matcher.py`

### Add or modify a scraper

Create a scraper module that returns normalized dictionaries:

```python
{
    "id": "stable-source-specific-id",
    "title": "Role title",
    "company": "Company name",
    "location": "Remote",
    "job_type": "full-time",
    "description": "Listing description",
    "url": "https://example.com/job",
    "source": "SourceName",
}
```

Then add the module to `ALL_SCRAPERS` in `job_agent/agent.py`.

Use stable IDs derived from the source and URL. Do not reuse titles or companies as deduplication keys because they are not unique.

### Change API origins

Update `CORS(app, origins=...)` in `api_server.py` for additional React origins. Update `REACT_APP_API_URL` in the React environment for a different API origin.

## Limitations

- Matching is keyword-based and can miss valid roles or rank weak matches highly.
- Public feeds can become stale or change format.
- Otta is intentionally skipped because it is a JavaScript SPA.
- Scheduling depends on the Python process remaining active.
- The dashboard does not include server-side authentication.
- SQLite is intended for one local agent process and dashboard; it is not a distributed database.
- The Greenhouse helper supports only recognized fields and selectors.
- Telegram credentials are read when each Python process starts.
- The React UI contains no demo or fallback listings.

## Development and Validation

### Validate the Python import and one scan

```powershell
python job_agent/agent.py --dry-run
```

This is the fastest way to validate scraper collection and matcher changes without Telegram delivery.

### Start the API

```powershell
python job_agent/api_server.py
```

### Run the React development server

```powershell
cd dashboard
npm start
```

### Build the React bundle

```powershell
cd dashboard
npm run build
```

### Check the database

```powershell
python -c "import sqlite3; c=sqlite3.connect('job_agent/data/jobs.db'); print(c.execute('PRAGMA table_info(jobs)').fetchall())"
```

Before a pull request or release, verify:

- `--dry-run` completes
- `--test-bot` succeeds when Telegram is configured
- Flask `/health` responds
- React can reach `/jobs.json`
- No secrets are present in tracked files
- No generated database or log files are staged
- Greenhouse status updates work through the API

## License

No license file is included in this repository. Use and distribution should be confirmed with the project owner until an explicit license is added.
