# StartTech frontend (MuchToDo client)

The React single-page app for StartTech: register, log in, manage to-dos, and change your password.

| | |
|---|---|
| Framework | React 19, TypeScript, Vite 7 |
| Routing | TanStack Router (file-based, `src/routes/`) |
| Data | TanStack Query and Axios (`src/lib/apiClient.ts`, cookies sent with `withCredentials`) |
| Forms | react-hook-form with zod validation |
| UI | Tailwind CSS 4, Radix UI primitives |

## Run locally

```bash
cp .env.example .env    # VITE_API_BASE_URL points at the backend, default http://localhost:8080
npm ci
npm run dev             # http://localhost:5173
```

Start the backend first. See [../../backend/Server/README.md](../../backend/Server/README.md).

## Build

```bash
npm run build           # type-check, then output to dist/
npm run preview         # serve dist/ locally
```

In production, `dist/` is synced to S3 and served through CloudFront by the `frontend-ci-cd.yml` pipeline. See the [repo README](../../README.md).

## Routes

| Path | Page |
|---|---|
| `/` | landing |
| `/register`, `/login` | authentication |
| `/todos` | to-do list (create, complete, delete) |
| `/profile`, `/change-password` | account |
| `/health` | shows the backend health status |
