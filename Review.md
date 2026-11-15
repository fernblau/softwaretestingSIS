# AI Results Review, Troubleshooting & Modifications

## 1. Initial State vs. Reviewed Implementation (Part 1: Test Suites)
Before review, the repository contained 5 test files (`01-register.spec.ts` through `05-reset-password.spec.ts`) and 6 Page Object classes in `pages/`, but running `npx playwright test` failed across the suites. Below is how each AI-generated file was reviewed, debugged, and modified:

1. **Incomplete Registration Form & Swallowed Errors (`pages/RegisterPage.ts`, `tests/01-register.spec.ts`)**
   - *Initial AI output:* `RegisterPage.registerNewUser()` only filled `first_name` and ignored the remaining form fields while wrapping `.fill()` and `.click()` in `.catch(() => {})`, hiding errors.
   - *Review & Modification:* Inspected the live DOM on `https://practicesoftwaretesting.com/auth/register` and Playwright's `error-context.md`, which showed that Toolshop v5.0 requires `house_number` (`[data-test="house_number"]`) in addition to `first-name`, `last-name`, `dob`, `country`, `postal_code`, `street`, `city`, `state`, `phone`, `email`, and `password`. Added all required fields using `getByTestId(...)`, removed `.catch(() => {})`, and used a strong password (`Password123!Aa`) satisfying all complexity rules.
   - *Justification:* Silent `.catch(() => {})` wrappers cause false positives or cryptic downstream timeouts. Filling all mandatory fields with `getByTestId` makes registration deterministic.

2. **Empty Login Suite & CI Session Verification (`tests/02-login.spec.ts`, `pages/LoginPage.ts`)**
   - *Initial AI output:* `tests/02-login.spec.ts` was completely empty (1 byte), and the shared demo account (`customer@practicesoftwaretesting.com`) was locked on the public server due to failed login attempts by other users.
   - *Review & Modification:* Implemented two tests in `02-login.spec.ts`: (a) negative login with invalid credentials asserting `.alert-danger`, and (b) positive login that provisions a unique user via `POST https://api.practicesoftwaretesting.com/users/register`, logs in through the UI, verifies redirection to `/account`, and asserts that `localStorage.getItem('auth-token')` is populated.
   - *Justification:* During GitHub Actions runs, secondary UI elements on `/account` (`page-title`, `nav-menu`) intermittently stalled waiting on secondary profile requests from shared runner IPs. Verifying the `/account` redirect plus the stored `auth-token` in `localStorage` reliably confirms authentication without shared-account lockouts.

3. **Out-of-Stock Product Selection & Cart Timing (`pages/CatalogPage.ts`, `tests/03-buy-product.spec.ts`)**
   - *Initial AI output:* Clicked `.card.first()`, swallowed errors on `add-to-cart`, and jumped directly to `/checkout` before the cart updated.
   - *Review & Modification:* On GitHub Actions, the first card occasionally resolved to an **Out of stock** item where `add-to-cart` was disabled, causing a 60-second click timeout. Updated `openFirstProduct()` to select `a.card:not(:has-text("Out of stock"))`, waited for `nav-cart` to appear after clicking `add-to-cart`, navigated via `nav-cart`, and asserted that `product-title` on `/checkout` matches the selected product name.
   - *Justification:* Filtering out out-of-stock cards prevents disabled-button timeouts, and waiting for `nav-cart` ensures the cart state is persisted before opening `/checkout`.

4. **Replacing Hallucinated `/compare` Route with Catalog Search & Sorting (`tests/04-search-filter.spec.ts`)**
   - *Initial AI output:* `04-compare.spec.ts` and `ComparePages.ts` navigated to `/compare`, which does not exist in Toolshop v5.0, and used `page.locator('h1, h2, .card-title, body')` so the assertion matched `body` on any page.
   - *Review & Modification:* Deleted `04-compare.spec.ts` and `ComparePages.ts`, added `searchProduct()` and `getProductNames()` to `CatalogPage.ts`, and created `04-search-filter.spec.ts` to test keyword search (`"Pliers"`) and price sorting (`price,asc`).
   - *Justification:* Tests must verify real application features and strict locators (`product-name`, `product-price`, `sort`) rather than matching `body` on a 404 route.

5. **Isolated Test Data for Password Reset (`tests/05-reset-password.spec.ts`)**
   - *Initial AI output:* Relied on `customer@practicesoftwaretesting.com` for the valid password-reset check, which intermittently failed to return `.alert-success` in CI when that shared demo user was locked or rate-limited.
   - *Review & Modification:* Updated `05-reset-password.spec.ts` to register a fresh user via the API before submitting the password-reset form, then verified `.alert-success` for the valid email and `.alert-danger` for a non-existent email.
   - *Justification:* Self-contained test data prevents interference from concurrent users on the public demo site.

## 2. CI/CD Pipeline Review & Modifications (Part 2: SIS 2)
- **`BASE_URL` Fallback (`playwright.config.ts`):** When `vars.BASE_URL` is not defined in GitHub repository variables, GitHub Actions evaluates `${{ vars.BASE_URL }}` to an empty string `""`. Changed `process.env.BASE_URL ?? 'https://practicesoftwaretesting.com'` to `process.env.BASE_URL || 'https://practicesoftwaretesting.com'` so empty strings fall back to the live URL.
- **Assertion Timeout (`playwright.config.ts`):** Increased `expect.timeout` from the 5s default to `15000` (15s) to accommodate network latency between GitHub Actions runners and the public Toolshop API.
- **4-Shard Matrix & Report Merging (`.github/workflows/playwright.yml`, `merge.config.ts`):** Configured 4 parallel shards (`shardIndex: [1, 2, 3, 4]`) uploading intermediate `blob-report-N` (1-day retention) and `test-results-N` (14-day retention), followed by a `merge-reports` job that combines all blobs into `playwright-report` (HTML) and `junit-report` (`reports/junit-merged.xml`).
