# trzr-policy

Public-facing Privacy Policy and Support pages for TRZR.

Hosted via GitHub Pages from the `main` branch root. As of 2026-06-17 these are
hand-built static HTML pages styled to match the TRZR landing page
(black monochrome, Noto Sans JP, 4-tile gestalt mark, JA/EN toggle).
`.nojekyll` disables Jekyll so the HTML is served as-is.

- **Privacy Policy**: https://trzr-app.github.io/policy/ — `index.html`
- **Support**: https://trzr-app.github.io/policy/support/ — `support/index.html`

Both URLs are registered in App Store Connect, so keep these paths stable.

## Editing

1. Edit `index.html` / `support/index.html` (each holds both JA and EN content).
2. Push to `main`; GitHub Pages republishes within ~1 minute.
3. Update the `Effective Date` in `index.html` whenever the policy changes.

## Design source of truth

The shared brand tokens (colors, fonts, gestalt mark) come from the TRZR repo
`docs/brand.md` and the landing page at https://trzr-app.github.io/ .

## Maintainer

Soya Matsumura — TRZR developer.

## Related

- App: TRZR — https://apps.apple.com/app/id6771160852
- Bundle ID: `app.trzr`
