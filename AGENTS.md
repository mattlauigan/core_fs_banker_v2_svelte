# Repository Guidelines

## Project Structure

This is a SvelteKit 2 app using Svelte 5, TypeScript, and Tailwind CSS. `src/routes/` contains file-based routes, including authentication and transaction screens. Keep page UI in `+page.svelte`, shared route UI in `+layout.svelte`, and server-side page logic in `+page.server.ts`. Reusable UI lives in `src/components/` under `primitives/`, `composites/`, and `layouts/`. Shared services and types live in `src/lib/`, with stores in `src/stores/` and utilities in `src/utils/`. Put styles in the appropriate `src/css/` subdirectory and public assets in `static/`. Tests live alongside source under `src/`.

## Build, Test, and Development Commands

- `npm ci` installs dependencies from `package-lock.json`.
- `npm run dev` starts Vite with hot reload. `npm start` starts Vite on port 3000.
- `npm run check` syncs SvelteKit types and runs `svelte-check`.
- `npm test` runs all Vitest projects once. `npm run test:unit` starts Vitest in watch mode.
- `npm run build` creates the production build. `npm run preview` serves that build locally.

## Coding Style and Naming

Match the surrounding file’s indentation and quote style. The codebase uses both two-space indentation and tabs. Use TypeScript in Svelte scripts and follow nearby Svelte 5 patterns such as typed `$props()`. Use PascalCase for new reusable components, camelCase for functions and variables, and SvelteKit’s reserved filenames for routes. Use `npm run check` for static validation. The repository has no configured lint or format script.

## Testing Guidelines

Use `*.svelte.spec.ts` for Svelte component tests and `*.spec.ts` for Node tests under `src/`. Vitest also accepts `.test` and JavaScript variants. Component tests use `vitest-browser-svelte` with headless Chromium through Playwright. Install Chromium with `npx playwright install chromium` if needed. Run `npm test -- --project client` or `npm test -- --project server` to target one project. Each test needs an assertion. Add regression coverage for behavior changes. No coverage threshold is configured.

## 3. Standard Operating Procedure (Feature Execution Pipeline)

Follow this five-step sequence whenever building a new REST-backed module.

1. **Contract & Hooks (`@api-architect`)**
   - Prompt — `"@api-architect Using this endpoint spec [paste JSON/Swagger], create types in src/types/[feature].ts and query hooks in src/api/[feature].ts."`
2. **Stateless Views (`@ui-builder`)**
   - Prompt — `"@ui-builder Using the types in src/types/[feature].ts, build the [Feature]Table and [Feature]Form components in src/components/[feature]/."`
3. **Access Control (`@auth-guardian`)**
   - Prompt — `"@auth-guardian Ensure routes and action buttons enforce [feature].view, [feature].create, [feature].edit, and [feature].delete permissions."`
4. **Page Assembly (`@feature-weaver`)**
   - Prompt — `"@feature-weaver Assemble [Feature]Page in src/pages/ by wiring src/api/[feature].ts into src/components/[feature]/ with RBAC guards."`
5. **Mocking & Tests (`@qa-sentinel`)**
   - Prompt — `"@qa-sentinel Generate MSW mocks in src/mocks/ and write integration tests in src/__tests__/ verifying happy paths and 422 validation errors."`

## Commits and Pull Requests

Follow recent commit subjects such as `feat: add terminal registration` or `refactor(http): update HTTP utilities`. In PRs, describe the change and verification performed, link related issues when available, and include screenshots for visible UI changes. Use `.env_sample` as the local configuration reference and keep credentials in the ignored `.env` file.
