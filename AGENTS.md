# Repository Guidelines

## Project Structure & Module Organization
- Backend: `app/` (HTTP, Models, Providers), config in `config/`, routes in `routes/` (`web.php`, `auth.php`, `settings.php`).
- Frontend: `resources/js/` (React + TypeScript: `components/`, `pages/`, `layouts/`, `hooks/`), styles in `resources/css/`, Blade in `resources/views/`.
- Public assets: `public/` (Vite output in `public/build/`).
- Tests: `tests/Feature` and `tests/Unit` using Pest + PHPUnit.
- Data: `database/` for factories/seeders; migrations as applicable.

## Build, Test, and Development Commands
- `composer dev`: Run Laravel server, queue listener, log viewer, and Vite concurrently.
- `composer dev:ssr`: Same as above plus Inertia SSR server.
- `npm run dev`: Start Vite in watch mode.
- `npm run build` / `npm run build:ssr`: Production builds (client / client+SSR).
- `composer test` or `php artisan test`: Execute the test suite.
- `npm run lint` / `npm run format` / `npm run types`: ESLint, Prettier, and TypeScript checks.

## Coding Style & Naming Conventions
- PHP: PSR-4 (`App\\`), classes in StudlyCase; controllers/models live under `app/`.
- TS/React: Components in PascalCase; hooks prefixed `use*`; files colocated under `resources/js/`.
- Lint/format: ESLint (recommended + React + Hooks), Prettier (semicolons, single quotes, width 150, tab width 4, Tailwind + organize-imports plugins). Respect `.editorconfig` (LF, 4-space indent).

## Testing Guidelines
- Framework: Pest + PHPUnit. Place integration/HTTP tests in `tests/Feature`, pure units in `tests/Unit`.
- Naming: `*Test.php` (e.g., `DashboardTest.php`).
- Run focused tests: `php artisan test --filter=DashboardTest`.

## Commit & Pull Request Guidelines
- Commits: Imperative mood, concise subject (≤72 chars), optional scope (e.g., `frontend:`, `backend:`). Body explains motivation and key changes.
- PRs: Clear description, linked issues, reproduction/verification steps, screenshots for UI, and notes on migrations/config changes.

## Security & Configuration Tips
- Copy `.env.example` to `.env`, then `php artisan key:generate`. Do not commit `.env`.
- Local dev uses queue + logs via `composer dev`; tests run with SQLite in-memory per `phpunit.xml`.
