# Docker Setup Instructions

This guide starts the Express + Apollo GraphQL API and PostgreSQL database with Docker Compose.

## Prerequisites
- Docker Engine installed and running.
- Docker Compose (usually included with Docker Desktop).

## Project Structure
- `packages/server/Dockerfile.dev`: Defines the development API image.
- `docker-compose.yml`: Starts the API and PostgreSQL with a persistent database volume.

## Start the Backend

Run these commands from the repository root (the folder containing `docker-compose.yml`):

```bash
docker compose up --build -d
```

This builds the API image if needed and starts both the API and PostgreSQL in the background. The first start can take a little while while Docker builds and the database initializes.

### Check status and logs

```bash
docker compose ps
docker compose logs -f server
```

The API health endpoint is [http://localhost:4000/health](http://localhost:4000/health), and GraphQL is at [http://localhost:4000/graphql](http://localhost:4000/graphql). Press `Ctrl+C` to stop following logs; the services keep running.

### Stop and start again

```bash
docker compose down
```

This stops and removes the containers while keeping the `postgres-data` database volume. Start them again later with `docker compose up -d`. If you change server dependencies or the Dockerfile, rebuild with `docker compose up --build -d`.

To intentionally erase the local database too, run `docker compose down -v`; this deletes the `postgres-data` volume.

### Start the web client

The client runs outside Docker in a separate terminal:

```bash
pnpm --filter @mentoring/client dev
```

It is available at [http://localhost:5173](http://localhost:5173).

## Database
- PostgreSQL uses the `postgres-data` Docker volume and is reachable to the API as `db:5432`.
- The API receives its `DATABASE_URL` from Compose. `DB_PATH` is not used by the current TypeORM/PostgreSQL data source.
- Set `CLERK_SECRET_KEY` in the repository-root `.env` file if authenticated API requests need Clerk.
