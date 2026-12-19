# Ease IT

Static company website, built with HTML and [Pico CSS](https://picocss.com/) 2.1.1. No build step or JavaScript required.

## Publish

For GitHub Pages, select **Settings → Pages → Build and deployment → Source → GitHub Actions**. The workflow in `.github/workflows/pages.yml` publishes on pushes to `main`, or manually from the Actions tab. It stages `index.html`, `404.html`, `assets/`, `.well-known/`, and the `CNAME` file.

`.well-known/microsoft-identity-association.json` verifies easeit.cz as the publisher domain of a Microsoft Entra application. Keep it in sync with the app registration's application ID.

The site is live at https://www.easeit.cz. The custom domain is pinned by the `CNAME` file, which the workflow copies into the published artifact on every deploy; `easeit.cz` redirects to `www.easeit.cz`. The default GitHub URL, https://easeit-cz.github.io/easeit-site/, redirects to the custom domain.

For other static hosts, upload **only `index.html`, `404.html`, `assets/`, and `.well-known/`** to your static hosting directory. Do not publish the repository root, which contains local context and Git metadata. `index.html` uses relative asset URLs and still works under a subdirectory, but `404.html` references `/assets/...` from the root, because the host serves it for unknown paths at any depth. The `og:` and `canonical` tags likewise hardcode `https://www.easeit.cz/`, since both require absolute URLs.

Team bios summarize public LinkedIn information, and the portraits in `assets/team/` come from the same public profiles. Pico CSS is vendored in `assets/vendor/` with its MIT license. Local working context is indexed in `.context/README.md` and intentionally ignored by Git. Shared agent guidance is in `AGENTS.md`.

## Brand

Logo, colours and type follow the EaseIT Labs Brand Manual v1.2 (October 2026). `assets/brand-tokens.css`, the self-hosted fonts in `assets/fonts/` (Space Grotesk and Manrope, SIL OFL 1.1, licences alongside), the favicons, `og-image.png` and `vornik-logo-white.svg` are copies from the brand kit in the Vornik repository (`docs/marketing/brand/kit/`); change them there first, then copy. Fonts are served from this site, so no request goes to Google Fonts.
