# Once Human Crafting Tracker: notes for Claude Code

Self-hosted recipe and guild tracker. Public repo: no secrets or real user data.

@.agents/AGENTS.md

## Stack
- `server.js`: Node server, port 6660 (`PORT` overrides it)
- `db.js`: SQLite. `tracker.db` and `data/` are gitignored.
- `public/`: plain HTML, CSS and JavaScript front end
- `scraper.js`, `seed.js`: recipe and server data

## Run
```bash
npm install
npm run dev                    # restarts on changes
npm run seed                   # loads the seed data
docker compose up --build -d   # http://localhost:6660
```

## Conventions
- `tracker.db` holds real accounts. Back it up before running `seed.js` or `reset-admin.js`.
- `deploy.sh` and `update.sh` are for a Linux server. Keep LF line endings.
