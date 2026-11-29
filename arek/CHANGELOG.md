# Changelog — Antygravity Czasomierz

Wszystkie istotne zmiany w projekcie są dokumentowane w tym pliku na podstawie historii repozytorium.

---

## [Unreleased / v3_improved]

### Dodano / Zmieniono (2026-11)
- **Umiejętność projektowa i konwencje**: Dodano `.agents/skills/gemini-frontend-design/` oraz plik reguł `.agents/rules/architecture-and-conventions.md`.
- **Paginacja i praca offline z Firebase (`c93fe2f`)**:
  - Wdrożono paginację starszych wpisów historii w `js/storage.js` (`RECENT_WINDOW_DAYS = 90`, `OLDER_PAGE_SIZE = 200`).
  - Przeniesiono SDK Firebase (`firebase-app-compat.js`, `firebase-firestore-compat.js`) do katalogu lokalnego `vendor/` dla pełnej niezawodności offline i zgodności ze ścisłą polityką CSP (`script-src 'self'`).
- **Architektura modułowa i odświeżenie UI/UX (`14e2a03`, `c73b67d`, `f035777`, `266b36e`)**:
  - Rozdzielono logikę aplikacji na moduły w przestrzeni `window.RutaApp` (`config.js`, `ui.js`, `storage.js`, `calculator.js`, `audio.js`, `timer.js`, `history.js`, `app.js`) oraz wydzielono `js/theme-init.js`.
  - Zaktualizowano Service Worker (`sw.js`) do cache `antygravity-czasomierz-v3` ze strategią *Stale-While-Revalidate*.
  - Wdrożono system designu w `style.css` (`v3_improved`) z obsługą trybu jasnego o wysokim kontraście i trybu ciemnego (`light-dark()` + `localStorage['color-scheme']`), natywnymi `<dialog>` oraz powiadomieniami toast opartymi o Popover API.

### Wcześniejsze kamienie milowe (2026-06 – 2026-10)
- **Bezpieczeństwo i reguły Firestore (`f832ac0`)**: Dodano `firestore.rules` z walidacją schematu dokumentów `zawiesia_history` oraz zmodernizowano interfejs obu timerów.
- **Usprawnienia timera i wpisów prostych (`9394d4b`, `3b7d3c9`, `acffb12`)**: Dodano obsługę wpisów typu `'simple'` (Prosty Timer), trwałość stanu w `localStorage`, wskaźnik wydajności procentowej oraz ulepszone sygnały dźwiękowe Web Audio API.
- **Panel zmiany i wizualizacja tonażu (`10ec4ec`, `9cf478d`, `c6073d7`)**: Wprowadzono statystyki KPI zmiany dziennej (`DAILY_NORM_MINUTES = 450`), kolorowe oznaczenia tonażu wg EN 1492-2 oraz aktualizacje etykiet formularza produkcyjnego.
- **Obsługa alarmów i pierwsze iteracje (`14d5e20` – `19fd214`)**: Dopracowano obsługę alarmów, blokadę wygaszania ekranu (Wake Lock) oraz podstawowy kalkulator parametrów zawiesi.
