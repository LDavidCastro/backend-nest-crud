# AGENTS.md

## Project shape

- NestJS 12 API with SQLite (sql.js + TypeORM) and JWT auth. Entrypoints: `src/main.ts` (port from `PORT`, defaults to 3001) and `src/app.module.ts`.
- Domain modules live under `src/`: `users`, `auth`, `productos`. Each module owns its entities, DTOs, service, and controller.
- Configuration comes from `.env`, loaded by `@nestjs/config`. `.env.example` is committed; `.env` is gitignored.

## Architecture rules

- **SOLID / modular**: one domain per NestJS module. Controllers are thin; business logic lives in services. Inject repositories via TypeORM's `Repository<T>`.
- **DTOs**: every input has a class-validator DTO under the module's `dto/` folder. Use `@IsString`, `@IsEmail`, `@IsNumber`, `@IsBoolean`, `@IsOptional`, etc. Pipes are configured globally with `whitelist: true, transform: true`.
- **Passwords**: use `bcryptjs` (already installed). Hash with `bcryptjs.hash()` and compare with `bcryptjs.compare()`.
- **Auth**: JWT strategy in `auth/strategies/jwt.strategy.ts`, guard in `auth/guards/jwt-auth.guard.ts`. Protect routes with `@UseGuards(JwtAuthGuard)`.
- **Documentation**: architectural decisions, endpoints, and module structure are documented in `documentation/Documentacion_proyecto.md`.

## Toolchain

- **Package manager**: npm. `package-lock.json` is committed.
- **Linter**: oxlint (not ESLint). Type-aware lint is enabled: `npm run lint` runs `oxlint --type-aware src/ test/`. Config in `.oxlintrc.json`.
- **Formatter**: Prettier with `singleQuote: true` and `trailingComma: "all"`. Run `npm run format`.
- **Type check**: `npx tsc --noEmit` (not a package script; `tsconfig.json` has `strict: true`).
- **Build**: `npm run build` → `nest build` → `dist/`. `tsconfig.build.json` excludes tests.

## Tests

- Jest is invoked with `--experimental-vm-modules` because NestJS 12 packages are ESM. Do not run plain `npx jest`; use the npm scripts.
- `npm test` / `npm run test:e2e` run `jest` and `jest --config ./test/jest-e2e.json` respectively.
- Tests may leave async handles open; if a run hangs, use `npm test -- --forceExit` or `npm run test:e2e -- --forceExit`.
- `jest.config.ts` reads path aliases from `tsconfig.json` automatically, so adding aliases there is enough.

## Runtime notes

- NestJS 12 packages are ESM-only. Node must be `>=20.19` or `>=22.12` so `require(esm)` works.
- `start:prod` runs `node dist/main`, so `npm run build` is required first.
- SQLite database is stored in `database.sqlite` (gitignored), created automatically on startup via `synchronize: true`.
