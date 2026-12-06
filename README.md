# TuneNote website (GitHub Pages)

Static site for TuneNote, served by GitHub Pages from the `/docs` folder of `octofox1357/TuneNote`. Plain HTML and one stylesheet; no JavaScript, no external CDNs.

## URLs

| Page | English | Korean |
|---|---|---|
| Home (marketing URL) | https://octofox1357.github.io/TuneNote/ | https://octofox1357.github.io/TuneNote/ko/ |
| Privacy Policy | https://octofox1357.github.io/TuneNote/privacy.html | https://octofox1357.github.io/TuneNote/ko/privacy.html |
| Support | https://octofox1357.github.io/TuneNote/support.html | https://octofox1357.github.io/TuneNote/ko/support.html |
| Terms of Use | https://octofox1357.github.io/TuneNote/terms.html | https://octofox1357.github.io/TuneNote/ko/terms.html |

The App Store metadata in `../metadata/` points to these URLs.

## Enabling GitHub Pages

1. Push this folder to the `main` branch of `octofox1357/TuneNote`. The repository must be public, unless your GitHub plan allows Pages on private repositories.
2. On GitHub, open the repository's **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose branch **main** and folder **/docs**, then click **Save**.
5. Wait a minute or two, then open https://octofox1357.github.io/TuneNote/ to check that it loads.

All links are relative, so the site works under the `/TuneNote/` path.

## Before release

- Replace the email placeholder `support@example.com (replace before release)` in `support.html`, `privacy.html`, `terms.html` and the `ko/` versions of those pages.
- If the policy changes, update the effective date (currently 2026-12-06) on the privacy and terms pages.
