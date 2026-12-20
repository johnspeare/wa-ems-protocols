# WA Protocols

Unofficial, non-sanctioned reference app for the Washington State 2024 BLS/ILS Protocol Guidance (EMR, EMT, AEMT). For reference only — not a substitute for training, medical direction, or clinical judgment.

Offline-first PWA of the Washington State 2024 BLS/ILS Protocol Guidance (EMR, EMT, AEMT).

Source document: https://doh.wa.gov/sites/default/files/2024-08/530-281-BLS-ILSProtocolGuidance.pdf (Washington State DOH 2024 BLS/ILS Protocol Guidance).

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

## Change log

Genesis: 2026-06-19 — Initial commit: offline-first PWA of the WA BLS/ILS 2024 protocols (index.html, manifest.json, sw.js, icon).

- 2026-12-05 — Pediatric: renamed reference card to "Pediatric facts and vital signs," added Rule of 60, Fontanelle, and sick-kid indicators plus a Reference tab, and linked pediatric protocols to the vitals reference (index.html)

- 2026-12-20 — Reference: added Glasgow Coma Scale (GCS) reference card (Eye/Verbal/Motor scoring table, documentation, severity classes) and linked every body-text "GCS" mention in Universal Patient Care, Sepsis, General Trauma, Crush Injury, Facial/Head Trauma, and TBI to the new card (index.html)

> Note: keep this public change log updated for each major addition or change to `index.html`.
