# Rumi Español

Rumi is a Spanish practice app for a young child who cannot read yet: one self-contained HTML file carrying the markup, styles, app logic and a bank of base64-embedded Spanish audio clips, so it works offline and every answer option is a picture — emoji first, no reading required. The child's name is never hardcoded; the app ships with an empty default and a `{NAME}` substitution the family fills in locally, and the test suite enforces that with a hashed check (`scripts/rumi-unit-test.mjs`). The toolchain under `scripts/` regenerates strings, audio and cues, and `scripts/ci-check.mjs` gates the failure this app actually has: a truncated clip renders a perfect page and plays silence, and a young child will not report it. This is the public mirror of the private working repo — current tree, no history — and `scripts/leak-check.mjs` keeps personal data from ever landing here.

## Run it

Serve the folder with any static file server and open `rumi-espanol-app.html`. Gates: `npm run check`, `npm run test:rumi`, `npm run leak:check`.

## License

MIT — see [LICENSE](LICENSE).
