# Recco — Movie Recommendation System

NYU CS-GY 6083 (Fall 2026) course project · Jonghyun Jeong

A movie recommendation web application built with Flask (Python 3.12) and MySQL 8.0.

> 🤖 **If you use an AI agent (Claude Code, Codex, Cursor, etc.)**
> The project setup, schema, rules, and run/verify steps are documented in [`AGENTS.md`](AGENTS.md).
> Agents are set up to read this file before they start working (Claude Code loads `AGENTS.md` through [`CLAUDE.md`](CLAUDE.md)).
> When a setting or rule changes, **update `AGENTS.md` in the same commit**. Personal notes go in `CLAUDE.local.md` (git-ignored).

---

## Development environment

Every team member uses the same environment through Docker (MySQL 8.0, Python 3.12, same library versions).

### 1. Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running (Windows / macOS / Linux)
- Git

### 2. Configuration before the first run (env)

```bash
git clone https://github.com/jjeong4335/recco.git
cd recco
cp env/.env.example env/.env        # Windows: copy env\.env.example env\.env
```

Open `env/.env` and **put your TMDB API key after `TMDB_API_KEY=`** (used for movie posters).

1. Sign up at https://www.themoviedb.org → get an API key under [Settings → API](https://www.themoviedb.org/settings/api) (free, non-commercial)
2. Copy the **API Key** (32 characters, v3) and paste it after `TMDB_API_KEY=`

- The app runs without a key, just without posters. You can add the key later and fill them in with `docker compose -f env/docker-compose.yml run --rm posters`.
- `env/.env` is not committed to git (.gitignore). **Never commit the key or paste it into a chat or PR.**
- Leave the other values (ports, passwords, etc.) at their defaults.

### 3. Run

```bash
docker compose -f env/docker-compose.yml up -d --build
```

> The Docker configuration lives in `env/`, so run commands **from the repo root** with `-f env/docker-compose.yml`.
> To avoid typing it every time, run `export COMPOSE_FILE=env/docker-compose.yml` (Windows PowerShell: `$env:COMPOSE_FILE="env/docker-compose.yml"`) and then just use `docker compose ...`.

This single command takes care of everything below:

- Creates the MySQL 8.0 container and applies the `db/init/` schema (10 tables) and sample data
- **Downloads and imports MovieLens `ml-latest-small` automatically** (`loader` container, first run only, about 10 seconds)
- Builds and starts the Flask app image (starts after the import finishes)
- **Fills in TMDB poster URLs** (`posters` container, in the background, about 4–5 minutes the first time). The app does not wait for it; posters appear as they are filled in. Progress: `docker compose -f env/docker-compose.yml logs -f posters`
- Creates demo accounts (password = username): `admin` (administrator), `alice`, `bob`, `carol`, `david`, `eve`, `frank`
  - Without sample data (if `02_sample_data.sql` was removed), the app creates an admin from the `ADMIN_*` values in `env/.env` (default `admin` / `admin1234`).

The first run takes 1–2 minutes for image downloads and DB initialization. Without internet access the app starts with sample data only, and you can import MovieLens later with `docker compose -f env/docker-compose.yml run --rm loader`. It is ready when `recco-db` shows `healthy` in `docker compose -f env/docker-compose.yml ps`.

### 4. Access

| Service | Address | Notes |
|---|---|---|
| Flask app | http://localhost:5001 | `/health` shows the DB connection and table list |
| Adminer (DB GUI) | http://localhost:8081 | server `db`, user `recco`, password `reccopass`, DB `recco` |
| MySQL direct connection | `localhost:3307` | DBeaver, MySQL Workbench, etc. |

### 5. Data that gets loaded

| | Sample data (`db/init/02_sample_data.sql`) | MovieLens (`db/import/movielens.sql`) |
|---|---|---|
| Movies | 20 (`movie_id` 1–20) | about 9,700 (`movie_id` = MovieLens movieId + 1000) |
| Users | 7 demo accounts (`user_id` 1–7) | 610 users who left ratings (`ml_user_N`, `user_id` = userId + 1000, **cannot log in**) |
| Ratings | 56 | about 100,000 (1996–2018) |

- 19 of the 20 sample movies also exist in MovieLens and are merged into the same movie (matched by `tmdb_id`; MovieLens genres are added).
- Titles are split: `Matrix, The (1999)` → title `The Matrix` + year `1999`. The 5 pairs of duplicate movies with the same title and year are merged into one.
- `poster_url` and empty `runtime` values are filled from TMDB (only the `https://image.tmdb.org/...` URL is stored, not the image file). Movies not on TMDB stay empty.
- When posters are shown, the TMDB terms require the site to display: "This product uses the TMDB API but is not endorsed or certified by TMDB."
- **To use sample data only** (e.g. to compare `sql/04_test_queries.sql` results with Part 2): add `LOAD_MOVIELENS=false` to `env/.env` and run `docker compose -f env/docker-compose.yml down -v && docker compose -f env/docker-compose.yml up -d`.

