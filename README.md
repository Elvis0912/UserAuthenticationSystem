# AuthSystem — Full-Stack Authentication System

A full-stack user authentication app: **ASP.NET Core 9 Web API** + **React 18 (Vite)** + **MySQL**, with JWT bearer auth, BCrypt password hashing, parameterized stored procedures, a global exception middleware and a split-screen glassmorphism UI.

![Login page](screenshots/frontend%28React%29/Login-Page.png)

## Features

- **Registration** — duplicate-email check in the database, passwords hashed with BCrypt before they ever reach SQL
- **Login** — JWT issued on valid credentials; "Keep me signed in" persists the token in `localStorage`, otherwise `sessionStorage`
- **Protected profile** — `GET /api/user/profile` requires a valid bearer token and reads the email claim from it
- **React auth flow** — Axios request interceptor attaches the bearer token; response interceptor clears the session and redirects to `/login` on a `401`
- **Password show/hide** toggle on the login and registration forms
- **Hardening** — parameterized stored-procedure calls, unique email constraint, token expiry validation, global exception middleware
- **Logging** — Serilog to console and rolling daily files
- **API docs** — Swagger UI with a bearer-token security scheme

## Tech stack

| Layer | What it uses |
| :--- | :--- |
| **Backend** | ASP.NET Core 9 Web API, layered projects (`API`, `BL`, `DL`, `DTO`, `GL`), JWT Bearer, BCrypt.Net-Next, `MySql.Data` (ADO.NET), Serilog, Swashbuckle |
| **Database** | MySQL 8 — `Users` table + `sp_AuthUser` stored procedure |
| **Frontend** | React 18, Vite 5, React Router 6, Axios, SweetAlert2 (CDN) |

## Screenshots

| Register | Dashboard |
| :---: | :---: |
| ![Register page](screenshots/frontend%28React%29/Registration-Page.png) | ![Dashboard](screenshots/frontend%28React%29/Dashboard-Page.png) |

API screenshots (Swagger / Postman calls for register, login and profile) are in [`screenshots/backend(WebApi)`](screenshots/backend%28WebApi%29).

## Project structure

```
backend/
  AuthSystem.API/     controllers, middleware, Program.cs, Swagger
  AuthSystem.BL/      AuthBL — validation, hashing, token issue
  AuthSystem.DL/      UserDL — ADO.NET calls to sp_AuthUser
  AuthSystem.DTO/     request/response DTOs
  AuthSystem.GL/      JwtHelper, PasswordHasher
database/
  Db_Table.sql        database + Users table
  Stored_Procedure.sql sp_AuthUser (REGISTER / LOGIN / PROFILE)
frontend/
  src/pages/          Login, Register, Dashboard
  src/services/api.js Axios instance + interceptors
screenshots/          UI and API screenshots
```

## Run locally

### 1. Database

Run [`database/Db_Table.sql`](database/Db_Table.sql), then [`database/Stored_Procedure.sql`](database/Stored_Procedure.sql) in MySQL (or MySQL Workbench). The first creates the `authdb` database and `Users` table; the second creates `sp_AuthUser`.

### 2. Configure the API

Set your own MySQL connection string and JWT key instead of the placeholders in `backend/AuthSystem.API/appsettings.json`. Prefer user-secrets so nothing sensitive lives in the repo:

```bash
cd backend/AuthSystem.API
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "server=localhost;database=authdb;user=YOUR_USERNAME;password=YOUR_PASSWORD"
dotnet user-secrets set "Jwt:Key" "a-random-secret-with-at-least-32-characters"
```

### 3. Run the API

```bash
cd backend/AuthSystem.API
dotnet restore
dotnet run
```

API: `http://localhost:5000` — Swagger UI: `http://localhost:5000/swagger`

### 4. Run the frontend

```bash
cd frontend
npm install
npm run dev
```

App: `http://localhost:5173` (Vite proxies `/api` to `http://localhost:5000`).

## API endpoints

| Method | Endpoint | Body / auth | Returns |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | `{ username, email, password }` | `200` on success, `409` if the email exists |
| `POST` | `/api/auth/login` | `{ email, password }` | `200` + JWT token and username, `404` unknown email, `401` wrong password |
| `GET` | `/api/user/profile` | `Authorization: Bearer <token>` | `200` + user details (no password hash), `401` without a valid token |

## Security notes

- Passwords are hashed with **BCrypt** (`BCrypt.Net-Next`) and verified with `BCrypt.Verify` — plaintext is never stored or logged.
- All database access goes through the **parameterized** stored procedure `sp_AuthUser` (`MySqlCommand` parameters), so inputs are never concatenated into SQL.
- JWTs are validated for issuer, lifetime and signing key; tokens expire after 1 hour.
- The production JWT key and connection string are read from configuration, not hard-coded.
- For real deployments, restrict CORS to the frontend origin (the demo uses `AllowAll` for local development).

## Testing scenarios

Verified manually in development:

1. **Successful login** — token returned and stored (`localStorage` when "Keep me signed in", otherwise `sessionStorage`).
2. **Invalid login** — wrong password returns `401` with a clear error message.
3. **Duplicate registration** — blocked by the unique email constraint (`409`).
4. **401 handling** — a missing, expired or tampered token clears the session and redirects to `/login`.
5. **Protected profile** — Swagger's bearer auth returns the logged-in user's details.

---

*Built as a two-day technical assignment.*
