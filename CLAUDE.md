# AlgoReady: notes for Claude

A competitive programming platform: browse and solve problems, editor in the browser, AI hints, difficulty predictions. FastAPI. Live: https://algoready-yqza.onrender.com/

## Commands
| Do | Command |
|---|---|
| install | `pip install -r requirements.txt` |
| run it locally | `uvicorn main:app --reload` |

## Where to start reading
- `README.md`: features, architecture, setup.
- `main.py`: the server. `scraper.py`: gets the problems. `templates/`, `static/`: the pages.

## Going live
Render deploys it. Check there which branch it follows before you rely on that.

## Watch out
- SQLAlchemy stays below 2.1 (`requirements.txt`): 2.1 looks for the driver `psycopg` by default, and we install `psycopg2`.
- Needs a `.env` (database, Gemini key) that is not in the repository. Ask the owner, never print it.
- Predictions for unrated problems come from the CFSeer service.
- Keep the numbers in `README.md` true: measure again when you change what they describe.
- Never commit keys, passwords or `.env` files.
