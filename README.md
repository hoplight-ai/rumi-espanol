# Rumi Español

Rumi is a Spanish practice app for a young child who cannot read yet: one self-contained HTML file carrying the markup, styles, app logic and a bank of base64-embedded Spanish audio clips, so it works offline and every answer option is a picture — emoji first, no reading required. The child's name is never hardcoded; the app ships with an empty default and a `{NAME}` substitution the family fills in locally, and the test suite enforces that with a hashed check (`scripts/rumi-unit-test.mjs`). The toolchain under `scripts/` regenerates strings, audio and cues, and `scripts/ci-check.mjs` gates the failure this app actually has: a truncated clip renders a perfect page and plays silence, and a young child will not report it. This is the public mirror of the private working repo — current tree, no history — and `scripts/leak-check.mjs` keeps personal data from ever landing here.

## Name, preview and icon

`apple-touch-icon.png`, `icon-{32,192,512}.png` and `rumi-og-card.png` are byte-identical to the private working repo's, so the two cannot drift. Without the touch icon, iOS saves a screenshot of the page as the home-screen tile instead of an icon.

`og:image` must be an absolute URL or the link renders as a blank card with no error anywhere. This repo has no deployment of its own, so it points at the raw file on GitHub. **If you fork this, repoint `og:image`, `twitter:image` and `og:url` at wherever you serve it**, and edit the name in `manifest.json`.

`scripts/ci-check.mjs` exempts exactly two link rels — `apple-touch-icon` and `manifest` — from the self-contained rule, and asserts the exemption stays exactly that size. Neither is a subresource of the running app: iOS fetches the icon when somebody taps "Add to Home Screen" and a browser fetches the manifest at install time, both while online, so the offline guarantee this repo exists to keep is untouched.

## Run it

Serve the folder with any static file server and open `rumi-espanol-app.html`. Gates: `npm run check`, `npm run test:rumi`, `npm run leak:check`.

## License

MIT — see [LICENSE](LICENSE).
