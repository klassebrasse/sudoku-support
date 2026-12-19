# Sudoku Support Site

A minimal static support and privacy policy website for the Sudoku app, used
for Apple App Store Connect's Support URL and Privacy Policy URL fields.

No build system, no framework, no JavaScript — just plain HTML and CSS.

## Files

- `index.html` — support homepage
- `privacy.html` — privacy policy
- `terms.html` — terms of use (username rules, reporting)
- `APP_PRIVACY.md` — App Store Connect App Privacy answers (keep in sync with `privacy.html`)
- `404.html` — not found page
- `style.css` — shared styles (light/dark mode via `prefers-color-scheme`)

## Before publishing

- Support email is currently set to `antonklasson97@gmail.com` in
  `index.html`, `privacy.html` and `terms.html`. Update if this changes.
- Canonical URLs in `index.html` and `privacy.html` are set to
  `https://klassebrasse.github.io/sudoku-support/`.

## Enabling GitHub Pages

1. Push this repository to GitHub (branch: `master`).
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select branch `master` and folder `/ (root)`, then save.
5. GitHub will publish the site at:

   ```
   https://klassebrasse.github.io/sudoku-support/
   ```

## URLs for App Store Connect

- **Support URL:** `https://klassebrasse.github.io/sudoku-support/`
- **Privacy Policy URL:** `https://klassebrasse.github.io/sudoku-support/privacy.html`
