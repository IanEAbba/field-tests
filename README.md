# Demand test pages

Three static pages. No build step.

- `solar/` solar production check. Expected output comes from the PVWatts v8 API (free NLR key, rate limited per hour, visible in the page source by design) and a ZIP lookup from zippopotam.us.
- `solar/installer-closed/` checklist for homeowners whose installer closed, with sourced facts on three installers (read December 2026). Links to the production check.
- `quotes/` paid price ledger. National ranges in `GUIDE` are copied from the linked Angi cost guides (read 2026-12-18).
- `pollen/` backyard pollen sensor waitlist

## Go live

1. Form submissions go to Web3Forms (key already set in each page).
2. To pause collection, set `const ENDPOINT=""` in a page.
4. Repository Settings, Pages: deploy from the `main` branch, root folder. Pages on a free account needs a public repository.
5. Pages are then at `https://<user>.github.io/<repo>/solar/` and so on.
