# NFL Sim

Interactive NFL-style season simulator built with Flask, HTML, CSS, and plain JavaScript.

## Backend

```powershell
pip install -r requirements.txt
python main.py
```

The app and API run at `http://localhost:5000`. Open that address in your browser after starting the backend.

On Windows you can also double-click `start_backend.bat`.

Useful endpoints:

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

The interactive interface lives in `static/` and is served by Flask. There is no React, Node, npm, or separate frontend server to run.

Open `http://localhost:5000` after running the backend.

See `ABOUT.md` to personalize the creator information shown in the interface.


<img width="1469" height="868" alt="Screenshot 2026-11-27 at 1 42 05 PM" src="https://github.com/user-attachments/assets/14a34f81-4363-40e4-93ae-d8339e222e94" />



<img width="1453" height="551" alt="Screenshot 2026-11-27 at 1 39 05 PM" src="https://github.com/user-attachments/assets/2262d0fd-f381-4e55-804b-ab4252e8a2b7" />


<img width="1469" height="864" alt="Screenshot 2026-11-27 at 1 38 36 PM" src="https://github.com/user-attachments/assets/88faf2a3-0d25-4725-8faa-954b3b4da045" />


