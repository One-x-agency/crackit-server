# crackit-server

**Type:** Backend API server  
**Description:** RRB Prep API (based on rajraiyani node-backend-boilerplate)

## Tech stack

- TypeScript
- Express
- PostgreSQL (pg)
- Winston logging
- Zod validation
- dbmate migrations
- Docker

## Project structure

```
db/
deploy.sh
docker-compose.yml
Dockerfile
eslint.config.mjs
LICENSE
package-lock.json
package.json
README.md
src/
tsconfig.json
```

## Getting started

```bash
npm install
npm run dev
npm start
npm run build
npm run lint
```

## Environment variables

Create a `.env` file (never commit it). Variables from `.env.example`:

- `ENV`
- `PORT`
- `SERVICE_NAME`
- `JWT_SECRET`
- `DATABASE_URL`
- `DBMATE_MIGRATIONS_DIR`
- `DBMATE_NO_DUMP_SCHEMA`
- `CONSOLE_LOG_LEVEL`
- `FILE_LOG_LEVEL`

## License

Proprietary. Copyright (c) 2026 One-x-agency. All rights reserved. See [LICENSE](LICENSE).
