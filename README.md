# Demand test pages

Three static pages. No build step.

- `solar/` solar production check
- `quotes/` paid price ledger
- `pollen/` backyard pollen sensor waitlist

## Go live

1. Form submissions go to Web3Forms (key already set in each page).
2. To pause collection, set `const ENDPOINT=""` in a page.
3. Fill in the operator name and contact address in each `privacy.html`.
4. Repository Settings, Pages: deploy from the `main` branch, root folder. Pages on a free account needs a public repository.
5. Pages are then at `https://<user>.github.io/<repo>/solar/` and so on.
