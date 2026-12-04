# RE-1: Add recon@2026 as footer in the main page

## Summary

Add recon@2026 footer to main page

## What changed

- `frontend/src/App.jsx`: renders `<footer className="app-footer">recon@2026</footer>` after the current page, so it shows on the dashboard and on the results and detail views.
- `frontend/src/styles.css`: new `.app-footer` rule (muted, small, centered, with a top border).
- `README.md`: one sentence in "Running locally" noting the footer.

## Decisions

- The footer lives in the `App` shell rather than in `Dashboard`, because the ticket says "main page" but the shell is what every view shares. Putting it there keeps it on every page.
- Styling reuses the existing CSS variables (`--muted`, `--border`) and adds no new colours.

## How each criterion is met

1. "Add recon@2026 as footer in the main page": the footer is rendered by `App.jsx` and is present in the production bundle (see Tests).

## How to verify

```bash
cd frontend
npm run build
grep -o 'recon@2026' dist/assets/*.js   # prints recon@2026
npm run dev                              # open http://localhost:5174, footer at the bottom
```

## Tests

- Added: none. The frontend has no test runner (`package.json` has only `dev`, `build`, `preview`), and the change is static copy, which the TDD guidance exempts.
- `npm run build`: passed (35 modules transformed, no errors).
- Bundle check (`grep -o 'recon@2026' dist/assets/*.js`): found the string.
- Backend pytest: not run. No backend file changed.
- Typecheck / lint: no such script is configured in the frontend or backend, so none was run.

## Docs updated

- `README.md` ("Running locally" section).

## Open questions

- Should the footer appear on the Vite dev server only, or also in the production build? It appears in both, because it is in the app shell.
