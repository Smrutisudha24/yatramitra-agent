# YatraMitra travel agent on the web

The travel agent from the AI Agents Fundamentals class, behind a small FastAPI service with one web page in front of it. Deployed on Render.

**YatraMitra is fictional. All travel data is synthetic (made by `travel_data.py`, seed 2026). Nothing is really booked.**

## Live website

**Website URL:** [PASTE YOUR .onrender.com URL HERE]

**GitHub repository:** https://github.com/Smrutisudha24/yatramitra-agent

## Which model runs the agent

**Model:** Groq `openai/gpt-oss-120b`

**Access code:** Set on Render (not shared publicly).

Environment variables configured:
- `GROQ_API_KEY`
- `ACCESS_CODE`

## Step 6 — Stand-in vs Real Model comparison

| Test | Scripted stand-in | Real Groq model |
|---|---|---|
| Number of steps | 4 | [Enter your result] |
| First tool called | get_weather | [Enter your result] |
| Total trip cost | ₹19,800 | [Enter your result] |
| Three checks | [Enter result] | [Enter result] |
| Same answer each run? | Yes | [Enter your result] |

## What surprised me

[Write two sentences about what surprised you when comparing the scripted stand-in and the real Groq model.]

## Run it on your laptop (Python 3.10+)

```bash
pip install -r requirements.txt
uvicorn app:app --reload
```

Open http://127.0.0.1:8000

## Deploy it on Render

| Setting | Value |
|---|---|
| Language | Python 3 |
| Build Command | `pip install -r requirements.txt` |
| Start Command | `uvicorn app:app --host 0.0.0.0 --port $PORT` |
| Health Check Path | `/health` |

## Files

| File | Role |
|---|---|
| `app.py` | API |
| `static/index.html` | Web page |
| `fw.py`, `tools.py`, `llm.py`, `agent.py`, `travel_data.py` | Agent and supporting files |
| `test_app.py` | Tests |

Never commit a real `.env`. Bookings are kept in memory and are lost when the app restarts.
