# Menedżer Strzelca dla Androida

Aplikacja do zapisywania treningów i zawodów, prowadzenia magazynu amunicji oraz przeglądania wydatków i postępu PZSS. Po instalacji działa bez internetu i konta. Dane są zapisane w telefonie.

## Pobranie i instalacja

1. Pobierz [APK dla Androida](https://github.com/konradszpadzik-cloud/menedzer-strzelca-pobierz/releases/download/v1.0.0/Menedzer-Strzelca-1.0.0-Android-ARM64.apk). Wydanie jest przeznaczone dla urządzeń ARM64 z Androidem 7.0 lub nowszym. [Wydanie v1.0.0 i suma SHA-256](https://github.com/konradszpadzik-cloud/menedzer-strzelca-pobierz/releases/tag/v1.0.0)
2. Otwórz pobrany plik. Jeśli Android poprosi o zgodę na instalowanie aplikacji z przeglądarki lub menedżera plików, zezwól dla tego źródła. Po instalacji możesz cofnąć tę zgodę. [Pomoc Androida](https://support.google.com/android/answer/9457058?hl=pl)
3. Uruchom **Menedżer Strzelca**. Jeśli przenosisz wpisy z wersji QA, zapisz w niej kopię JSON i przywróć ją w nowym wydaniu. Przed aktualizacją warto również zapisać kopię.

## Pierwszy trening

1. W **Magazynie** wybierz **Dodaj pierwszy kaliber** lub **Dodaj kolejny kaliber**. Wybierz pozycję z listy albo wpisz własną nazwę. Do ewidencji zapasów wybierz **Moja amunicja**.
2. Zapisz posiadaną amunicję przez **Stan początkowy**, a nowe nabytki przez **Dodaj zakup**. Jeśli rzeczywista liczba sztuk różni się od stanu w aplikacji, użyj opcji **Dodaj korektę**.
3. Po dodaniu amunicji przejdź do **Więcej → Moja broń → Dodaj własną broń**. Zapisz nazwę egzemplarza, kategorię i przypisz odpowiednie kalibry z katalogu. Dzięki temu własne egzemplarze będą dostępne przy dodawaniu startu.
4. Na **Pulpicie** naciśnij **Dodaj start**. Wybierz **Trening**, kategorię i kaliber, podaj liczbę strzałów i zaznacz **Własna** lub **Klubowa**. Dla własnej broni możesz wybrać zapisany **Egzemplarz broni**. Zapisz start. Start z własnej broni zmniejsza zapisany zapas. Start z klubowej broni pojawia się w historii i statystykach bez zmiany zapasu.

## Zawody i statystyki

- **Zawody** dodajesz tak samo jak trening. Jeśli czekasz na wynik, zostaw status **Do uzupełnienia** i wróć do wpisu przez filtr na ekranie **Starty**. Gdy zapisujesz sam udział, możesz wybrać **Nie śledzę wyniku**.
- **Więcej → Konkurencje** pokazuje wbudowane pozycje i pozwala dodać własne.
- **Pulpit** pokazuje podsumowanie roku, postęp PZSS, stan amunicji i ostatnie starty. **Więcej → Statystyki** pokazuje szczegółowe zestawienia.
- **Więcej → Sezony** pozwala zamknąć rozliczony rok i przenieść dodatnie stany do kolejnego. Możesz też ponownie otworzyć sezon.

## Kopia danych

W **Więcej → Kopie i eksport** wybierz **Zapisz kopię JSON** i wskaż folder. Zachowaj plik, jeśli zmieniasz telefon lub planujesz odinstalować aplikację. **Wybierz kopię do przywrócenia** pokazuje podsumowanie pliku, a **Przywróć kopię** zastępuje obecne dane. Jeśli chcesz je zachować, najpierw zapisz osobną kopię. Pliki CSV służą do przeglądania i analizy w arkuszu. Do przywracania użyj JSON.

## Zgłaszanie uwag

Podaj model telefonu, wersję Androida, wersję aplikacji i kroki, po których pojawia się problem. Do zrzutu ekranu dołącz tylko potrzebne informacje. Kopię JSON zachowaj dla siebie.
