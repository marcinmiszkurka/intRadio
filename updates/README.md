# intRadio — aktualizacje Android

Najnowsza wersja: [intRadio 1.9](intRadio_1.9.apk).

Wersja 1.9: sterowanie przez Bluetooth (przyciski multimedialne na kierownicy), poprzednia/następna stacja z listy Ulubione, także w tle. Przyciski w powiadomieniu, nazwa stacji i dostępne metadane utworu przekazywane w sesji multimedialnej Androida. Kompatybilność zależy od samochodu.

Wersja 1.8: panel RDS na pełnym ekranie wypełnia dostępne miejsce; odfiltrowuje identyfikatory reklam i techniczne dane transmisji. Po wykryciu metadanych reklamy odczyt pozostaje na tym samym połączeniu, aby zaczekać na właściwe informacje audycji. Może zwiększać zużycie danych.

Wersja 1.7: trzykrotnie wyższy, przewijany panel RDS, pełny tekst w osobnym oknie, odczyt dodatkowych pól ICY, nagłówków stacji i tekstowych metadanych ID3. Dostępność informacji zależy od nadawcy.

Wersja 1.6: pełny ekran odtwarzacza (ikona narożników lub menu Opcje), powrót bez zatrzymywania radia, usunięcie przełącznika ukrytej zakładki Świat.

Przycisk **Update** w aplikacji (od wersji 1.5) sprawdza ten katalog w publicznym repozytorium i wykrywa nowsze wersje APK.

## Publikowanie nowej wersji

1. Zbuduj APK z tym samym identyfikatorem pakietu (`pl.mojeradio.app`) i tym samym kluczem podpisującym co dotychczasowe wersje.
2. Zwiększ `versionCode` oraz `versionName`, np. do 11 oraz 1.10.
3. Umieść nowy plik w katalogu `updates`, np. `intRadio_1.10.apk`, na domyślnej gałęzi repozytorium.
4. W aplikacji wybierz **Update**. Po pobraniu zweryfikowanego APK potwierdź aktualizację w instalatorze systemu Android. Przy pierwszej instalacji może być wymagane zezwolenie na instalację aplikacji z tego źródła.

Nie publikuj klucza podpisującego, haseł ani plików projektu zawierających te dane.

Wersje 1.1–1.9 są zarchiwizowane w tym katalogu. Pierwszą wersję znajdziesz w [archiwum](../archive/Moje_Radio_1.0.apk).
