# OctoCAT Supply Chain Management — API

Express REST API with SQLite persistence for the OctoCAT Supply Chain Management application.

## Quick Start

```bash
npm install
npm run db:seed    # Initialize and seed the database
npm run dev        # Start development server on port 3000
```

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server with hot reload |
| `npm run build` | Compile TypeScript |
| `npm start` | Start production server |
| `npm run test` | Run tests |
| `npm run test:coverage` | Run tests with coverage |
| `npm run lint` | Lint source code |
| `npm run db:init` | Initialize database schema |
| `npm run db:seed` | Seed database with sample data |

## Architecture

- `src/routes/` — Express route handlers with Swagger documentation
- `src/models/` — TypeScript type definitions
- `src/repositories/` — Data access layer (SQLite)
- `src/db/` — Database connection and configuration
- `src/utils/` — Shared utilities
- `database/migrations/` — Sequential SQL migration files
- `database/seed/` — Seed data scripts
- `docs/` — Architecture and integration documentation
- `infra/` — Deployment scripts

See `docs/architecture.md` for detailed design documentation.
