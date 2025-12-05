# Node + Express + PostgreSQL + Sequelize — Tutorial Repo

This repository is a small tutorial project demonstrating:

- REST API with Node.js + Express
- PostgreSQL as persistent storage
- Sequelize as ORM
- Jest + Supertest for tests (tests run against an in-memory SQLite DB when `NODE_ENV=test`)
- Jenkinsfile showing a basic CI pipeline

Project structure and how to run are included below.

## Project overview

Problem statement: build a simple REST API with CRUD for a single entity `Item` (name, completed).

Tech stack: Node.js, Express, PostgreSQL, Sequelize, Jest, Jenkins.

Goals: learn REST design, Sequelize basics, and a Jenkins pipeline that runs tests on push.

## Folder structure

- `src/config` (DB config if required)
- `src/models` (Sequelize models + index)
- `src/controllers` (business logic)
- `src/routes` (express routes)
- `src/scripts` (helper scripts e.g. to sync DB)
- `tests` (Jest + Supertest tests)
- `Jenkinsfile`

## Quick start (development)

1. Copy environment file:

```powershell
cp .env.example .env
```

2. Install dependencies:

```powershell
npm install
```

3. Start PostgreSQL (local or docker) and update `.env` if needed.

4. Run DB sync (creates tables if not present):

```powershell
npm run migrate
```

5. Start the server:

```powershell
npm run dev
```

## Running tests

Tests run using an in-memory SQLite DB to avoid requiring PostgreSQL locally for CI or dev machine testing.

```powershell
npm test
```

## API endpoints (entity: Item)

- `POST /items` — create
- `GET /items` — list
- `GET /items/:id` — get one
- `PUT /items/:id` — replace/update
- `PATCH /items/:id` — partial update
- `DELETE /items/:id` — delete

Sample curl commands are included later in this README.

## Jenkinsfile (CI)

Pipeline stages included: Checkout → Install → Lint & Test. See `Jenkinsfile`.

## How to extend

Ideas: add authentication, more entities, migrations with `sequelize-cli`, Docker compose for app + Postgres.

---

(See the `src/` and `tests/` folders for implementation.)
