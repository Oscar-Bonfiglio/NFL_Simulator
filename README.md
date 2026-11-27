# NFL Sim

Interactive NFL-style season simulator built with Flask, HTML, CSS, and plain JavaScript.
Simulate a full 18-week season, build the playoff bracket, and crown a Super Bowl champion.

## Quick Start

You need Python 3.10+ (check with `python3 --version`).

> **Important:** the project folder must be named `NFL_Simulator` (not `NFL_Simulator-main`).
> If you downloaded a zip from GitHub, rename the folder first.

### macOS / Linux

```bash
cd NFL_Simulator
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python main.py
```

### Windows (PowerShell)

```powershell
cd NFL_Simulator
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

Windows users can also double-click `start_backend.bat`.

Then open **http://localhost:5001** in your browser.

Next time, just activate the venv and run `python main.py` again.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `No module named 'NFL_Simulator'` | Rename the folder to `NFL_Simulator` (drop `-main`) |
| `No module named 'flask'` | Activate the venv, then run `pip install -r requirements.txt` |
| `python: command not found` (macOS) | Use `python3`, or activate the venv first |
| Port already in use | Run with another port: `PORT=5002 python main.py` |

## API

The app and API run on the same server.

- `GET /api/health`
- `GET /api/meta`
- `POST /api/season/new`
- `POST /api/season/week/next`
- `POST /api/season/simulate_all`
- `POST /api/season/simulate_everything`
- `GET /api/season/schedule`
- `GET /api/season/standings`
- `POST /api/playoffs/build`
- `POST /api/playoffs/round/<round_name>`
- `GET /api/playoffs/champion`

## Interface

The interface lives in `static/` and is served by Flask. There is no React, Node, or npm.

See `ABOUT.md` to personalize the creator information shown in the interface.


<img width="1469" height="868" alt="Screenshot 2026-11-27 at 1 42 05 PM" src="https://github.com/user-attachments/assets/14a34f81-4363-40e4-93ae-d8339e222e94" />



<img width="1453" height="551" alt="Screenshot 2026-11-27 at 1 39 05 PM" src="https://github.com/user-attachments/assets/2262d0fd-f381-4e55-804b-ab4252e8a2b7" />


<img width="1469" height="864" alt="Screenshot 2026-11-27 at 1 38 36 PM" src="https://github.com/user-attachments/assets/88faf2a3-0d25-4725-8faa-954b3b4da045" />


