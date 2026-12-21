# Labelled website

A plain static site: four HTML pages, one stylesheet, one self-hosted font. No JavaScript, no cookies,
no analytics and no third-party requests, which is what the privacy policy promises.

| File | Purpose |
|---|---|
| `index.html` | Home: what the app does, free vs Plus, privacy, questions |
| `support.html` | Troubleshooting and contact. Use as the App Store **Support URL** |
| `privacy.html` | Privacy policy. Use as the App Store **Privacy Policy URL** and in `AppConfig.privacyPolicyURL` |
| `404.html` | Not-found page (uses `<base href="/">`, so serve the site from the domain root) |
| `styles.css` | All styles, light and dark |
| `fonts/` | Archivo variable font (SIL Open Font License, see `OFL.txt`) |
| `images/` | App icon in several sizes, `og-image.png` for link previews, and `screens/` (app screenshots) |

Hosted at `https://labelled.marktiddy.co.uk/`. If the domain changes, update the canonical and `og:` URLs in each
page, `robots.txt` and `sitemap.xml`.

## Design

Soft, rounded and calm: a lightly tinted page, white cards, rounded green panels, and pill-shaped navigation and
buttons. The one bold element is the hero, where a real "Nutrition information" label for the app (accounts 0,
adverts 0, subscriptions 0) overlaps the Today screen. Archivo's condensed weights carry the headings.
Light and dark themes follow the visitor's system setting (`prefers-color-scheme`).

Radii: 32px for panels and the footer, 24px for cards and the label, 16px for questions, and pills for buttons and nav.

## Accessibility (WCAG 2.2 AA)

Re-checked on 21 Dec 2026 after the redesign, with axe-core 4 (WCAG 2.0/2.1/2.2 A and AA plus best practice) on every page, light and dark,
at 1280 px and 320 px: **no violations**. Also checked by hand: keyboard order, visible focus, skip link, FAQ open/close
from the keyboard, and reflow at 320 px with no sideways scrolling.

What's built in:
- Landmarks (`header`, `nav`, `main`, `footer`), a skip link, one `h1` per page, headings in order
- Text contrast: at least 5.1:1 everywhere (most pairs above 10:1), in both themes
- 3 px focus outlines in the text colour; the header isn't sticky, so focus is never hidden behind it (2.4.11)
- No sideways scrolling at 320 px (1.4.10): the Free vs Plus table narrows instead of scrolling
- Links and controls at least 24 × 24 px (2.5.8); nav links 44 px tall
- Real tables with captions and `scope`, and "Yes"/"No" in words, so meaning never depends on colour
- Native `<details>` for the questions: no script needed
- Help in the same place on every page: support link and email in the footer (3.2.6)
- `forced-colors` (Windows High Contrast) and `prefers-reduced-motion` respected; text resizes in `rem`

Automated tools can't check everything. Before launch, try the site once with VoiceOver (Cmd-F5 on a Mac, or
triple-click the side button on iPhone) and at 200% zoom.

## Screenshots

`images/screens/` holds the website copies that `scripts/frame_screenshots.py` writes in the FoodLog repo
(`AppStore/screenshots/web/`). To refresh them, re-run that script and copy the files over. The file names are
referenced in `index.html` (each has a 420 px and an 840 px version, except the watch, which is 420 px only).
Each image has alt text describing what's on screen: update it if a screenshot changes.

## Before launch

- [ ] When the app is live, replace the "Coming soon to the App Store" box in `index.html` with Apple's official
      "Download on the App Store" badge (Apple's App Store marketing tools) linking to the app's page. Give the badge
      `alt="Download on the App Store"`.
- [ ] Put the support and privacy URLs into App Store Connect and `AppConfig.privacyPolicyURL`.
- [ ] Re-check the privacy policy if the app ever adds analytics, crash reporting, accounts or a server.

## Hosting

Any static host works (GitHub Pages, Netlify, Cloudflare Pages, or your existing web host). Upload the contents of
this folder to the domain root and make sure `404.html` is used for missing pages.
