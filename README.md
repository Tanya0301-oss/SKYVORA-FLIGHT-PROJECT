# SKYVORA Flight Runway Management System

A runway and flight management system developed using C++, Python, HTML, CSS, and JavaScript.

## Features
- Flight scheduling
- Runway allocation
- Emergency flight handling
- Conflict resolution
- Queue and priority management

## Technologies Used
- C++
- Python (Flask)
- HTML
- CSS
- JavaScript

## How It Works
The C++ engine (`backend/`) holds all scheduling logic. The Flask server (`frontend/api.py`) starts the engine once as a subprocess and talks to it over stdin/stdout: it sends plain-text commands (for example `ALLOCATE`, `MAINTENANCE`) and turns the engine's replies into JSON for the web dashboard (`index.html`, `app.js`).

```
Browser (HTML/CSS/JS)  <-- HTTP/JSON -->  Flask (api.py)  <-- stdin/stdout pipe -->  C++ engine (flight_engine)
```

The scheduling algorithms live in `backend/algo1_queue.h` … `backend/algo10_history_sort.h` (queue, priority queue, EDF ordering, activity selection, runway exclusion, time-conflict checks, emergency preemption, conflict resolution, runway picking and history sorting).

## Running Locally
Requirements: `g++` with C++17 support, Python 3, and Flask (`pip install flask`).

```bash
cd skyvora-flight-project
bash compile.sh            # builds backend/flight_engine
cd frontend
python api.py              # serves the dashboard at http://localhost:5000
```

The committed `backend/flight_engine` binary was built on macOS (Apple Silicon); rebuild it with `compile.sh` on other systems.

## Team
DAA course project, Graphic Era University. Mentor: Mr. Akshay Rajput.

Roles as recorded in the team's Phase 3 report:

| Member | Contribution |
|---|---|
| Anya Kanyal (Team Lead) | Manager logic for adding, deleting and allocating runways and flights; emergency flight priority in allocation (with Aditya) |
| Aditya Tanwar | Runway and Flight classes in C++; emergency flight priority in allocation (with Anya) |
| Tanya Maheshwari | Python Flask frontend with forms and buttons; testing and fixing runway allocation and deletion logic (with Shefali) |
| Shefali Yadav | Integration of the Flask frontend with the C++ backend for command execution; testing and fixing runway allocation and deletion logic (with Tanya) |
