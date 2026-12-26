# intRadio — aktualizacje Android

Najnowsza wersja: [intRadio 2.7](intRadio_2.7.apk).

Wersja 2.7: Opcje → Kolory aplikacji. Cztery motywy: Jasny, Ciemny (dotychczasowy), Motyw urządzenia i Granatowy. Zapamiętanie wyboru, zmiana kolorystyki odtwarzacza, listy i equalizera oraz okien dialogowych. Pełny ekran zachowuje dopasowanie do logo stacji.

Wersja 2.6: integracja Android Auto z katalogiem polskich stacji, ulubionymi, własnymi stacjami, ostatnią stacją, wyszukiwaniem oraz sterowaniem i metadanymi wspólnej sesji odtwarzania. W przypadku instalacji spoza Google Play może być konieczne włączenie nieznanych źródeł w ustawieniach deweloperskich Android Auto. Wymaga sprawdzenia na rzeczywistym samochodzie.

Wersja 2.5: po odłączeniu wyjścia Bluetooth podczas słuchania radio wstrzymuje się i oczekuje maksymalnie 30 min na ponowne połączenie z tym samym urządzeniem. Wznawianie jest domyślnie aktywne, można je wyłączyć w Opcjach; ręczne zatrzymanie anuluje oczekiwanie. Android 13+ sprawdza trasę audio przed wznowieniem. Ponowne połączenie ze stacją może odtworzyć reklamę początkową.

Wersja 2.4: własny korektor DSP (10 pasm ±12 dB), 8 presetów, Preamp, Bass Boost, Loudness dostosowany do głośności, płynne zmiany i ograniczanie przesterowania, do 32 nazwanych profili. Migracja poprzedniej krzywej 5-pasmowej. DSP działa w torze MP3/AAC ADTS; w trybie zgodności pozostaje Equalizer systemowy i nie działają dodatkowe efekty programowe.

Wersja 2.3: nowy własny programowy Surround (DSP) dla bezpośrednich strumieni stereo MP3 i AAC ADTS, przetwarzany przed wyjściem audio. Płynna regulacja 0–100%, wygładzanie zmian i ochrona przed przesterowaniem. Nie wymaga systemowego Virtualizera. Źródła mono pozostają mono; pozostałe formaty automatycznie korzystają z odtwarzacza zgodności.

Wersja 2.2: aktualizacja krok po kroku. Po wybraniu Update aplikacja pobiera najbliższą nowszą dostępną wersję; po instalacji otwarcie aplikacji automatycznie wznawia sprawdzanie aż do najnowszej wersji. Android wymaga potwierdzania instalacji. Weryfikacja podpisu pozostaje aktywna.

Wersja 2.1: automatyczne dopasowanie pełnoekranowego odtwarzacza do palety logo stacji (tło, tekst, RDS, przyciski, ikony, głośność); wyświetlanie logo, zachowanie kontrastu, automatyczny powrót do klasycznego motywu przy braku logo oraz po wyjściu z pełnego ekranu. Poprawiono odczyt logotypów z katalogu.

Wersja 2.0: Opcje → Bluetooth – samochód. Własne mapowanie pól tytułu, wykonawcy i albumu, podgląd danych, ustawienia domyślne i opcjonalne logo stacji (jeśli dostępne w katalogu) lub ikona intRadio. Zmiany stosowane w bieżącej sesji multimedialnej. Zakres wyświetlania zależy od samochodu.

Wersja 1.9: sterowanie przez Bluetooth (przyciski multimedialne na kierownicy), poprzednia/następna stacja z listy Ulubione, także w tle. Przyciski w powiadomieniu, nazwa stacji i dostępne metadane utworu przekazywane w sesji multimedialnej Androida. Kompatybilność zależy od samochodu.

Wersja 1.8: panel RDS na pełnym ekranie wypełnia dostępne miejsce; odfiltrowuje identyfikatory reklam i techniczne dane transmisji. Po wykryciu metadanych reklamy odczyt pozostaje na tym samym połączeniu, aby zaczekać na właściwe informacje audycji. Może zwiększać zużycie danych.

Wersja 1.7: trzykrotnie wyższy, przewijany panel RDS, pełny tekst w osobnym oknie, odczyt dodatkowych pól ICY, nagłówków stacji i tekstowych metadanych ID3. Dostępność informacji zależy od nadawcy.

Wersja 1.6: pełny ekran odtwarzacza (ikona narożników lub menu Opcje), powrót bez zatrzymywania radia, usunięcie przełącznika ukrytej zakładki Świat.

Przycisk **Update** w aplikacji (od wersji 1.5) sprawdza ten katalog w publicznym repozytorium i wykrywa nowsze wersje APK.

## Publikowanie nowej wersji

1. Zbuduj APK z tym samym identyfikatorem pakietu (`pl.mojeradio.app`) i tym samym kluczem podpisującym co dotychczasowe wersje.
2. Zwiększ `versionCode` oraz `versionName`, np. do 19 oraz 2.8.
3. Umieść nowy plik w katalogu `updates`, np. `intRadio_2.8.apk`, na domyślnej gałęzi repozytorium.
4. W aplikacji wybierz **Update**. Po pobraniu zweryfikowanego APK potwierdź aktualizację w instalatorze systemu Android. Przy pierwszej instalacji może być wymagane zezwolenie na instalację aplikacji z tego źródła.

Nie publikuj klucza podpisującego, haseł ani plików projektu zawierających te dane.

Wersje 1.1–2.7 są zarchiwizowane w tym katalogu. Pierwszą wersję znajdziesz w [archiwum](../archive/Moje_Radio_1.0.apk).
