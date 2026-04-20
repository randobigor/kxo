# KXO — Комната хранения оружия (Monorepo)

Internal web system for weapon storage accounting and issuance at the 762 shooting club. Desktop-only employee dashboard.

## Monorepo Structure

```
kxo/
├── frontend/    # React 19 + TypeScript 6 SPA (Vite)
└── backend/     # Spring Boot 4 + Java 17 REST API
```

Each subproject is self-contained with its own `package.json` / `pom.xml` and its own `CLAUDE.md`. Read the subproject CLAUDE.md before working in that subproject.

## What the System Does

KXO = "Комната хранения оружия" (Weapon storage room). Staff-facing dashboard for:
- **КХО** — Weapon issuance and return log by date/hour
- **Клиенты** — Client profiles and status management
- **Сотрудники** — Employee profiles
- **Расписание** — Shooting schedule
- **Отчеты** — Reports
- **Справочники** — Reference data

Users: КХО staff (range employees, instructors).

## Frontend ↔ Backend Relationship

- Frontend is a pure SPA — no SSR. All data comes from the backend REST API.
- All API calls go to `VITE_API_BASE_URL` (defaults to `http://localhost:8080`).
- All backend endpoints are prefixed `/api/`.
- Auth: JWT Bearer token. Frontend sends `Authorization: Bearer <token>` header on every authenticated request.
- The frontend is the source of truth for API contract shapes (see `frontend/CLAUDE.md` → API section).

## Running the Project

### Frontend
```bash
cd frontend
npm install
npm run dev        # → http://localhost:5173
npm run build      # production build → dist/
npm run lint       # ESLint
```

### Backend
```bash
cd backend
./mvnw spring-boot:run    # → http://localhost:8080
./mvnw test               # run tests
./mvnw package            # build JAR
```

## Port Assignments

| Service           | Port | Notes                            |
|-------------------|------|----------------------------------|
| Frontend (Vite)   | 5173 | Dev server                       |
| Backend (Spring)  | 8080 | Default Spring Boot port         |
| PostgreSQL        | 5432 | Standard PostgreSQL port         |

## Environment Variables

### Frontend (`.env` at `frontend/`)
```
VITE_API_BASE_URL=http://localhost:8080
```
> TBD: `.env` files not yet created — add before first API integration.

### Backend (`application-local.properties` or env)
```
DB_URL=jdbc:postgresql://localhost:5432/kxo
DB_USERNAME=postgres
DB_PASSWORD=
JWT_SECRET=<random 256-bit hex string>
```

## Shared Conventions

### Language
- **UI text**: Russian (Cyrillic) — labels, messages, page titles
- **Code**: English — variable names, function names, class names, file names
- **Comments**: Either language acceptable

### API Naming
- REST resources: lowercase kebab-case plural (`/api/weapon-issues`, `/api/clients`)
- Path params: camelCase in Spring (`{clientId}`), match frontend route params (`:id`)
- JSON keys: **camelCase** in all request and response bodies
- No trailing slashes

### Dates & Times
- ISO 8601 format in JSON: `"2025-01-15"` (date), `"09:00"` (time), `"2025-01-15T09:00:00Z"` (datetime)

### Error Format
All API errors return:
```json
{
  "status": 400,
  "error": "Bad Request",
  "message": "Human-readable message in Russian",
  "path": "/api/resource",
  "timestamp": "2025-01-15T09:00:00Z"
}
```

## Tech Stack At a Glance

| Layer              | Technology                                |
|--------------------|-------------------------------------------|
| Frontend framework | React 19 + TypeScript 6                   |
| Frontend build     | Vite 8                                    |
| Frontend styling   | Tailwind CSS v4 (CSS-first)               |
| Frontend UI        | shadcn/ui (Radix Nova preset)             |
| Frontend forms     | react-hook-form v7 + zod v4               |
| Frontend routing   | React Router v7                           |
| Backend framework  | Spring Boot 4.0.5                         |
| Backend language   | Java 17                                   |
| Database           | PostgreSQL                                |
| ORM                | Spring Data JPA (Hibernate)               |
| Backend utilities  | Lombok                                    |
| Auth               | JWT Bearer token                          |

## Design System
- Source: Figma project **762-ЛК** — fileKey `0diHL270RIfl2fSY71Y1jp`
- UI Kit: node `22:23` (Header, Status chips)
- КХО screens: node `2265:222` (schedule, issuance/return)
- Primary color: `#006fee`
