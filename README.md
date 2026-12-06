# TuneNote website (GitHub Pages)

Static site for TuneNote, served by GitHub Pages from the `/docs` folder of `octofox1357/TuneNote`. Plain HTML and one stylesheet; no JavaScript, no external CDNs.

## URLs

| Language | `lang` | Home (marketing URL) | Privacy Policy | Support | Terms of Use |
|---|---|---|---|---|---|
| English | `en` | https://octofox1357.github.io/TuneNote/ | https://octofox1357.github.io/TuneNote/privacy.html | https://octofox1357.github.io/TuneNote/support.html | https://octofox1357.github.io/TuneNote/terms.html |
| Korean (한국어) | `ko` | https://octofox1357.github.io/TuneNote/ko/ | https://octofox1357.github.io/TuneNote/ko/privacy.html | https://octofox1357.github.io/TuneNote/ko/support.html | https://octofox1357.github.io/TuneNote/ko/terms.html |
| Simplified Chinese (简体中文) | `zh-Hans` | https://octofox1357.github.io/TuneNote/zh-Hans/ | https://octofox1357.github.io/TuneNote/zh-Hans/privacy.html | https://octofox1357.github.io/TuneNote/zh-Hans/support.html | https://octofox1357.github.io/TuneNote/zh-Hans/terms.html |
| Japanese (日本語) | `ja` | https://octofox1357.github.io/TuneNote/ja/ | https://octofox1357.github.io/TuneNote/ja/privacy.html | https://octofox1357.github.io/TuneNote/ja/support.html | https://octofox1357.github.io/TuneNote/ja/terms.html |
| Spanish (Español) | `es` | https://octofox1357.github.io/TuneNote/es/ | https://octofox1357.github.io/TuneNote/es/privacy.html | https://octofox1357.github.io/TuneNote/es/support.html | https://octofox1357.github.io/TuneNote/es/terms.html |
| German (Deutsch) | `de` | https://octofox1357.github.io/TuneNote/de/ | https://octofox1357.github.io/TuneNote/de/privacy.html | https://octofox1357.github.io/TuneNote/de/support.html | https://octofox1357.github.io/TuneNote/de/terms.html |
| French (Français) | `fr` | https://octofox1357.github.io/TuneNote/fr/ | https://octofox1357.github.io/TuneNote/fr/privacy.html | https://octofox1357.github.io/TuneNote/fr/support.html | https://octofox1357.github.io/TuneNote/fr/terms.html |
| Portuguese, Brazil (Português (Brasil)) | `pt-BR` | https://octofox1357.github.io/TuneNote/pt-BR/ | https://octofox1357.github.io/TuneNote/pt-BR/privacy.html | https://octofox1357.github.io/TuneNote/pt-BR/support.html | https://octofox1357.github.io/TuneNote/pt-BR/terms.html |

English pages live at the root of `/docs`; every other language is a subfolder with the same four files (`index.html`, `privacy.html`, `support.html`, `terms.html`) that load `../style.css`. Every page has a language switcher linking to the same page in all eight languages, plus `<link rel="alternate" hreflang>` tags.

The App Store metadata in `../metadata/` points to these URLs. App Store locales map to folders as follows: en-US → root, ko → `ko/`, zh-Hans → `zh-Hans/`, ja → `ja/`, es-ES and es-MX → `es/`, de-DE → `de/`, fr-FR → `fr/`, pt-BR → `pt-BR/`.

To add a language, create a new folder with the four pages and add the language to the switcher (`nav.langs`) and the `hreflang` links on every page.

## Enabling GitHub Pages

1. Push this folder to the `main` branch of `octofox1357/TuneNote`. The repository must be public, unless your GitHub plan allows Pages on private repositories.
2. On GitHub, open the repository's **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose branch **main** and folder **/docs**, then click **Save**.
5. Wait a minute or two, then open https://octofox1357.github.io/TuneNote/ to check that it loads.

All links are relative, so the site works under the `/TuneNote/` path.

## Before release

- Replace the email placeholder in `support.html`, `privacy.html` and `terms.html` in every language folder. It is highlighted on the page and always starts with `support@example.com`, followed by a localized "(replace before release)" note; find every copy with `grep -rn 'support@example.com' docs`.
- If the policy changes, update the effective date (currently 2026-12-06) on the privacy and terms pages in every language.