### 6. Changing settings (optional)

After changing values in `env/.env`, recreate the containers to apply them:

```bash
docker compose -f env/docker-compose.yml up -d
```

---

## Common commands

```bash
docker compose -f env/docker-compose.yml ps                 # check status
docker compose -f env/docker-compose.yml logs -f app        # follow app logs
docker compose -f env/docker-compose.yml exec db mysql -urecco -preccopass recco   # MySQL console
docker compose -f env/docker-compose.yml down               # stop (keeps data)
docker compose -f env/docker-compose.yml down -v            # stop + fully reset the DB
docker compose -f env/docker-compose.yml up -d --build      # rebuild after changing requirements.txt

# Re-run the MovieLens import (skipped if already imported)
docker compose -f env/docker-compose.yml run --rm loader

# Re-run poster URL filling (only looks up movies without one)
docker compose -f env/docker-compose.yml run --rm posters

# Run the Part 2 test queries (on a fresh DB started with LOAD_MOVIELENS=false; the 3 EXPECTED ERRORs are intentional)
docker compose -f env/docker-compose.yml exec -T db mysql -urecco -preccopass --force -t recco < sql/04_test_queries.sql
```

## Team rules

- **Schema changes** are made only through SQL files in `db/init/` and committed. Init scripts run only when the DB is empty, so after pulling a commit that changes the schema, re-apply it with `docker compose -f env/docker-compose.yml down -v && docker compose -f env/docker-compose.yml up -d`.
- Files run in name order, so add new ones with a number prefix, e.g. `03_views.sql`.
- The schema and sample data in `db/init/` and the queries in `sql/` were copied from `part2/sql/`. From now on, edit the root copies and leave `part2/` as the record of what was submitted.
- The `app/` code is mounted into the container, so saving a file reloads the app automatically.
- MovieLens is downloaded automatically (kept in a Docker volume, not committed to git). To use CSVs you downloaded yourself, put them in `data/ml-latest-small/` (see `data/README.md`).
- To change the import rules (title clean-up, duplicate merging, ID mapping), edit `db/import/movielens.sql` and restart with `down -v`.
- All times are stored in UTC.

## Project structure

```
.
├── AGENTS.md              # project context for AI agents (loaded by CLAUDE.md)
├── CLAUDE.md
├── env/                   # Docker environment configuration
│   ├── docker-compose.yml # db / loader / posters / app / adminer services
│   └── .env.example       # example overrides (copy to env/.env, optional)
├── app/                   # Flask application
│   ├── Dockerfile
│   ├── requirements.txt
│   └── recco/
│       ├── __init__.py    # app factory, routes, CLI commands
│       ├── db.py          # PyMySQL connection
│       ├── movielens.py   # MovieLens download + import (`flask import-movielens`)
│       ├── tmdb.py        # TMDB poster URL filling (`flask fetch-posters`)
│       └── templates/
├── db/init/               # SQL applied automatically on the container's first run
│   ├── 01_schema.sql      # 10 tables, keys, constraints, indexes
│   └── 02_sample_data.sql # sample data (incl. demo accounts)
├── sql/                   # SQL you run directly
│   ├── 03_queries.sql     # the 11 queries the app sends (%(name)s placeholders, reference)
│   └── 04_test_queries.sql# the same queries with concrete values (for testing)
├── db/import/
│   └── movielens.sql      # MovieLens CSV → tables (run by the loader container)
├── data/                  # place for MovieLens CSVs you downloaded yourself (optional, git-ignored)
└── part2/                 # Part 2 relational design materials (diagrams, report, submission)
```

## Troubleshooting

- **`port is already allocated`**: another program is using that port. Change `DB_HOST_PORT`, `APP_HOST_PORT`, or `ADMINER_HOST_PORT` in `env/.env`.
- **Why 5001 instead of 5000?**: on macOS, AirPlay Receiver (ControlCenter) uses port 5000. The container still listens on 5000; only the host side is mapped to 5001.
- **Schema edits are not applied**: run `docker compose -f env/docker-compose.yml down -v` and start again.
- **`no configuration file provided`**: make sure you are in the repo root and added `-f env/docker-compose.yml`.
- **The app keeps restarting**: check the error with `docker compose -f env/docker-compose.yml logs app`.
