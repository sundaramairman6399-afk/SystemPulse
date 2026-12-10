# SystemPulse — Session Checkpoint

Use this document to resume development accurately after a break.

## Project Identity

- Project: SystemPulse
- Tagline: See the System. Understand the Cause.
- Category: AI-Powered Software Reliability & Engineering Intelligence Platform.
- Repository: https://github.com/sundaramairman6399-afk/SystemPulse.git

## Local Environment

- Operating System: Windows
- Terminal: PowerShell
- Project Directory: E:\Pro\SystemPulse
- Active Branch: main
- Git: 2.52.0.windows.1
- Node.js: v26.4.0
- npm: 11.17.0
- Python: 3.14.6
- Docker Engine: 29.7.2
- Docker Compose: v5.5.0
- Docker Desktop: Running
- Native Windows PostgreSQL client: Not installed; PostgreSQL client is available inside the container.

## Current Milestone

M0 — Project Foundation.

## Completed Project Documentation

- README.md
- PROJECT_SPEC.md
- DEVELOPMENT_LOG.md
- SESSION_CHECKPOINT.md
- CONTRIBUTING.md
- SECURITY.md
- docs/architecture/README.md
- docs/adr/README.md
- docs/adr/0001-initial-architecture.md

## Verified Git History

- 8704a2a — docs: document initial system architecture and ADR
- 11db1c6 — docs: add security policy
- ab261c9 — docs: add contribution guidelines
- 4b67b43 — docs: add development log and session checkpoint
- 2d4b2e8 — docs: add SystemPulse project specification
- e4cfc61 — docs: add initial SystemPulse project README

These commits were previously verified as pushed to origin/main.

## PostgreSQL Development Environment

- Docker Compose file: docker-compose.yml
- Image: postgres:17-alpine
- Verified server version: PostgreSQL 17.12
- Container: systempulse-postgres
- Database: systempulse_dev
- Database user: systempulse_app
- Local port: 127.0.0.1:5432
- Persistent volume: systempulse_postgres_data
- Health status: healthy
- SQL connection test: successful

### Secret Protection

- Local credentials are stored in `.env`.
- `.env.example` contains placeholder credentials only.
- `.env` is ignored by Git.
- Never print, share, or commit `.env`.

### Useful Database Commands

Start database:
`docker compose up -d`

Check status:
`docker compose ps`

View logs:
`docker compose logs --tail 100 postgres`

Stop database without deleting its data:
`docker compose down`

Check readiness:
`docker compose exec -T postgres pg_isready -U systempulse_app -d systempulse_dev`

Run a SQL query:
`docker compose exec -T postgres psql -U systempulse_app -d systempulse_dev -c "SELECT current_database(), current_user;"`

Do not use `docker compose down -v` unless intentionally deleting the persistent database volume.

## Current Git Status Before Documentation Update

Previously verified uncommitted files:
- .env.example
- .gitignore
- docker-compose.yml

The `.env` file is correctly ignored.

The documentation changes in this session must also be reviewed, committed, and pushed before treating this work as complete.

## Architecture Decisions

- The product has four top-level modules.
- The AI Investigation Agent belongs inside Module 4 — AI Root Cause Investigation.
- The initial AI agent operates in read-only mode.
- Agent tool calls must be bounded and auditable.
- Retrieved logs, source files, and other evidence are untrusted data, not instructions.

## Next Development Tasks

1. Verify the updated development log and checkpoint.
2. Review the Git diff and check for accidental secrets.
3. Commit and push the PostgreSQL development environment and documentation updates.
4. Update README.md with verified local development setup instructions.
5. Finish remaining M0 foundation checks.
6. Confirm M0 completion before starting application implementation.

## Development Rules

- Begin sessions by reviewing README.md and this checkpoint.
- Documentation before implementation.
- Work one task at a time.
- Provide complete PowerShell instructions where practical.
- Verify every task before proceeding.
- Use meaningful commits and push completed work.
- Keep secrets out of Git.
- Do not claim planned features are implemented.
- Update DEVELOPMENT_LOG.md and SESSION_CHECKPOINT.md at the end of every session.

## Resume Instructions

Start by checking Git status and reviewing README.md, PROJECT_SPEC.md, DEVELOPMENT_LOG.md, and SESSION_CHECKPOINT.md.

The PostgreSQL container has already been created and verified. Do not recreate it unnecessarily.

Continue with the next unfinished M0 task. Do not begin application coding until the project foundation is verified.
