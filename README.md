# Menedżer Strzelca dla Androida

Aplikacja do zapisywania treningów i zawodów, prowadzenia magazynu amunicji oraz przeglądania wydatków i postępu PZSS. Po instalacji działa bez internetu i konta. Dane są zapisane w telefonie.

## Pobranie i instalacja

1. Pobierz [APK 1.0.2 dla Androida](https://github.com/konradszpadzik-cloud/menedzer-strzelca-pobierz/releases/download/v1.0.2/Menedzer-Strzelca-1.0.2-Android-ARM64.apk). Wydanie jest przeznaczone dla urządzeń ARM64 z Androidem 7.0 lub nowszym. [Opis wydania i suma SHA-256](https://github.com/konradszpadzik-cloud/menedzer-strzelca-pobierz/releases/tag/v1.0.2)
2. Otwórz pobrany plik. Jeśli Android poprosi o zgodę na instalowanie aplikacji z tej przeglądarki lub menedżera plików, przejdź do wskazanego ustawienia i zezwól dla tego źródła. Po instalacji możesz cofnąć tę zgodę. [Pomoc Androida](https://support.google.com/android/answer/9457058?hl=pl)
3. Jeśli masz już publiczną wersję 1.0.0 lub wersję 1.0.1, zapisz kopię JSON, a następnie zainstaluj APK jako **aktualizację, bez odinstalowywania aplikacji**. Dane pozostaną w aplikacji. Jeśli przenosisz wpisy z osobnej wersji QA, zapisz w niej kopię JSON i przywróć ją w nowym wydaniu.

## Wybór dyscyplin i postęp PZSS

1. Na **Pulpicie** otwórz **Ustawienia PZSS** w karcie postępu albo przejdź do **Więcej → Ustawienia PZSS**. Sprawdź rok u góry ekranu.
2. Zaznacz dyscypliny, w których chcesz utrzymać licencję: **Pistolet**, **Karabin**, **Strzelba**. Możesz wybrać jedną, dwie lub wszystkie trzy.
3. Wybierz **Dyscyplinę główną**, czyli dyscyplinę z celem 4 startów. Każda pozostała zaznaczona dyscyplina otrzyma cel 2 startów. Przy jednej dyscyplinie cel wynosi 4; przy dwóch cele to 4 + 2; przy trzech 4 + 2 + 2.
4. Naciśnij **Zapisz ustawienia PZSS**. Na Pulpicie pojawią się tylko wybrane dyscypliny, ich liczniki i paski. Przykładowo `1/4` oznacza jeden zapisany start przy celu czterech.

Postęp zwiększają zapisane **Zawody** w wybranym roku, zgodnie z kategorią startu. Treningi go nie zwiększają. Zmiana ustawień nie usuwa ani nie zmienia wcześniejszych startów. Jeśli osiągniesz minimum w innym poprawnym układzie, np. 4 starty pistoletowe i 2 karabinowe zamiast odwrotnie, na Pulpicie pojawi się akcja **Ustaw jako główną: Pistolet**. Do jej użycia liczniki zachowują dotychczasowe cele.

Ustawienia dotyczą konkretnego roku. Kolejny sezon przejmuje ostatnie wcześniejsze ustawienia, dopóki nie zapiszesz dla niego własnych. Zamknięty sezon zachowuje ustawienia i wynik z chwili zamknięcia; aby je zmienić, najpierw otwórz sezon ponownie w **Więcej → Sezony**.

## Pierwszy trening

1. W **Magazynie** wybierz **Dodaj pierwszy kaliber** lub **Dodaj kolejny kaliber**. Wybierz pozycję z listy albo wpisz własną nazwę. Do ewidencji własnych zapasów wybierz przeznaczenie **Moja amunicja**.
2. Jeśli masz już amunicję, wpisz ją przez **Stan początkowy**. Nowe nabytki wpisuj przez **Dodaj zakup**. Ewentualną różnicę między stanem w telefonie a rzeczywistą liczbą sztuk wpisz jako korektę.
3. Po dodaniu amunicji przejdź do **Więcej → Moja broń → Dodaj własną broń**. Zapisz nazwę egzemplarza, jego kategorię i przypisz odpowiednie kalibry z katalogu. Dzięki temu własne egzemplarze będą dostępne do wyboru podczas dodawania startu.
4. Na **Pulpicie** naciśnij **Dodaj start**. Wybierz **Trening**, kategorię i kaliber, podaj liczbę strzałów i zaznacz **Własna** lub **Klubowa**. Dla własnej broni możesz wybrać zapisany **Egzemplarz broni**. Zapisz start. Start z własnej broni zmniejsza zapisany zapas. Start z klubowej broni pojawia się w historii i statystykach bez zmiany zapasu.

## Zawody i katalogi

- **Zawody** dodajesz tak samo jak trening. Jeśli czekasz na wynik, zostaw status **Do uzupełnienia**. Wrócisz do niego przez filtr na ekranie **Starty**. Status **Nie śledzę wyniku** przydaje się, gdy chcesz zapisać sam udział.
- **Więcej → Konkurencje** pokazuje wbudowane pozycje i pozwala dodać własne.
- **Pulpit** pokazuje podsumowanie wybranego roku, zawody wliczane do postępu PZSS, stan amunicji i ostatnie starty. **Więcej → Statystyki** pokazuje szczegółowe zestawienia.
- **Więcej → Sezony** pozwala zamknąć rozliczony rok i przenieść dodatnie stany do kolejnego. Do zamkniętego roku można wrócić przez ponowne otwarcie sezonu.

## Magazyn i ilustracje amunicji

- **Moja amunicja** pokazuje kalibry ze śledzeniem zapasu. Dotknij kalibru, aby otworzyć jego szczegóły, ustawić opcjonalną **Minimalną rezerwę** lub poprawić nazwę przez **Edytuj kaliber**. Poprawienie nazwy zachowuje powiązaną historię.
- **Pozostałe kalibry (N)** to domyślnie zwinięta lista ze wspólnym podpisem **Bez śledzenia stanu**. Dotknij nagłówka, aby rozwinąć listę, a potem nazwy kalibru, aby wejść w szczegóły. Przycisk **Śledź stan amunicji** przeniesie go do Mojej amunicji. Wyłączenie śledzenia przyciskiem **Nie śledź stanu** zachowuje wcześniejszą historię.
- Kaliber bez rozpoznanej ilustracji otrzymuje grafikę ogólną. W jego szczegółach, w sekcji **Ilustracja amunicji**, wybierz **Dodaj własną ilustrację**, wskaż obraz w galerii i dopasuj kadr. Własny obraz ma pierwszeństwo przed domyślnym.
- Możesz później użyć **Zmień ilustrację** albo **Przywróć ilustrację domyślną**. Aplikacja zachowuje własną małą kopię obrazu, więc nie zależy ona od oryginału w galerii. Przywrócenie ilustracji domyślnej nie zmienia danych kalibru ani jego historii.
- Przy zakupie i korekcie sprawdź **datę wpisu**: to ona wyznacza rok zapisu. Stan początkowy dotyczy roku wybranego w Magazynie.

## Kopia danych

W **Więcej → Kopie i eksport** wybierz **Zapisz kopię JSON** i wskaż folder. Zachowaj plik, jeśli zmieniasz telefon lub planujesz odinstalować aplikację. **Wybierz kopię do przywrócenia** pokazuje podsumowanie pliku, a **Przywróć kopię** zastępuje obecne dane. Jeśli chcesz je zachować, najpierw zapisz osobną kopię. Pliki CSV służą do przeglądania i analizy w arkuszu. Do przywracania użyj JSON.

Kopia JSON obejmuje również ustawienia PZSS i własne ilustracje amunicji. CSV ich nie przenosi. Przy zmianie telefonu najpierw zainstaluj aktualną wersję aplikacji na nowym urządzeniu, a potem przywróć kopię. Kopii utworzonej w 1.0.2 nie przywracaj w starszej wersji 1.0.0. Aplikacja nie synchronizuje danych między telefonami; zachowuj aktualną kopię także poza telefonem.

## Zgłaszanie uwag

Podaj model telefonu, wersję Androida, wersję aplikacji i krótką listę kroków, po których pojawia się problem. Wersję znajdziesz w **Więcej → O aplikacji**. Zrzut ekranu może pomóc po zasłonięciu prywatnych danych. Kopię JSON zachowaj dla siebie.
