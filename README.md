# Endgame Challenge
## Local
1. Create a PostgreSQL database `chess`; install Stockfish.
2. `cd backend && pip install -r requirements.txt`, export the variables in `.env.example`, then `uvicorn app:app --reload`
3. `cd frontend && python -m http.server 5500`, open http://localhost:5500
4. Check positions: `python backend/validate.py`
## Render
1. Push to GitHub. Create a PostgreSQL database.
2. Web Service: root `backend`, runtime Docker. Set DATABASE_URL (internal URL) and FRONTEND_ORIGIN (static site URL).
3. Static Site: root `frontend`, publish directory `.`. Put the backend URL in `config.js`.
## Rules
Checkmate Stockfish to unlock the next level. Draws and losses mean retry.

Piece images are the Cburnett set (from python-chess, CC BY-SA 3.0).
