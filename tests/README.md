# Service Orders Checks

`npm test` checks the newest saved version in `releases/`; `node tests/run.js --version 20261108a`
checks another; `node tests/run.js "sign-in"` runs only the checks whose name contains those words.

- `harness.js` opens the page in a headless browser against a pretend sign-in and a pretend save
  relay (with real version clashes), serving the files from this repository. Nothing real is read
  or changed, and nothing outside is reached.
- `fixtures.js` is the made-up sample data: two invented companies, invented people, `.test`
  email addresses. This repository is public, so never put real names, figures or contacts here.
- `shared-session.js` is a copy of the live shared sign-in (`/assets/session.js`, GitMISMO.github.io), so the checks sign in,
  send codes and reset passwords through the same screen people see (Contractor HQ uses it from 20261122j). Refresh the
  copy when Perry changes the live one. `session-stub.js` is the older stand-in, no longer used.
- The accessibility check runs axe-core (`node_modules/axe-core`, installed by `npm install`) inside each page and
  fails on any WCAG 2.1 A or AA problem (CN-226).
- `run.js` holds the checks. When you add a feature, add a check for it here.

The checks run on GitHub on every upload (`.github/workflows/checks.yml`) and again before every
publish (`.github/workflows/publish.yml`).
