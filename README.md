# ZML_2026_KWZ · Komunikacja w zmianie · materiały uczestnika

Strona: `https://zmianolog.github.io/ZML_2026_KWZ/`.
Są tu tylko pliki, które otwierają telefony uczestników, oraz ekran icebreakera, który prezentacja wyświetla na slajdach 4 i 5. Prezentacja, program i pliki robocze tu nie trafiają.

## Pliki

| Plik | Dla kogo | Do czego |
|---|---|---|
| `index.html` | uczestnicy | lista: icebreaker i zadania Z01–Z04 (jeden QR i jeden link w prezentacji) |
| `icebreaker.html` | uczestnicy i prezentacja | `#u` telefon, `#p` ekran prowadzącej (wyświetlany w prezentacji na slajdach 4 i 5), `#instrukcja` instrukcja |
| `ustawienia.js` | Marcin | adres bazy Firebase dla trybu na żywo (pusty = tryb bez połączenia) |
| `ZML_2026_KWZ_Z01…Z04_*.html` | uczestnicy | zadania. Nazw nie wolno zmieniać. |

## Prowadząca
Prowadząca pracuje tylko z plikiem prezentacji. Slajd 4 to dołączanie (kod QR i lista osób), slajd 5 to ekran prowadzącej: pytanie, wyniki, NASTĘPNE. Na slajdzie 5 strzałka, spacja albo pilot przechodzą przez pytania, podsumowanie i pomost, a potem prezentacja idzie dalej. Przycisk „Pomiń icebreaker →” przechodzi dalej od razu.

Przycisk „Wyczyść” (kosz) na ekranie icebreakera usuwa odpowiedzi bieżącej sesji. Sesje starsze niż 12 godzin usuwają się same przy starcie nowej.

## Icebreaker na telefonie
- Po własnej odpowiedzi uczestnik widzi pasek wyników grupy (A granat, B miód) z imionami.
- Po każdej odpowiedzi telefon pokazuje krótką animację nagrody (10 wariantów, losowo, bez powtórzeń). Przy ograniczonym ruchu w ustawieniach telefonu pokazuje się samo słowo pochwały.
- Imię ma najwyżej 12 znaków.

## Firebase
Projekt `zml-icebreaker`, region europe-west1, plan Spark. Reguły są w pliku `firebase_reguly.json` w folderze `3_Firebase_opcjonalnie` na pulpicie Marcina (węzły `aktywna`, `starty`, `sesje`).

## Prywatność
- Wszystkie strony mają `noindex`, więc wyszukiwarki ich nie indeksują. Strona jest jednak publiczna dla każdego, kto zna adres.
- Zadania Z01–Z04 nic nie wysyłają: odpowiedzi zostają w telefonie.
- Icebreaker w trybie na żywo wysyła imię i odpowiedzi do Firebase (region UE). Dane usuwa kosz „Wyczyść”, a sesje starsze niż 12 godzin usuwają się same.
