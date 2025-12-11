# Run Notes

## What was done

- Created `.env` with defaults:
  - `PORT=4000`
  - `DB_HOST=localhost`
  - `DB_PORT=5432`
  - `DB_USERNAME=postgres`
  - `DB_PASSWORD=postgres`
  - `DB_DATABASE=shop_db`
- Added manual migration `src/migrations/1733740000000-init-schema.ts` to create Users, Products, Transactions tables and product status enum.
- Fixed two logic issues for accuracy: product price update (now uses `dto.price`) and transaction stock decrement (now subtracts quantity and toggles status correctly).
- Added unit tests for `ProductsService` (see `src/products/products.service.spec.ts`).

## Blocker encountered

- `docker` command is not available on this machine, so PostgreSQL container and API could not be started. Command attempted: `docker compose -f docker-compose.dev.yml up -d` (fails with `docker : The term 'docker' is not recognized...`).

## How to run when Docker is available

1. Start DB only: `docker compose -f docker-compose.dev.yml up -d`
2. Run migrations against the DB: `npm run migration:run` (uses `.env` for connection).
3. Build app (ensures migrations compiled): `npm run build`
4. Start full stack: `docker compose up -d --build`
5. API should be available at `http://localhost:4000` with Swagger at `/api`.

## Tests

- Unit: `npm test -- products.service.spec.ts`
