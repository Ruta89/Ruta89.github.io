# Architektura — Antygravity Czasomierz

**Antygravity Czasomierz** to aplikacja webowa PWA (Progressive Web App) w języku polskim, przeznaczona na stanowiska produkcyjne do obliczania parametrów technologicznych zawiesi wężowych (*SF 7 / PES 132 000 dtex* oraz dobór gurtów wg *IP/P3/01-24*), prowadzenia podwójnego timera normatywnego oraz rejestrowania dziennika zleceń.

---

## 1. Przegląd stosu technologicznego

- **Architektura bez kroku budowania (Zero-Build)**: czysty HTML5 (`index.html`), CSS3 (`style.css`) oraz waniliowy JavaScript ES6+ (`js/*.js`) — brak bundlera, transpilera i `package.json`.
- **Zależności zewnętrzne**: lokalnie hostowane (vendored) biblioteki Firebase Compat SDK (`vendor/firebase-app-compat.js`, `vendor/firebase-firestore-compat.js`) zapewniające działanie offline.
- **Hosting i backend**: Firebase Hosting (`newarek-7889e` w `.firebaserc`, `public: "."` w `firebase.json`) oraz Cloud Firestore (kolekcja `zawiesia_history`).
- **Offline / PWA**: Service Worker (`sw.js`) ze strategią *Stale-While-Revalidate* oraz manifest (`manifest.json`).

---

## 2. Struktura katalogów i plików

```text
.
├── index.html                  # Główny dokument HTML5, 3 zakładki (tabpanel) oraz natywne <dialog>
├── style.css                   # System designu, zmienne CSS light/dark, style responsywne i wydruku
├── manifest.json               # Konfiguracja PWA (ikony, tryb standalone, kolory)
├── sw.js                       # Service Worker (cache 'antygravity-czasomierz-v3', SWR)
├── firebase.json               # Konfiguracja Firebase Hosting (CSP, Cache-Control) i Firestore
├── firestore.rules             # Reguły bezpieczeństwa i walidacji schematu dla zawiesia_history
├── .firebaserc                 # Domyślny projekt Firebase (newarek-7889e)
├── vendor/                     # Lokalne kopie Firebase SDK Compat (app + firestore)
├── icons/                      # Ikony PWA (SVG, ICO, PNG, maskable, apple-touch-icon)
└── js/
    ├── theme-init.js           # Synchroniczna inicjalizacja motywu w <head> (zgodna z CSP)
    ├── config.js               # RutaApp.Config — stałe, TONNAGE_DB, klucze storage, ikony SVG
    ├── ui.js                   # RutaApp.UI — toasty (Popover API), dialogi, walidacja ARIA, formatowanie
    ├── storage.js              # RutaApp.Storage — warstwa danych Firestore + localStorage
    ├── calculator.js           # RutaApp.Calculator — obliczenia technologiczne i interpolacja liniowa
    ├── audio.js                # RutaApp.Audio — synteza dźwięku Web Audio API, powiadomienia, Wake Lock
    ├── timer.js                # RutaApp.Timer — fabryka silników odliczania createProductionTimer
    ├── history.js              # RutaApp.History — KPI zmiany, lista historii, edycja, druk, CSV/JSON
    └── app.js                  # Punkt startowy (DOMContentLoaded), wiązanie zdarzeń i skrótów
```

---

## 3. Architektura modułów JavaScript (`window.RutaApp`)

Moduły korzystają ze wzorca **IIFE + współdzielona przestrzeń nazw `window.RutaApp`** w trybie `'use strict';`. Skrypty są ładowane w `index.html` z atrybutem `defer` w ścisłej kolejności zależności:

```mermaid
flowchart LR
    Vendor["vendor/firebase-*-compat.js"] --> Config["js/config.js (RutaApp.Config)"]
    Config --> UI["js/ui.js (RutaApp.UI)"]
    UI --> Storage["js/storage.js (RutaApp.Storage)"]
    Config --> Calculator["js/calculator.js (RutaApp.Calculator)"]
    UI --> Calculator
    Config --> Audio["js/audio.js (RutaApp.Audio)"]
    UI --> Timer["js/timer.js (RutaApp.Timer)"]
    Audio --> Timer
    Storage --> History["js/history.js (RutaApp.History)"]
    Calculator --> History
    UI --> History
    Timer --> App["js/app.js"]
    History --> App
```

### Odpowiedzialność poszczególnych modułów

