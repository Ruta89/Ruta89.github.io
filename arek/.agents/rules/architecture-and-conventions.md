---
trigger: always_on
---

# Architecture and Conventions — Antygravity Czasomierz

## 1. Project Overview & Tech Stack
- **Application**: *Antygravity Czasomierz* — a Polish-language (`lang="pl"`) Progressive Web App (PWA) for calculating round-sling (*zawiesia wężowe*) production parameters, running dual production timers, and logging shift orders.
- **Zero-Build Static Architecture**: Plain HTML5 (`index.html`), CSS (`style.css`), and vanilla ES6+ JavaScript (`js/*.js`) with vendored Firebase Compat SDK (`vendor/firebase-app-compat.js`, `vendor/firebase-firestore-compat.js`). There is no bundler, transpiler, or `package.json`.
- **Hosting & Backend**: Firebase Hosting (`newarek-7889e` in `.firebaserc`, `public: "."` in `firebase.json`) and Cloud Firestore (`zawiesia_history` collection).

## 2. Content Security Policy (CSP) Constraints
`firebase.json` enforces a strict CSP (`script-src 'self'`, `object-src 'none'`, `base-uri 'none'`, `frame-ancestors 'none'`).
- **No inline scripts** (`<script>...</script>`) or inline event handlers (`onclick="..."`) in `index.html`.
- All scripts must be self-hosted (no external JS CDNs). Even pre-render theme initialization is an external synchronous script (`js/theme-init.js` in `<head>`).
- Only Google Fonts (`fonts.googleapis.com` / `fonts.gstatic.com`) and Firebase endpoints (`*.googleapis.com`, `*.firebaseio.com`) are allowlisted externally.

## 3. JavaScript Module Pattern & Load Order
All `js/*.js` files (except `js/theme-init.js`) use the **IIFE + global namespace `window.RutaApp`** pattern with `'use strict';` (do not introduce ES module `import`/`export` syntax without updating `<script>` tags and testing offline/SW behavior).

Scripts are loaded in `index.html` with `defer` in strict dependency order:
1. `vendor/firebase-app-compat.js`, `vendor/firebase-firestore-compat.js` — Vendored Firebase SDK.
2. `js/config.js` → `RutaApp.Config`: Constants (`APP_TITLE`, `DAILY_NORM_MINUTES = 450`, `FIREBASE_CONFIG`, `TONNAGE_DB`, `STORAGE_KEYS`, `ICON_PATHS`) and tonnage helpers.
3. `js/ui.js` → `RutaApp.UI`: Toasts (`popover="manual"`), `createSvgIcon`, `<dialog>` helpers & `confirmAction`, ARIA form validation, decimal parsing, time formatting.
4. `js/storage.js` → `RutaApp.Storage`: Cloud Firestore + `localStorage` persistence, `sanitizeEntry`, batch writes (`FIRESTORE_BATCH_LIMIT = 500`), pagination of older entries.
5. `js/calculator.js` → `RutaApp.Calculator`: Linear interpolation for counter (`E_RS`), unit/total weight, yarn consumption (`E_ges`), dtex, `UL = 2 * L1`, spool exchanges, and gurt/sleeve specs.
6. `js/audio.js` → `RutaApp.Audio`: Offline Web Audio API oscillator beeps/alarms, user-gesture `AudioContext` unlock, Web Notifications, and Screen Wake Lock with owner tracking.
7. `js/timer.js` → `RutaApp.Timer`: `createProductionTimer` factory shared by the main order timer and simple timer (SVG ring progress, 120s/60s/30s warnings, overtime, time adjustments).
8. `js/history.js` → `RutaApp.History`: Daily KPI stats, history list rendering, edit modal, print report, CSV/JSON export, and JSON import.
9. `js/app.js`: Entry point (`DOMContentLoaded`) wiring DOM elements, theme/unit toggles, tabs, timers, spool tracker, PWA install/SW updates, and keyboard shortcuts.

## 4. PWA & Caching Conventions (`sw.js`, `manifest.json`, `firebase.json`)
- `sw.js` implements **Stale-While-Revalidate** for same-origin `GET` requests, falling back to `./index.html` for navigation requests.
- `firebase.json` serves `*.js`, `*.css`, `*.json`, and `sw.js` with `Cache-Control: no-cache`, and images/icons with `max-age=31536000`.
- **When adding, renaming, or removing files**: Update `URLS_TO_CACHE` in `sw.js` (and bump `CACHE_NAME` when cache-busting is required) as well as `<script>` tags in `index.html`.

## 5. Data Model & Firestore Rules (`firestore.rules`, `js/storage.js`)
- **Collection**: `zawiesia_history`.
- **Document ID**: Numeric timestamp string matching `^[0-9]{1,20}$` and equal to `string(data.id)`.
- **Immutability & Schema**: `id` (`number > 0`) and `type` (`'order' | 'simple'`) are immutable after creation. All fields are strictly validated against `allowedFields` and `requiredFields` in `firestore.rules`, and sanitized client-side by `sanitizeEntry()` in `js/storage.js`.
- **Keep `js/storage.js` and `firestore.rules` in sync**: Any new or modified field on history entries must be reflected in both `sanitizeEntry()` and `isValidHistoryEntry()`.
- **Auth Note**: `canAccessShopFloor()` in `firestore.rules` currently allows unauthenticated tablet access (`isAuthenticated() || true`) with an explicit marker to switch to `request.auth != null` once Firebase Auth is enabled.

## 6. UI, Styling & Accessibility Conventions
- **Theming (`style.css`, `js/theme-init.js`)**: Supports high-contrast light and dark modes via `color-scheme: light dark`, `--*-light` / `--*-dark` CSS custom properties, `@media (prefers-color-scheme: dark)`, and `localStorage` key `'color-scheme'`.
- **Safe DOM Construction**: Construct dynamic DOM nodes with `document.createElement`, `textContent`, and `RutaApp.UI.createSvgIcon(ICON_PATHS.*)` instead of `innerHTML` interpolation.
- **Native Modals & Toasts**: Use `<dialog>` (e.g. `#confirm-dialog` via `RutaApp.UI.confirmAction`, never `window.confirm`) and `#toast-container` (`popover="manual"`) paired with ARIA live regions (`#toast-announcer`, `#validation-announcer`).
- **Language**: Keep all UI labels, validation messages, toast notifications, and code comments in **Polish**.
