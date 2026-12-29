# TSI Math Validator 5

**Wersja aplikacji 1.3 · Windows x64**

TSI Math Validator to lokalny warsztat matematyczny dla uczniów, studentów i nauczycieli. Można w nim rozwiązywać zadania, oglądać wykresy i rysunki oraz sprawdzać kolejne kroki. Asystent TSI pomaga odczytać dane, uzupełnić brakujące informacje i wyjaśnić obliczenia.

## Co jest w środku

| Dział | Zastosowanie |
|---|---|
| Równania i funkcje | Rozwiązywanie równań, wykresy i analiza własności funkcji. |
| Zadania tekstowe | Przejście od danych i niewiadomych do modelu matematycznego. |
| Geometria | Trójkąty, kąty, obwody, pola i bryły. |
| Jednostki i matryca | Przeliczanie jednostek, koszty, rabaty i kolejność działań. |
| Akademickie | Całki, macierze, logika i sprawdzanie przekształceń. |
| Słownik | Terminy matematyczne po polsku i angielsku oraz przykłady. |

Interfejs PL/EN oferuje 15 poziomów widoku — od szkoły podstawowej po studia. Funkcje nauczycielskie obejmują zarządzanie zadaniami, materiałami i kontami uczniów oraz przegląd postępów. Opcjonalny tryb klasy działa w sieci szkolnej po konfiguracji administratora: [instrukcja serwera klasy](docs/SIEC_SZKOLNA.md).

## Demo

[Pobierz START.html](https://raw.githubusercontent.com/jbackk-lang/TSI-math-validator-5/main/demo/1.3/START.html) i otwórz w przeglądarce. Demo pozwala wypróbować równanie kwadratowe i obliczenie ceny po rabacie.

## Pełna paczka — 29 grudnia 2026

Przygotowano pełne archiwum katalogu źródłowego `Pełne/Walidator`. Jest to kompletna paczka katalogu, a nie demo HTML ani wyłącznie kod aplikacji.

| Element | Wartość |
|---|---:|
| Pliki w archiwum | 39 466 |
| Rozmiar po rozpakowaniu | ok. 4,25 GB |
| Rozmiar ZIP | ok. 1,758 GB |
| SHA-256 ZIP | `E66B707696A4D23D7307744260819C3295C3B29F2F425079A171FDD5B88529E4` |

Paczka zachowuje zawartość katalogu źródłowego, w tym środowisko Python, biblioteki, cache, dane, modele/wagi oraz zagnieżdżone katalogi `.git`. Nie jest to odchudzona dystrybucja instalacyjna. Ze względu na kompletny charakter archiwum może zawierać składniki podlegające odrębnym licencjom.

**Docelowy adres wydania (link będzie aktywny po publikacji zasobów):** [TSI Math Validator 5 — GitHub Releases](https://github.com/jbackk-lang/TSI-math-validator-5/releases/tag/tsi-math-validator-5-full-2026-12-29)

Po utworzeniu wydania zostaną do niego dołączone:
- `TSI-math-validator-5-PELNE.zip` — pełne archiwum;
- `TSI-math-validator-5-MANIFEST.csv` — spis plików i metadane;
- `TSI-math-validator-5-SHA256.txt` — suma kontrolna archiwum.

Po pobraniu sprawdź SHA-256 w PowerShell:

```powershell
Get-FileHash .\TSI-math-validator-5-PELNE.zip -Algorithm SHA256
```

Hash powinien być zgodny z wartością powyżej i z plikiem SHA-256. Manifest służy do kontroli zawartości archiwum. Zachowaj strukturę katalogów podczas rozpakowywania. Uruchamiaj aplikację zgodnie z plikami startowymi znajdującymi się w paczce; konkretne skrypty i sposób uruchomienia mogą zależeć od zestawu.

## Sprzęt i środowisko

- **System:** Windows x64; do panelu wystarczy aktualna przeglądarka z JavaScriptem.
- **Procesor:** uruchomienie sprawdzono na Intel Core i5-3470T. Podstawowe obliczenia i sprawdzony dialog działają na CPU.
- **RAM i dysk:** 8 GB RAM, SSD i co najmniej 6 GB wolnego miejsca to zalecenie orientacyjne z zapasem na dane użytkownika, a nie formalnie zmierzone minimum. Pełna paczka wymaga dodatkowego miejsca na pobranie i rozpakowanie.
- **Internet:** podstawowe obliczenia i lokalny panel działają na komputerze użytkownika; wyszukiwanie online i zewnętrzne usługi AI wymagają połączenia.

## Co zmieniło się w 1.3

- Nowa strona Start z powitaniem i figurami prowadzącymi do działów.
- Uporządkowany panel geometrii i podpowiedzi dopasowane do zakupów oraz rabatów w dziale Jednostki.
- TSI zachowuje długości boków w rozmowie o polu trójkąta, dopytuje o kąt i korzysta z odpowiedzi w kolejnym kroku. W pełnej paczce sprawdzono przez serwer panelu przypadek 7 cm, 9 cm i 30°, z wynikiem **15,75 cm²**.

[Archiwalny opis i wcześniejsze wydania](docs/README-wydania-do-2026-11-04.md)

**Uwaga dotycząca licencji:** prawa do oryginalnego kodu projektu i licencje komponentów zewnętrznych to odrębne kwestie. Biblioteki, narzędzia, modele, dane i inne składniki osób trzecich zachowują własne warunki licencyjne i wymagane informacje o autorach. Przed dalszą redystrybucją sprawdź odpowiednie licencje i notices.

## Kod źródłowy TSI 1.4

Wspólny runtime TSI 1.4 oraz kod pakietu `math-validator` są dostępne przez submoduł `tsi_runtime`, przypięty do wydania `tsi-1.4-2026-12-29`.

Aby pobrać również ten kod:

```bash
git clone --recurse-submodules https://github.com/jbackk-lang/TSI-math-validator-5.git
```

Pakiet walidatora znajduje się w `tsi_runtime/TSI_lokalna/app/code/math_validator/`. Szczegóły: [TSI_INTEGRATION_1_4.md](TSI_INTEGRATION_1_4.md).
