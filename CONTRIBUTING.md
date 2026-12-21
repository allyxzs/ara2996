# Contributing to ARA 2996 · Organizer

Thanks for helping the Home Safety Organizer keep homes orderly, safe and private.

## Ground rules
- **Local-first:** no trackers, analytics, external fonts/CDNs or network calls for core features; everything works offline from `index.html`.
- **Trilingual parity (i18n):** every user-facing string ships in English, Português (pt-BR) and Español together; update all three READMEs when behaviour changes.
- **Safety first:** storage advice must keep chemicals/medicines locked, exits clear and heavy items low. Never publish real inventories, key locations or alarm codes.
- **Accessibility:** semantic HTML, visible focus, contrast and keyboard operation.

## Development
1. Fork/clone; open `index.html` (no build, no install).
2. Make focused changes with clear commits.
3. Run tests before a pull request:

```bash
node tests/run.mjs
```

## Pull requests
Describe change, reason and test output; screenshots in EN/PT/ES for visual changes; one topic per PR; update `CHANGELOG.md` Unreleased for user-visible changes. Issues use fictional examples only, in any of the three languages.
