# Contributing to ARA 2606 — Meteorologist · Volcanoes

Thanks for helping improve this local-first, trilingual (EN/PT/ES) volcano meteorology agent.

## Principles
- **Local-first:** `index.html` must work offline with no account, server, tracking, or external assets.
- **i18n parity:** every user-visible string exists in English, Portuguese (pt-BR), and Spanish; numbers and units must match across languages.
- **Official warnings first:** content must point to observatory bulletins, VAAC ash advisories, and national weather services, and never present local notes as official warnings.
- **Specific content:** ash dispersion, plume height, inversion, wind shear, and rain-on-ash guidance should stay concrete for the Meteorologist role and Volcanoes theme.

## Before you commit
1. Open `index.html`, switch through EN / PT / ES, and check wording and layout.
2. Run:

   ```bash
   node tests/run.mjs
   ```

   CI runs the same command on push and pull requests.
3. Keep `docs/guide.md` and `examples/scenarios.md` in three-language parity when you edit them.

## Commits and issues
Use short imperative commit messages, keep commits focused, update `CHANGELOG.md` for user-visible changes, and report the test result in pull requests. For issues, include volcano context, language, browser, and reproduction steps; flag safety-critical errors in the title.
