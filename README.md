# Recco — Movie Recommendation System

A movie recommendation web application built with **Flask (Python 3.12)** and **MySQL 8.0**, using raw SQL (no ORM).
NYU CS-GY 6083 Principles of Database Systems, Fall 2026 · Jonghyun Jeong

Users sign up with three favourite genres, rate and review movies, keep a watchlist, hide titles, pick up where they left
off, and get personal recommendation lists that are generated and ranked in SQL. Administrators manage the catalogue,
load data, regenerate recommendations and view statistics. The data comes from MovieLens `ml-latest-small`
(about 9,700 movies and 100,000 ratings), with posters from the TMDB API.

## Features

| | Feature | Where |
|---|---|---|
| Visitors | Netflix-style landing page with poster carousels, "Trending This Week" and top-rated rows | `/` |
| | Live title search with genre, minimum-rating and release-year filters | `/search` |
| | Top-rated movies per genre | `/top-rated` |
| | Sign up (username, e-mail, password, three favourite genres) and log in | `/register`, `/login` |
| Users | Movie page with a simulated player that records viewing progress; ratings (0.5–5.0) and reviews | `/movies/<id>` |
| | Continue Watching, watchlist and hidden movies | `/home` |
| | Personal recommendations: "Recommended for You", "Because You Liked X", "Because You Watched X", trending titles not seen yet | `/`, `/home` |
| Admins | Catalogue: add, edit and delete movies and genre tags | `/admin/catalog` |
| | Data loading: MovieLens CSV import and TMDB poster fill | `/admin/data` |
| | Recommendations: status per strategy, per-user preview, regenerate one user or everyone | `/admin/recommendations` |
| | Statistics with charts (most-rated movies, genre averages, active users, plays, completion) | `/admin/stats` |

### How recommendations work

Every list is stored in the `recommendations` table as a ranked list, written by a single `INSERT ... SELECT`:

- **Genre** — unseen movies in the user's favourite genres and the genres they rate highly, best average first
  (at least 30 ratings, so a movie with three 5-star ratings cannot top the list).
- **Item-to-item** — "Because you liked / watched X": movies that the same people also liked or watched, ranked by
  cosine similarity so that blockbusters do not win every list.
- **Popular** — this week's most-watched movies, minus what the user has already seen.

Rated, finished and hidden movies are never recommended, and a movie shown in one personal list stays out of the others
for 24 hours. Lists regenerate automatically once they are older than 24 hours. Generation and serving lock the user's
row (`SELECT ... FOR UPDATE`), so parallel requests cannot create duplicate lists or break the 24-hour rule.
Details: [`docs/recommendations.md`](docs/recommendations.md) and [`docs/item-to-item.md`](docs/item-to-item.md).

### Database design

Ten tables in third normal form: `users`, `genres`, `movies`, `movie_genres`, `user_genres`, `ratings`,
`view_events`, `watchlist`, `hidden_movies` and `recommendations` ([`db/init/01_schema.sql`](db/init/01_schema.sql)).
Business rules are enforced by the database where possible: UNIQUE keys, CHECK constraints (half-star scores,
progress 0–100, valid recommendation rows), and foreign keys with deliberate delete rules (a genre still in use cannot be
deleted; deleting a movie cascades to its ratings, views and lists). The design, diagrams and the original queries
with their results are in [`part2/`](part2/).

---

## Getting started

### 1. Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/), installed and running (Windows, macOS or Linux)
- Git

### 2. Configure

```bash
git clone https://github.com/jjeong4335/recco.git
cd recco
cp env/.env.example env/.env        # Windows: copy env\.env.example env\.env
```

Open `env/.env` and put a TMDB API key after `TMDB_API_KEY=` (used for movie posters):

1. Sign up at https://www.themoviedb.org and create an API key under [Settings → API](https://www.themoviedb.org/settings/api) (free for non-commercial use).
2. Paste the **API Key** (v3, 32 characters) after `TMDB_API_KEY=`.

The app also runs without a key, just without posters. You can add the key later and run
`docker compose -f env/docker-compose.yml run --rm posters`. `env/.env` is git-ignored; never commit the key.

### 3. Run

```bash
docker compose -f env/docker-compose.yml up -d --build
```

Run Docker commands from the repository root. To skip `-f` every time, run
`export COMPOSE_FILE=env/docker-compose.yml` once (PowerShell: `$env:COMPOSE_FILE="env/docker-compose.yml"`).

This one command:

- starts MySQL 8.0 and creates the schema and sample data from `db/init/`;
- downloads and imports MovieLens `ml-latest-small` (`loader` service, first run only, about 10 seconds);
- starts the Flask app once the import has finished;
- fills in TMDB poster URLs in the background (`posters` service, 4–5 minutes the first time);
- creates demo accounts whose password is the username: `admin` (administrator), `alice`, `bob`, `carol`, `david`, `eve`, `frank`.

The first run takes 1–2 minutes. It is ready when `recco-db` shows `healthy` in `docker compose -f env/docker-compose.yml ps`.
Without internet access the app starts with the sample data only; import MovieLens later with
`docker compose -f env/docker-compose.yml run --rm loader`.

### 4. Open

| Service | Address | Notes |
|---|---|---|
| Web app | http://localhost:5001 | `/health` shows the DB connection and table list |
| Adminer (DB GUI) | http://localhost:8081 | server `db`, user `recco`, password `reccopass`, database `recco` |
| MySQL | `localhost:3307` | for DBeaver, MySQL Workbench, etc. |

