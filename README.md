# Sudoku PWA

Polska aplikacja Sudoku do uruchamiania jako PWA na iPhonie.

## Publikacja
1. Rozpakuj ZIP.
2. Wgraj `index.html`, `manifest.webmanifest`, `service-worker.js` i `icon.svg` do jednego katalogu na hostingu obsługującym HTTPS (np. GitHub Pages).
3. Otwórz adres aplikacji w Safari na iPhonie.
4. Wybierz Udostępnij → Dodaj do ekranu początkowego.

## Funkcje
- generator plansz dla 3 poziomów trudności,
- kontrola unikalności rozwiązania generowanej planszy,
- notatki, podpowiedź, cofanie, usuwanie i sprawdzanie,
- zegar, licznik błędów i automatyczny zapis postępu,
- cache offline przez Service Worker.

Postęp jest przechowywany lokalnie w pamięci przeglądarki danego urządzenia.
