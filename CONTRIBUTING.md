# Contributing to ARA 2680 — Mountaineer · Soils

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent.

## Principles
- **Local-first:** the page must work offline from `index.html` with no build step, no server and no account. Do not add trackers, remote fonts or network calls.
- **i18n parity:** every user-facing string exists in English, Portuguese and Spanish with the same keys. A change in one locale is incomplete until the other two match.
- **Specific, real content:** soil and mountain guidance should name observable signs (texture, moisture, erosion, crust) rather than generic advice.
- **Safety:** never present guidance as certification; keep forecasts, maps and local advice authoritative.

## Workflow
1. Edit `index.html`, the READMEs (`README.md`, `README.pt-BR.md`, `README.es.md`), `docs/guide.md` or `examples/scenarios.md`.
2. Keep EN/PT/ES sections in parity — same structure, same facts, natural wording in each language.
3. Run the tests before committing:

   ```bash
   node tests/run.mjs
   ```

4. All checks must pass: required files, trilingual markers, banner and workflow presence.
5. Use small, descriptive commits, one concern per commit.

## Content notes for the Mountaineer
When adding soil guidance, describe how to observe it in the field (colour, crumble, stickiness, rills, roots), what it implies for footing and slope stability, and when to turn back. Translate the observation, not just the words.

## Pull requests
Explain what changed, which locales were touched, and paste the `node tests/run.mjs` result. Screenshots of `index.html` in each language are welcome.
