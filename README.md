# Hi, I'm Sangwoo Park — Creator of DopaBrain

Building **[DopaBrain](https://dopabrain.com/?utm_source=github&utm_medium=profile&utm_campaign=gh_profile_220)** — a suite of **220 free, zero-backend behavioral psychology, emotional clarity, and impulse-cooldown micro-labs** engineered in pure Vanilla JS across **12 languages** (`EN / KO / ZH / JA / ES / PT / DE / FR / RU / HI / ID / TR`).

## Why Zero-Backend?
Self-reflection, stress, burnout, relationship attachment, and high-arousal impulse checks shouldn't require creating an account or uploading private answers to a database.
Every DopaBrain lab computes locally in your browser and exports a **1080×1920 PNG summary card** via local HTML5 Canvas (`canvas.toDataURL`).

## Flagship Hubs
- **[DopaBrain Portal](https://dopabrain.com/?utm_source=github&utm_medium=profile&utm_campaign=gh_profile_220)** — Main interactive discovery hub
- **[220 Behavioral Psychology & Wellness Labs](https://dopabrain.com/portal/tools/wellness-lab.html?utm_source=github&utm_medium=profile&utm_campaign=gh_profile_220)** — Unified interactive lab directory (`102.4 KB` core + 11 lazy locale bundles)
- **[37 Impulse Cooldown Locks (`?mood=impulse`)](https://dopabrain.com/portal/tools/wellness-lab.html?mood=impulse&utm_source=github&utm_medium=profile&utm_campaign=gh_profile_220)** — 90s–15m SVG circuit-breakers for Crypto FOMO, Ghosting/No-Contact urges, Doomscrolling, and Late-Night Impulse Spend

## Popular Standalone Apps
| Lab / App | Focus | Live Link |
|---|---|---|
| **Stress Check** | Acute vs chronic stress profile | [dopabrain.com/stress-check/](https://dopabrain.com/stress-check/?utm_source=github&utm_medium=profile&utm_campaign=gh_profile_220) |
| **HSP Test** | Sensory processing sensitivity | [dopabrain.com/hsp-test/](https://dopabrain.com/hsp-test/?utm_source=github&utm_medium=profile&utm_campaign=gh_profile_220) |
| **Future Self** | Temporal discounting & 2027 goals | [dopabrain.com/future-self/](https://dopabrain.com/future-self/?utm_source=github&utm_medium=profile&utm_campaign=gh_profile_220) |
| **Burnout Test** | Occupational exhaustion index | [dopabrain.com/burnout-test/](https://dopabrain.com/burnout-test/?utm_source=github&utm_medium=profile&utm_campaign=gh_profile_220) |
| **Attachment Style** | Relationship & boundary dynamics | [dopabrain.com/attachment-style/](https://dopabrain.com/attachment-style/?utm_source=github&utm_medium=profile&utm_campaign=gh_profile_220) |
| **IQ Test** | Pattern & spatial reasoning | [dopabrain.com/iq-test/](https://dopabrain.com/iq-test/?utm_source=github&utm_medium=profile&utm_campaign=gh_profile_220) |
| **2048 AI Coach** | Real-time strategy coach | [dopabrain.com/puzzle-2048/coach.html](https://dopabrain.com/puzzle-2048/coach.html?utm_source=github&utm_medium=profile&utm_campaign=gh_profile_220) |
| **Color Blindness** | Quick color-vision screening | [dopabrain.com/color-blindness/](https://dopabrain.com/color-blindness/?utm_source=github&utm_medium=profile&utm_campaign=gh_profile_220) |
| **White Noise** | Ambient focus & sleep mixer | [dopabrain.com/white-noise/](https://dopabrain.com/white-noise/?utm_source=github&utm_medium=profile&utm_campaign=gh_profile_220) |

## Open-Source Libraries (MIT)
- **[`vanilla-calm-pacer`](https://github.com/swp1234/vanilla-calm-pacer)** ([Live Demo](https://dopabrain.com/vanilla-calm-pacer/)) — Zero-dependency 12-language 60s Physiological Sigh breathing pacer in Vanilla JS (accessible SVG ring, `prefers-reduced-motion`)
- **[`vanilla-story-card-canvas`](https://github.com/swp1234/vanilla-story-card-canvas)** ([Live Demo](https://dopabrain.com/vanilla-story-card-canvas/)) — Zero-dependency 1080×1920 HTML5 Canvas Story Card generator with CJK/Latin/RTL line wrapping
- **[`svg-impulse-cooldown`](https://github.com/swp1234/svg-impulse-cooldown)** ([Live Demo](https://dopabrain.com/svg-impulse-cooldown/)) — Zero-dependency 12-language accessible SVG countdown friction lock (90s–15m)
- **[`vanilla-i18n-zero`](https://github.com/swp1234/vanilla-i18n-zero)** ([Live Demo](https://dopabrain.com/vanilla-i18n-zero/)) — ~2 KB `?lang=`-first static site i18n runtime with XSS-safe DOM updates
- **[`vanilla-web-audio-noise`](https://github.com/swp1234/vanilla-web-audio-noise)** ([Live Demo](https://dopabrain.com/vanilla-web-audio-noise/)) — Deterministic zero-dependency Web Audio API white, pink & brown noise buffer generator
- **[`vanilla-sw-guard`](https://github.com/swp1234/vanilla-sw-guard)** ([Live Demo](https://dopabrain.com/vanilla-sw-guard/)) — AdSense & analytics-safe Service Worker fetch/cache guard (`GET`, same-origin, `ok`, `basic`)
- **[`vanilla-reading-toc`](https://github.com/swp1234/vanilla-reading-toc)** ([Live Demo](https://dopabrain.com/vanilla-reading-toc/)) — Zero-dependency sticky reading progress bar & XSS-safe (`textContent`-only) collapsible H2 Table of Contents
- **[`vanilla-local-bookmarks`](https://github.com/swp1234/vanilla-local-bookmarks)** ([Live Demo](https://dopabrain.com/vanilla-local-bookmarks/)) — Zero-dependency `localStorage` saved-items bookmark manager with `/` search focus shortcut & `aria-live` status announcements
- **[`vanilla-share-copy-toast`](https://github.com/swp1234/vanilla-share-copy-toast)** ([Live Demo](https://dopabrain.com/vanilla-share-copy-toast/)) — Zero-dependency Web Share API + Clipboard fallback helper with accessible `aria-live="polite"` toast feedback
- **[`vanilla-kbd-search-filter`](https://github.com/swp1234/vanilla-kbd-search-filter)** ([Live Demo](https://dopabrain.com/vanilla-kbd-search-filter/)) — Zero-dependency instant search + category chip filter with `/` shortcut, `Escape` clear & `aria-live` announcements
- **[`cf-pages-clean-url-audit`](https://github.com/swp1234/cf-pages-clean-url-audit)** ([Live Demo](https://dopabrain.com/cf-pages-clean-url-audit/)) — Zero-dependency static-build auditor catching `.html` canonical/sitemap/link mismatches & soft-404 risks for Cloudflare Pages Pretty URLs
- **[`vanilla-hreflang-audit`](https://github.com/swp1234/vanilla-hreflang-audit)** ([Live Demo](https://dopabrain.com/vanilla-hreflang-audit/)) — Zero-dependency multi-locale HTML auditor catching `hreflang` links pointing to `noindex`/404 targets, missing `x-default`, and broken reciprocity
- **[`vanilla-color-jnd`](https://github.com/swp1234/vanilla-color-jnd)** ([Live Demo](https://dopabrain.com/vanilla-color-jnd/)) — Zero-dependency perceptual Just-Noticeable-Difference (JND) hue grid & 25-step staircase engine
- **[`vanilla-focus-timer`](https://github.com/swp1234/vanilla-focus-timer)** ([Live Demo](https://dopabrain.com/vanilla-focus-timer/)) — Zero-dependency wall-clock drift-compensated Focus & Digital Detox timer with `Page Visibility` resync and streak persistence
- **[`vanilla-ad-bounce-guard`](https://github.com/swp1234/vanilla-ad-bounce-guard)** ([Live Demo](https://dopabrain.com/vanilla-ad-bounce-guard/)) — Zero-dependency client-side AdSense guard blocking localhost (`127.0.0.1`), headless/WebDriver bots, and 0-second direct-bounce dilution

## Engineering Highlights
- **Bundle Discipline & Scale:** Split a `526.8 KB` monolith down **-81% to `102.4 KB`** with dynamic per-locale JSON lazy loading (`220/220` 1080×1920 Story Cards, `220/220` native 6-language `EN/KO/ZH/JA/DE/FR` interactive UX + 164/220 Labs upgraded to native 8-language including `ES/PT`, `14/14` MIT OSS Live Demos)
- **Technical GEO Coverage:** `49/49` active standalone web apps equipped with RSS autodiscovery and Schema.org `Organization.sameAs` authority anchors + `47/47` AdSense preconnect + curated bilingual blogs & RSS feeds
- **Zero-Backend Privacy:** 100% browser-local execution, local Canvas PNG Story Cards, offline PWA support
- **Impulse Guardrails:** 37 curated SVG `90s–15m` cooldown locks engineered to slow impulsive clicks
