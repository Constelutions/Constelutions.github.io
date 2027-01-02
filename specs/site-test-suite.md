# Test suite for the marketing site

Status: **proposed**. Nothing here is implemented yet.

## Problem

The site has no automated tests, and no workflow runs on pull requests. `deploy.yml` runs on a push to `master`, so a broken dependency bump is first seen after it merges.

## Tools

- **Vitest** for checks that read files: sources and the built `dist/`.
- **Playwright** with **`@axe-core/playwright`** for checks that need a browser.
- All tests in TypeScript, under `src/site/tests/`. New packages go through the usual package check before they are installed.

## Phases

Each phase is one pull request and is useful on its own.

### 0. Run what already exists on every pull request

A `ci.yml` workflow on `pull_request`: frozen install, `pnpm run build`, `pnpm exec astro check`, and a Docker image build.

Pin one pnpm version with `packageManager` in `package.json`. Today the deploy workflow uses pnpm 10, the Dockerfile takes `pnpm@latest`, and a developer machine may have 12. Update the Node version in the same change so that CI, the Dockerfile and local work agree.

### 1. Checks on the built site (Vitest)

| Check | Rule it protects |
| --- | --- |
| Every `data-i18n*` key in `dist/` has a non-empty `es` and `en` value | Language conventions |
| One `<main>` and one `<h1>` per page; heading levels never skip | Accessibility rules |
| Internal links end in `/` and resolve to a built page and anchor | `trailingSlash: "always"` |
| No HTML comments in the built pages | Payload rules |
| The service `<option>` values match `services.json` ids plus `other` | The contact relay's validation |

Keys in the dictionary that no page uses (`tech_*`, `stat*_l`, from two components that are not rendered) should be a warning, not a failure.

### 2. Behaviour in a browser (Playwright)

The captcha and the contact relay are **always intercepted**. A test never reaches production: route `captcha.constelutions.tech` to a stub `cap-widget` script, and `relay.constelutions.tech` to a canned response.

- **Contact form:** empty and invalid fields; captcha not solved; 200; 400 with field names; 403 resets the widget; 429 shows the rate-limit text; 500; network failure; the 15-second timeout (with Playwright's clock); the payload shape, honeypot included.
- **Language:** switches to English, survives a reload, and rolls back when the dictionary chunk fails to load.
- **Theme:** switches, survives a reload, and does not flash.
- **Navigation:** the mobile menu opens and closes; `/#contact` lands on the form.
- **Accessibility:** axe on every page, in **both themes**.
- **Layout:** no horizontal scroll at 390 px; no console errors.

### 3. The container (Playwright request context)

Against the built nginx image:

- `/healthz` and every page return 200; an unknown path returns the branded 404.
- Security headers are present on HTML **and** on `/_static/` assets.
- The CSP nonce in the header matches every `<script>` and `<style>`, and loading a page reports no CSP violation.
- No `Server` header; `/about` redirects to `/about/` with a relative `Location`.
- Scanner paths such as `/wp-login.php` return 404.

## Known failures to expect

- **Light mode contrast.** Dark chip and tile backgrounds stay dark in light mode. The hero tags are affected too, although the known-gap list in `.claude/rules/web-performance-and-a11y.md` does not name `Hero`. Fix these before turning the light-theme axe run on, or mark it as an expected failure with a link to the fix.
- **Footer year.** `Footer.astro` hard-codes 2026.

## Left out for now

- **Screenshot comparison.** The star field and constellation are random, so pictures differ on every run. It needs a seeded or hidden canvas first.
- **Unit tests of `main.ts`.** Its logic lives inside one closure. Phase 2 covers the behaviour without a refactor; splitting the contact form into its own module can follow if those tests prove slow.
