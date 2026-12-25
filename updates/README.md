# intRadio — aktualizacje Android

Najnowsza wersja: [intRadio 1.7](intRadio_1.7.apk).

Wersja 1.7: trzykrotnie wyższy, przewijany panel RDS, pełny tekst w osobnym oknie, odczyt dodatkowych pól ICY, nagłówków stacji i tekstowych metadanych ID3. Dostępność informacji zależy od nadawcy.

Wersja 1.6: pełny ekran odtwarzacza (ikona narożników lub menu Opcje), powrót bez zatrzymywania radia, usunięcie przełącznika ukrytej zakładki Świat.

Przycisk **Update** w aplikacji (od wersji 1.5) sprawdza ten katalog w publicznym repozytorium i wykrywa nowsze wersje APK.

## Publikowanie nowej wersji

1. Zbuduj APK z tym samym identyfikatorem pakietu (`pl.mojeradio.app`) i tym samym kluczem podpisującym co dotychczasowe wersje.
2. Zwiększ `versionCode` oraz `versionName`, np. do 9 oraz 1.8.
3. Umieść nowy plik w katalogu `updates`, np. `intRadio_1.8.apk`, na domyślnej gałęzi repozytorium.
4. W aplikacji wybierz **Update**. Po pobraniu zweryfikowanego APK potwierdź aktualizację w instalatorze systemu Android. Przy pierwszej instalacji może być wymagane zezwolenie na instalację aplikacji z tego źródła.

Nie publikuj klucza podpisującego, haseł ani plików projektu zawierających te dane.

Wersje 1.1–1.7 są zarchiwizowane w tym katalogu. Pierwszą wersję znajdziesz w [archiwum](../archive/Moje_Radio_1.0.apk).
