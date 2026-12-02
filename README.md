# Instakill

Instakill is a Spring Boot 3 / Vue 3 starter for an Instagram-style social feed. The project starts as a monolith but is structured for future extraction into independent services.

## Project layout

- `backend/` – Spring Boot application exposing REST and MVC endpoints, backed by SQLite.
- `frontend/` – Vue 3 SPA that consumes the REST API.
- `scripts/` – helper tooling including Gradle bootstrap.

## First run

Make sure you have Java 21 installed (Ubuntu ships `openjdk-21-jdk`).

```bash
# From the project root
./scripts/bootstrap-gradle.sh
./backend/gradlew bootRun
```

On Windows PowerShell:

```powershell
./scripts/bootstrap-gradle.ps1
./backend/gradlew.bat bootRun
```

The bootstrap downloads Gradle 8.9 and generates a local wrapper (ignored by git). Subsequent builds can use the wrapper directly.

## Useful endpoints

- Web feed: http://localhost:8080/feed
- Login page: http://localhost:8080/auth/login
- REST OpenAPI UI: http://localhost:8080/api/swagger
- Health: http://localhost:8080/actuator/health

## "Make It Funnier" (local LLM)

The post composer can rewrite a caption in a funnier style through a model served by LM Studio on port 12345 (`POST /api/funnyfy`). Start LM Studio's server with `google/gemma-3-270m` loaded, then check it with `./scripts/check-local-llm.sh` (or `.\scripts\check-local-llm.ps1`). The endpoint URL comes from `LOCAL_LLM_URL` (default `http://localhost:12345/v1/chat/completions`). If the model server is down, the button shows an error and the text is left unchanged. Details are in `docs/task6-funnyfy-local-llm.md`.

## Authentication

Authentication uses JWT stored in an `ACCESS_TOKEN` HttpOnly cookie. REST clients can authenticate by capturing the cookie returned from `/api/auth/login` or by sending the token manually.

Seed accounts (development profile):

| Username | Email             | Password |
|----------|-------------------|----------|
| alice    | alice@example.com | password |
| bob      | bob@example.com   | password |

## Running tests

```bash
cd backend
./gradlew test
```

The tests cover feed ranking, like toggling, MVC flows, and an end-to-end REST happy-path.

## Frontend

The Vue application lives in `frontend/`. Install dependencies and start the dev server with:

```bash
cd frontend
npm install
npm run dev
```

With default settings, you will be able to access the frontend on `http://localhost:5173/` 
It assumes the backend is running at `http://localhost:8080`.
Check `vite.config.js` for these settings.
# Instakill-Lab-ASE
