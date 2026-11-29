# Roadmap — Antygravity Czasomierz

Plan rozwoju aplikacji na podstawie obecnego stanu kodu oraz komentarzy technicznych w repozytorium.

---

## Planowane

- [ ] **Wibracje ostrzegawcze i alarmowe (`Vibration API`)**:
  - Dodanie w `js/audio.js` sekwencji `navigator.vibrate()` zsynchronizowanych z progami ostrzegawczymi i alarmem końcowym (z osobnym przełącznikiem lub powiązane z wyciszeniem), aby poprawić odbiór powiadomień na głośnej hali produkcyjnej.

---

## Krótkoterminowe (Priorytet wysoki)

- [ ] **Uwierzytelnianie na tabletach produkcyjnych (Firebase Auth)**:
  - Włączenie Firebase Anonymous Auth lub kont operatorów w konsoli Firebase.
  - Usunięcie warunku tymczasowego `|| true` w funkcji `canAccessShopFloor()` w `firestore.rules` (przejście na `request.auth != null`).
- [ ] **Automatyczne testy jednostkowe i E2E (bez naruszania architektury zero-build)**:
  - Testy jednostkowe dla logiki obliczeniowej (`RutaApp.Calculator.computeOrderMetrics`) oraz sanityzacji rekordów (`sanitizeEntry` w `js/storage.js`).
  - Weryfikacja spójności między `TONNAGE_DB` (`js/config.js`) a kartami technologicznymi.
- [ ] **Rozszerzenie danych technologicznych w `TONNAGE_DB`**:
  - Uzupełnienie brakujących pól `windings`, `sleeve`, `yarn1`, `yarn2` dla tonaży spoza zakresu `12.0–40.0 t` (obecnie część tonaży posiada tylko `cnt1/cnt2`, `wgt1/wgt2` i `gurt`).

## Średnioterminowe

- [ ] **Rozbudowa raportowania i filtrowania dziennika (`js/history.js`)**:
  - Filtrowanie historii po zakresie dat, tonażu oraz typie wpisu (`order` vs `simple`).
  - Podsumowanie zużycia przędzy oraz liczby wymian szpul w raportach dziennych i wydruku.
- [ ] **Obsługa wielu zmian / stanowisk**:
  - Możliwość przypisania numeru maszyny lub zmiany (np. I / II / III zmiana) do wpisów w `zawiesia_history` (wymaga jednoczesnej aktualizacji `sanitizeEntry()` w `js/storage.js` oraz `isValidHistoryEntry()` w `firestore.rules`).
- [ ] **Ulepszenia ergonomii PWA na tabletach halowych**:
  - Konfigurowalne presety czasu w Prostym Timerze (`#simplePresetsBox`).
  - Opcjonalne wibracje (`navigator.vibrate`) uzupełniające sygnał dźwiękowy na głośnej hali produkcyjnej.

## Długoterminowe

- [ ] **Synchronizacja konfliktów offline**:
  - Lepsze oznaczanie i rozwiązywanie konfliktów przy równoległej pracy wielu urządzeń offline i ponownym połączeniu z Firestore.
- [ ] **Tryb audytu i kopie zapasowe**:
  - Automatyczne przypomnienia o eksporcie okresowym (JSON/CSV) oraz walidacja integralności importowanych archiwów względem bieżących reguł `firestore.rules`.
