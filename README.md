# Mental Health Check-In System

A 2026 Computer Networks team project using Python and HTTP to demonstrate communication between a client and a server. It accepts questionnaire responses, calculates a weighted score and returns feedback through a web interface or command-line client.

This is an educational software prototype, not a validated clinical assessment, and must not be used to diagnose or guide treatment. Use synthetic responses for demonstrations.

## Technical design

- **Server:** Flask routes for questionnaire pages and a `POST /checkin` endpoint, supporting form and JSON submissions.
- **Client:** Python `requests` sends structured data to the local server.
- **Algorithm:** a weighted sum of categorized questionnaire responses.
- **Interface:** HTML/Jinja web templates and a Python command-line menu.

## Repository structure

All application files are in [`mental-health-system/`](mental-health-system/).

| File | Purpose |
| --- | --- |
| `server.py` | Flask server and request handling |
| `client.py` | HTTP client |
| `main.py` | Command-line questionnaire menu |
| `algorithm.py` | Weighted scoring logic |
| `questionnaires/` | Questionnaire definitions |
| `templates/`, `static/` | Web interface assets |

## Run locally

```bash
cd mental-health-system
python -m venv .venv
# Activate the virtual environment for your platform.
python -m pip install -r requirements.txt
python server.py
```

Open http://127.0.0.1:5000 in a browser, or start the console client in a second terminal with `python main.py`.

## Learning goals

The project demonstrates HTTP request/response handling, JSON and form inputs, validation, client-server architecture, and separating presentation from scoring logic.
