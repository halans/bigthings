# Big Things for iPhone — marketing site

A static, dependency-free site for the iOS app, published at
https://halans.github.io/bigthings/. No build step: open `index.html` in a browser, or host
the folder anywhere that serves static files (GitHub Pages, Cloudflare Pages, Netlify, or a
folder on bigthings.downunder.blue).

| File | What it is |
| --- | --- |
| `index.html` | Home page, with Open Graph tags and `MobileApplication` JSON-LD |
| `privacy.html` | The privacy policy the App Store asks for |
| `support.html` | The support page the App Store asks for |
| `styles.css` | Shared styles for all pages |
| `sitemap.xml` | The three pages, for search engines |
| `images/` | App icon, screenshots (`screens/`) and the social share image (`og-image.png`) |
| `fonts/` | Caprasimo and Inter |
| `tools/og-image.html` | Source for `images/og-image.png` |

It's self-contained so it can move to its own repo unchanged.

## Look

Colours, fonts and the outlined "sticker" style come from the app's `Theme.swift`
(which mirrors the web app), including the dark palette, chosen automatically by
`prefers-color-scheme`.

## Before publishing

- **App Store link.** The "Coming soon to the App Store" buttons in `index.html` point
  to `#download` and the web map. Once the app is live, replace them with the App Store
  URL and Apple's official "Download on the App Store" badge (see Apple's marketing
  guidelines), and update the Download section's text.
- **Support.** `support.html` is the support page; use its URL
  (https://halans.github.io/bigthings/support.html) as the App Store's Support URL, and
  `privacy.html` as the Privacy Policy URL. support@halans.dev is the contact address, and
  people can also open a ticket as a GitHub issue at
  https://github.com/halans/bigthings/issues.
- **SEO.** Canonical, Open Graph, JSON-LD and sitemap URLs assume
  https://halans.github.io/bigthings/. If the site moves, search and replace that URL in the
  HTML files and `sitemap.xml`. Submit `sitemap.xml` in Google Search Console (robots.txt
  isn't used: GitHub Pages project sites can't serve one at the host root). Once the app has
  an App Store ID, add `<meta name="apple-itunes-app" content="app-id=...">` to `index.html`
  for the Smart App Banner. After changing a page's share image or text, re-scrape it with
  Facebook's Sharing Debugger or LinkedIn's Post Inspector, which cache previews.
- **Numbers.** The stats and category counts (481 mapped, 300 with photos, 1,075 claimed
  nationally) are from the dataset of 2026-11-21. Update them when the dataset grows. The
  481 also appears in the meta descriptions, Open Graph text and JSON-LD in `index.html`,
  and in `tools/og-image.html`.
- **Privacy policy.** It describes the app as of 2026-11-24: no analytics, location only on
  request and on device, saved big things and the road trip on device, and road-trip
  directions requested from Apple Maps. Re-check it if the app ever adds networking,
  accounts or analytics, and update the "Last updated" date when you change it.
- **Photo.** `images/screens/detail.jpg` shows the Big Banana photo (Halans Photography,
  CC BY-SA 4.0) with two people in it.

## Screenshots

`images/screens/*.jpg` are simulator screenshots in light appearance. `map`, `list`,
`trip` and `detail` are from the iPhone 17 simulator (iOS 27.3), resized to 644×1400.
`duo-outer` (756×1100) and `duo-inner` (1600×1125) show the iPhone Duo's two displays. To
refresh one of the phone screenshots:

```
xcrun simctl io booted screenshot screen.png
sips -Z 1400 -s format jpeg -s formatOptions 82 screen.png --out images/screens/<name>.jpg
```

## Social share image

`images/og-image.png` (1200×630) is the preview shown when a page is shared. It is rendered
from `tools/og-image.html`, which uses the site's fonts, the app icon and
`images/screens/map.jpg`. Re-render it after changing the headline, the stats, the icon or
the map screenshot:

```
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars \
  --force-device-scale-factor=1 --window-size=1200,630 --allow-file-access-from-files \
  --screenshot=images/og-image.png file://$PWD/tools/og-image.html
```

## Fonts

`fonts/` holds the same files the app bundles: Caprasimo and Inter, both under the
SIL Open Font License 1.1 (https://openfontlicense.org), which allows using and
redistributing them with a site like this.