1. **`js/theme-init.js`**: Wykonywany synchronicznie w `<head>` przed pierwszym renderem; odczytuje `localStorage['color-scheme']` i ustawia `<meta name="color-scheme">` oraz `<meta name="theme-color">`, zapobiegając migotaniu motywu (FOUC) bez użycia skryptów inline.
2. **`js/config.js` (`RutaApp.Config`)**: Przechowuje `APP_TITLE`, `DAILY_NORM_MINUTES = 450`, `FIREBASE_CONFIG`, tabelę technologiczną `TONNAGE_DB` (`0.5 t` – `300.0 t`), kolory wg EN 1492-2 (`TONNAGE_COLORS`, `getTonnageColorInfo`), klucze `STORAGE_KEYS` oraz definicje ścieżek SVG (`ICON_PATHS`).
3. **`js/ui.js` (`RutaApp.UI`)**:
   - Powiadomienia toast oparte na natywnym **Popover API** (`#toast-container` z `popover="manual"`) oraz ogłoszeniach dla czytników ekranu (`#toast-announcer` / `document.ariaNotify`).
   - Obsługa natywnych okien `<dialog>` (`confirmAction`, `closeTopLayer`, fallbacki).
   - Walidacja formularzy zsynchronizowana z atrybutami ARIA (`#validation-announcer`), pomocniki parsowania liczb dziesiętnych (`parseDecimal`) i formatowania czasu.
4. **`js/storage.js` (`RutaApp.Storage`)**:
   - Synchronizacja dwuwarstwowa: `localStorage` (`LOCAL_HISTORY_MAX_ITEMS = 500`) + Cloud Firestore (`zawiesia_history`).
   - Paginacja starszych wpisów (`RECENT_WINDOW_DAYS = 90`, `OLDER_PAGE_SIZE = 200`).
   - Sanityzacja danych wejściowych (`sanitizeEntry`) i operacje wsadowe (`FIRESTORE_BATCH_LIMIT = 500`) przy imporcie JSON oraz czyszczeniu historii.
5. **`js/calculator.js` (`RutaApp.Calculator`)**:
   - `computeOrderMetrics()` wylicza obwód (`UL = 2 * L1`), nastawę licznika (`E_RS`) i wagę przez interpolację liniową między punktami `cnt1/cnt2` oraz `wgt1/wgt2` z `TONNAGE_DB`, dobór przędzy (`66 000` / `132 000 dtex`), zużycie przędzy (`E_ges`), liczbę zwojów, szacowaną wymianę szpul oraz parametry gurtu i rękawa.
6. **`js/audio.js` (`RutaApp.Audio`)**:
   - Generuje sygnały ostrzegawcze i alarm przekroczenia czasu w 100% offline za pomocą oscylatora Web Audio API (`AudioContext`).
   - Automatyczne odblokowanie zawieszonego `AudioContext` przy pierwszym geście użytkownika, obsługa Web Notifications oraz Screen Wake Lock z rejestrem właścicieli (`activeWakeOwners`).
7. **`js/timer.js` (`RutaApp.Timer`)**:
   - Fabryka `createProductionTimer(options)` współdzielona przez **Główny Timer** (zakładka `#sec-calculator`) oraz **Prosty Timer** (zakładka `#sec-simple-timer`).
   - Obsługuje pierścień postępu SVG, progi ostrzegawcze (`120 s`, `60 s`, `30 s`) odporne na uśpienie karty, tryb nadgodzin, korekty czasu i trwałe wyciszenie alarmu.
8. **`js/history.js` (`RutaApp.History`)**:
   - Oblicza KPI zmiany dziennej względem normy `450 min`, renderuje listę wpisów (budowaną bezpiecznie przez DOM API bez `innerHTML`), obsługuje modal edycji (`#edit-modal`), raport do druku oraz eksport/import (CSV z ochroną przed CSV Formula Injection oraz JSON).
9. **`js/app.js`**:
   - Inicjalizuje aplikację po `DOMContentLoaded`, zarządza przełączaniem zakładek (`#tab-calc`, `#tab-simple-timer`, `#tab-hist`), motywem, jednostką czasu, trackerem wymiany szpul, instalacją PWA / aktualizacją Service Workera oraz skrótami klawiszowymi.

---

## 4. Model danych i bezpieczeństwo

### Kolekcja Firestore `zawiesia_history`
- **ID dokumentu**: numeryczny znacznik czasu (`^[0-9]{1,20}$`), równy `string(data.id)`.
- **Pola wymagane**: `id` (niezmienne), `type` (`'order' | 'simple'`, niezmienne), `dayStr`, `timeStr`, `startTimeStr`, `percentage`, `ton`, `l1`, `pieces`, `time`, `actualTime`, `weight`.
- **Pola opcjonalne**: `note` (maks. 120 znaków), `spoolExchanges` (liczba `0..1000`).
- Reguły w `firestore.rules` wymuszają ścisłą białą listę pól (`hasOnlyAllowedFields`) oraz zakresy wartości dla operacji `create` i `update`. Dostęp halowy w `canAccessShopFloor()` jest obecnie otwarty dla tabletów bez logowania (`isAuthenticated() || true`), z przygotowaną ścieżką migracji na `request.auth != null`.

### Polityka CSP (`firebase.json`)
- `script-src 'self'` — całkowity zakaz skryptów inline i zewnętrznego JS.
- `style-src 'self' 'unsafe-inline' https://fonts.googleapis.com`, `font-src 'self' https://fonts.gstatic.com`.
- `connect-src 'self' https://*.googleapis.com https://*.firebaseio.com wss://*.firebaseio.com`.
- `object-src 'none'`, `base-uri 'none'`, `frame-ancestors 'none'`.
