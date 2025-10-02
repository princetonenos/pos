# RestoStack Backend (Express + TypeORM + Socket.IO)

This scaffold is a runnable backend for the restaurant system:
- Express + TypeORM (PostgreSQL)
- Socket.IO KDS gateway with station assignment and SLA alerts
- TypeORM migrations + seed script
- Docker + docker-compose for local development

## Quick start (local)
1. Install deps:
   ```bash
   npm ci
   ```
2. Start Postgres (docker-compose):
   ```bash
   docker-compose up -d postgres
   ```
3. Run migrations (after PG ready):
   ```bash
   npm run migrate:run
   ```
4. Run seed:
   ```bash
   npm run seed
   ```
5. Start server in dev:
   ```bash
   npm run start:dev
   ```

The API will be at `http://localhost:4000` and KDS socket.io namespace at `http://localhost:4000/kds`.

## Live preview
Use `docker-compose up --build` to run the backend + postgres. After the container is ready, run migrations and seeders then open the KDS client (see `src/kds/client-example.html`) in your browser to connect.

