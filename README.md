# ZML_2026_KWZ · Komunikacja w zmianie · materiały uczestnika

Paczka do publikacji na GitHub Pages: `https://zmianolog.github.io/ZML_2026_KWZ/`.
Są w niej tylko pliki dla uczestników i ekran prowadzącej. Prezentacja, program i pliki robocze tu nie trafiają.

## Pliki

| Plik | Dla kogo | Do czego |
|---|---|---|
| `index.html` | uczestnicy | lista: icebreaker i zadania Z01–Z04 |
| `icebreaker.html` | uczestnicy i prowadząca | `#u` telefon, `#p` ekran prowadzącej (QR, licznik, NASTĘPNE, link do Teams), `#instrukcja` instrukcja |
| `ustawienia.js` | Marcin | adres bazy dla trybu na żywo (pusty = tryb bez połączenia) |
| `prowadzaca.html` | prowadząca | ekran na rzutnik: duża informacja o zadaniu, duży QR, przycisk „Kopiuj link do Teams” |
| `ZML_2026_KWZ_Z01…Z04_*.html` | uczestnicy | zadania. Nazwy są takie same jak w kodach QR w prezentacji v3 i nie wolno ich zmieniać. |

## Adresy dla prowadzącej
- Ekran zadań: `https://zmianolog.github.io/ZML_2026_KWZ/prowadzaca.html` (zakładki Icebreaker, Z01–Z04; strzałki ← →)
- Icebreaker: `https://zmianolog.github.io/ZML_2026_KWZ/icebreaker.html#p`
- Instrukcja icebreakera: `https://zmianolog.github.io/ZML_2026_KWZ/icebreaker.html#instrukcja`

## Publikacja (Marcin)
1. W repozytorium `zmianolog/ZML_2026_KWZ` wgraj zawartość tego folderu do katalogu głównego gałęzi `main` (Add file → Upload files).
2. Otwórz Settings → Pages. W polu Source wybierz „Deploy from a branch”, potem gałąź `main` i folder `/ (root)`. Zapisz.
3. Po 1–2 minutach otwórz `https://zmianolog.github.io/ZML_2026_KWZ/` na telefonie i sprawdź listę zadań.
4. Tryb na żywo icebreakera: po założeniu bazy wpisz jej adres w `ustawienia.js` w cudzysłowie i zatwierdź zmianę. Nic więcej nie trzeba zmieniać.

## Co zmieniło się wobec wersji z audytu
- Z01–Z04: waga z około 500 KB do 254 KB (usunięta nieużywana biblioteka postaci i dwie grubości czcionki), przycisk „Sprawdź wyniki” znika po sprawdzeniu, czytelny wynik procentowy, forma neutralna w Z01 („mam przeanalizowane dane”), `noindex`.
- `index.html`: dodana karta icebreakera, `noindex`.
- Nowe pliki: `icebreaker.html` (v4), `ustawienia.js`, `prowadzaca.html`.

## Prywatność
- Wszystkie strony mają `noindex`, więc wyszukiwarki ich nie indeksują. Strona jest jednak publiczna dla każdego, kto zna adres. Na darmowym koncie repozytorium też jest publiczne.
- Zadania Z01–Z04 nic nie wysyłają: odpowiedzi zostają w telefonie.
- Icebreaker w trybie na żywo wysyła imię i odpowiedzi do Firebase (region UE). Dane kasuje przycisk „Zakończ i usuń dane tej sesji”.