Port 5001 is used because macOS AirPlay Receiver occupies 5000. All ports can be changed in `env/.env`.

### 5. Data

| | Sample data (`db/init/02_sample_data.sql`) | MovieLens (`db/import/movielens.sql`) |
|---|---|---|
| Movies | 20 (`movie_id` 1–20) | about 9,700 (`movie_id` = MovieLens movieId + 1000) |
| Users | 7 demo accounts | 610 raters (`ml_user_N`, `user_id` = userId + 1000, cannot log in) |
| Ratings | 56 | about 100,000 (1996–2018), original half-star scale |

- 19 of the 20 sample movies are also in MovieLens and are merged with them (matched by `tmdb_id`).
- Titles are cleaned up (`Matrix, The (1999)` → `The Matrix`, 1999), and the five duplicate title/year pairs are merged.
- The whole import runs in one transaction: any error rolls everything back.
- Only poster URLs are stored, never images. This product uses the TMDB API but is not endorsed or certified by TMDB.
- Sample data only (e.g. to reproduce the Part 2 query results): set `LOAD_MOVIELENS=false` in `env/.env`, then
  `docker compose -f env/docker-compose.yml down -v && docker compose -f env/docker-compose.yml up -d`.

---

## Common commands

```bash
docker compose -f env/docker-compose.yml ps                 # status
docker compose -f env/docker-compose.yml logs -f app        # app log
docker compose -f env/docker-compose.yml exec db mysql -urecco -preccopass recco   # MySQL console
docker compose -f env/docker-compose.yml down               # stop (keeps the data)
docker compose -f env/docker-compose.yml down -v            # stop and reset the database
docker compose -f env/docker-compose.yml up -d --build      # rebuild after changing requirements.txt
docker compose -f env/docker-compose.yml run --rm loader    # re-run the MovieLens import (skipped if already imported)
docker compose -f env/docker-compose.yml run --rm posters   # fill posters that are still missing
```

## Tests

```bash
# once: create the separate test database (tests that write data never touch `recco`)
docker compose -f env/docker-compose.yml exec -T db sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -uroot -e "CREATE DATABASE IF NOT EXISTS recco_test CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci; GRANT ALL ON recco_test.* TO \"$MYSQL_USER\"@\"%\";"'

# run the unittest suite
docker compose -f env/docker-compose.yml exec app python -m unittest discover -s tests -t .
```

The suite covers every use case, including the 24-hour rule, concurrent recommendation requests, the
admin role checks inside the SQL and the one-transaction MovieLens import. The schema and the original queries can also
be checked with `sql/04_test_queries.sql` on a sample-only database (three errors are expected on purpose).

## Project structure

```
.
├── app/                     Flask application
│   ├── Dockerfile, requirements.txt
│   ├── recco/
│   │   ├── __init__.py      app factory, landing page, /top-rated, CLI commands
│   │   ├── auth.py          sign-up, log-in, sessions, login_required / admin_required
│   │   ├── search.py        live title search and filters
│   │   ├── watch.py         movie page, ratings, reviews, viewing progress
│   │   ├── lists.py         watchlist and hidden movies
│   │   ├── browse.py        landing-page rows, Continue Watching, trending, top-rated per genre
│   │   ├── recommend.py     recommendation generation and serving, admin regeneration
│   │   ├── catalog.py       admin catalogue
│   │   ├── data.py          admin data loading
│   │   ├── admin.py         admin menu and statistics
│   │   ├── movielens.py     MovieLens download and import
│   │   ├── tmdb.py          TMDB poster URLs
│   │   ├── templates/       Jinja pages
│   │   └── static/          CSS and JavaScript (carousels, charts)
│   └── tests/               unittest suite
├── db/
│   ├── init/                schema (10 tables) and sample data, applied on the first start
│   ├── import/              MovieLens CSV → tables, in one transaction
│   └── migrations/          ALTERs for an existing database volume
├── sql/                     the core queries (03) and the same queries with test values (04)
├── docs/                    recommendation design notes
├── env/                     docker-compose.yml and .env.example
├── data/                    optional local MovieLens CSVs (git-ignored)
├── part2/                   relational design: diagrams, report, queries with results
└── AGENTS.md                project context for AI coding agents (CLAUDE.md imports it)
```

## Notes for development

- Schema changes go in `db/init/`. Init scripts run only on an empty volume, so re-create it with
  `down -v`, or apply the matching file in `db/migrations/` to keep the data.
- `app/` is mounted into the container and Flask runs in debug mode, so code and template changes reload on save.
- All timestamps are stored and read in UTC.
- Values are always passed to SQL as parameters; Jinja escapes all output; passwords are hashed; role checks run on the server.

## Troubleshooting

- **`port is already allocated`** — another program uses the port. Change `DB_HOST_PORT`, `APP_HOST_PORT` or `ADMINER_HOST_PORT` in `env/.env`.
- **Schema changes do not show up** — run `docker compose -f env/docker-compose.yml down -v`, then start again.
- **`no configuration file provided`** — run the command from the repository root with `-f env/docker-compose.yml`.
- **No posters** — check `TMDB_API_KEY` in `env/.env`, then run `docker compose -f env/docker-compose.yml run --rm posters`.
- **The app keeps restarting** — check `docker compose -f env/docker-compose.yml logs app`.
