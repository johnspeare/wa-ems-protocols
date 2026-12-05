# WA Protocols

Offline-first PWA of the Washington State 2024 BLS/ILS Protocol Guidance (EMR, EMT, AEMT).

Live site: https://johnspeare.github.io/wa-ems-protocols/

## Installing

Open **https://johnspeare.github.io/wa-ems-protocols/** in your browser, then follow the steps for your device:

| Platform | Browser | Steps |
|----------|---------|-------|
| iPhone / iPad | Safari | Tap the **Share** button (⬆ box with arrow) → scroll down → tap **Add to Home Screen** → tap **Add** |
| Android | Chrome | Tap the **⋮** menu (top right) → tap **Add to Home screen** → tap **Add** |
| Android | Firefox | Tap the **⋮** menu → tap **Install** |
| Mac / Windows | Chrome or Edge | Click the **install icon** (⊕) in the address bar → click **Install** |
| Mac / Windows | Firefox | No install prompt — bookmark the page; works offline as a regular tab |

> **Note:** The app works fully offline after the first visit. On iPhone and Android it opens fullscreen with no browser chrome, like a native app.

## About

Single-file PWA (`index.html` with embedded CSS/JS, no build step) plus `manifest.json`, `sw.js`, and one icon. Source protocol data is hand-converted from the WA DOH protocol PDF into a `PROTOCOLS` array of `{id, title, section, tags, body}` records with client-side search/filter and modal detail view via hash-based deep linking.
