# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

"Spendly": a Flask + SQLite expense tracker, built as a step-by-step scaffold. Routes marked as placeholders in `app.py` return stub strings that name the step they belong to (e.g. "coming in Step 7"); implement them in place rather than adding new routes.

## Commands

```
python -m venv venv && venv\Scripts\activate   # Windows (venv/ is gitignored)
pip install -r requirements.txt
python app.py                                  # dev server, debug on, http://localhost:5001
pytest                                         # all tests (pytest + pytest-flask are installed)
pytest path/to/test_file.py::test_name         # single test
```

No tests, linter, or formatter config exist yet. The dev server runs on port **5001**, not Flask's default 5000.

## Architecture

- `app.py`: the single Flask app and all routes. Pages render Jinja templates; unimplemented routes return plain strings.
- `database/db.py`: raw `sqlite3` data layer (no ORM). Provides `get_db()` (connection with `Row` factory and `PRAGMA foreign_keys = ON`), `init_db()` (idempotent `CREATE TABLE IF NOT EXISTS`), and `seed_db()` (demo user `demo@spendly.com` / `demo123` plus 8 sample expenses; no-op if any user exists).
- Schema: `users` and `expenses` (`expenses.user_id` cascades on delete; `amount` has `CHECK (amount > 0)`; dates are stored as `TEXT`, ISO format).
- `templates/`: all pages extend `base.html`, which defines the `title`, `head`, `content` and `scripts` blocks. Navigation currently always shows "Sign in / Get started"; it is not yet auth-aware.
- `static/css/style.css`, `static/js/main.js`: shared assets loaded from `base.html`.

## Gotchas

- `app.py` calls `init_db()` and `seed_db()` inside `app.app_context()` at import time, so the DB exists before any route runs. If you change seed data, delete `expense_tracker.db` so it re-seeds.
- The DB file is `expense_tracker.db` in the repo root (path computed in `db.py`) and is gitignored.
- Always use parameterized queries (`?` placeholders), as `db.py` does, and call `conn.close()` in a `finally` block, following the existing pattern.
