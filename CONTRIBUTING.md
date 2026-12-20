# Contributing to ARA 2760 · Tracker · Penguins

Thank you for helping improve this local-first, trilingual (EN/PT/ES) penguin-tracking agent.

## Principles
- **Local-first:** `index.html` must work offline with no build step, account, tracking, or external requests.
- **i18n parity:** every user-facing string must exist in English, Português (pt-BR), and Español, with matching meaning.
- **Wildlife first:** content must encourage distant, non-invasive observation of penguins.

## Before submitting
1. Open `index.html` locally and check all three languages.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

3. Keep commits small and descriptive; update `CHANGELOG.md` for user-visible changes.
4. Do not add dependencies, analytics, or network calls without discussion.

## Reporting issues
Include browser, language, steps to reproduce, and expected versus actual behaviour. For wildlife-content corrections, cite a reliable source.
