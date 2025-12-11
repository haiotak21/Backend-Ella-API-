# Unit Tests

- Module covered: `ProductsService`
- Test file: `src/products/products.service.spec.ts`
- Coverage: create, findAll, findOne, update flows; conflict and not-found branches.
- Last run (local): `npm test -- products.service.spec.ts` → passing (8 tests, 1 suite).
- Notes: Tests use mocked TypeORM repositories; no database required.
