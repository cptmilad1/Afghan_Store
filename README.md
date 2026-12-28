# Afghan Store

Afghan Store is a full-stack online store project with an inventory-oriented backend and a React-based frontend.

## Technology

| Area | Stack |
| --- | --- |
| Frontend | React 19, Vite 8, Tailwind CSS 4 |
| Client state and forms | Zustand, React Hook Form |
| Internationalization | i18next |
| Backend | Node.js, Express 5 |
| Database | PostgreSQL |
| Authentication and security dependencies | bcrypt, JWT, Helmet, CORS, express-validator |
| Local infrastructure | Docker Compose |

## Repository structure

- `frontend/` - React client.
- `backend/` - REST API.
- `database/` - schema and seed data.
- `docs/` - project documentation.
- `compose.yaml` - local multi-service configuration.

## Local development

Install root dependencies:

```bash
npm install
```

Install frontend and backend dependencies:

```bash
npm install --prefix frontend
npm install --prefix backend
```

Start the application workspaces:

```bash
npm run dev
```

The frontend and backend can also be run independently with their workspace scripts.

## Docker

A Docker Compose configuration is included. Review `compose.yaml` before using it: replace all development-only credentials and secrets, verify the PostgreSQL container port mapping, and do not reuse local defaults in a deployed environment.

## Security

- Keep secrets in environment variables, not source files.
- Use a unique production JWT secret.
- Validate uploaded files and request payloads.
- Restrict CORS and database exposure to the required services only.
