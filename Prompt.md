# AI Prompts Used

## AI Tool & Model
- **Tool:** Gemini (macOS Desktop Agent)
- **Model:** Gemini 2.5 Pro (Argon 4)

## Prompt 1 — Auditing & Fixing Broken Page Objects and Test Suites
> Review the existing Playwright TypeScript project targeting `https://practicesoftwaretesting.com/`.
>
> Identify why the current Page Objects and tests fail:
> 1. Inspect the live DOM `data-test` attributes on `/auth/register`, `/auth/login`, `/`, `/checkout`, and `/auth/forgot-password`.
> 2. Fix `pages/RegisterPage.ts` and `tests/01-register.spec.ts` so all required registration fields (including `house_number`) are filled without swallowing errors via `.catch(() => {})`.
> 3. Implement `tests/02-login.spec.ts` with both negative (invalid credentials) and positive (newly registered user) login scenarios.
> 4. Fix `pages/CatalogPage.ts` and `tests/03-buy-product.spec.ts` to wait for cart state updates before navigating to `/checkout`.
> 5. Verify whether `/compare` exists on Toolshop v5.0; if not, replace `tests/04-compare.spec.ts` with a real catalog search and price-sorting suite (`tests/04-search-filter.spec.ts`).

## Prompt 2 — Resolving CI Flakiness & Shared Demo Account Collisions
> After running the suite in GitHub Actions, `02-login.spec.ts`, `03-buy-product.spec.ts`, and `05-reset-password.spec.ts` timed out or flaked against the live public demo server.
>
> Apply these targeted fixes:
> 1. Update `CatalogPage.openFirstProduct()` to skip out-of-stock cards (`a.card:not(:has-text("Out of stock"))`) so `add-to-cart` is never disabled.
> 2. Provision fresh users via `POST https://api.practicesoftwaretesting.com/users/register` inside `02-login.spec.ts` and `05-reset-password.spec.ts` instead of relying on the locked/rate-limited shared demo account, and verify `auth-token` in `localStorage` on `/account`.
> 3. Increase `expect.timeout` to `15000` ms in `playwright.config.ts` and change `BASE_URL` fallback from `??` to `||` so empty GitHub Actions variables still resolve to `https://practicesoftwaretesting.com`.

## Prompt 3 — Configuring the SIS 2 GitHub Actions CI Pipeline
> Configure the repository for the SIS 2 Playwright CI pipeline:
> 1. Update `playwright.config.ts` to switch `forbidOnly`, `retries: 2`, `workers: 2`, `trace: 'on-first-retry'`, and `list`/`blob`/`junit` reporters when `process.env.CI` is set.
> 2. Add `merge.config.ts` in the project root to merge shard blob reports into a single HTML report and `reports/junit-merged.xml`.
> 3. Create `.github/workflows/playwright.yml` triggered on `push`, `pull_request`, and `workflow_dispatch`, using `setup-node` with `cache: npm`, `npm ci`, `npx playwright install --with-deps chromium`, a 4-shard matrix (`--shard=i/4`), and a `merge-reports` job with 14-day artifact retention.
> 4. Update `.gitignore` to exclude `node_modules/`, `test-results/`, `playwright-report/`, `blob-report/`, `reports/`, and `all-blob-reports/`, and add the `## CI` section to `README.md`.

## Prompt 4 — Documentation & Runtime Table Formatting
> Help me structure `Description.md` (project scope and 7 automated test cases) and `Review.md` (summary of selector fixes, API test-data isolation, and CI configuration decisions).
>
> Format the `### Runtime` comparison table in `README.md` using my GitHub Actions 1-shard (`Run #14`: 58 s total, 34 s job) and 4-shard (`Run #18`: 54 s total, 36 s slowest shard) metrics, and explain why per-shard setup overhead dominates for a 7-test suite.
