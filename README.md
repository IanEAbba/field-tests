# Demand test pages

Three static pages. No build step.

- `solar/` solar production check
- `quotes/` paid price ledger
- `pollen/` backyard pollen sensor waitlist

## Go live

1. Create a form endpoint that accepts a JSON POST (for example Formspree or Web3Forms) and copy its URL.
2. In each `index.html`, set `const ENDPOINT=''` to that URL. The draft banner disappears once it is set.
3. Fill in the operator name and contact address in each `privacy.html`.
4. Repository Settings, Pages: deploy from the `main` branch, root folder. Pages on a free account needs a public repository.
5. Pages are then at `https://<user>.github.io/<repo>/solar/` and so on.
