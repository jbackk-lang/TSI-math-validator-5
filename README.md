# TSI Math Validator 5

**Wydanie aplikacji: 1.3 · wspólny runtime TSI: 1.4 · 13 listopada 2026 · Windows x64**

TSI Math Validator to lokalny warsztat matematyczny dla uczniów, studentów i nauczycieli. Można w nim rozwiązać zadanie, obejrzeć wykres lub rysunek i sprawdzić własne kroki. Asystent TSI pomaga odczytać dane, uzupełnić brakującą informację i wyjaśnić obliczenie.

## Co jest w środku

| Dział | Do czego służy |
|---|---|
| Równania i funkcje | Rozwiązuj równania, rysuj wykresy i analizuj własności funkcji. |
| Zadania tekstowe | Przejdź od danych i niewiadomych do modelu matematycznego. |
| Geometria | Zacznij od trójkątów i przejdź do kątów, obwodów, pól i brył. |
| Jednostki i matryca | Przeliczaj jednostki, obliczaj koszty i rabaty oraz rozpisuj kolejność działań. |
| Akademickie | Obliczaj całki, wykonuj działania na macierzach, pracuj z logiką i sprawdzaj przekształcenia. |
| Słownik | Wyszukuj terminy matematyczne po polsku i angielsku oraz przeglądaj przykłady. |

Interfejs PL/EN oferuje 15 poziomów widoku, od podstawówki po studia. Nauczyciel może zarządzać zadaniami, materiałami i kontami uczniów oraz przeglądać postępy. Opcjonalny tryb klasy działa w sieci szkolnej po konfiguracji administratora. [Instrukcja serwera klasy](docs/SIEC_SZKOLNA.md)

## Demo i pełne wydanie

| Wydanie | Gdzie w zestawie 1.3 | Rozmiar | Jak zacząć |
|---|---|---:|---|
| Demo | `Demo/Walidator` | ok. 3 KB | Pobierz [START.html](https://raw.githubusercontent.com/jbackk-lang/TSI-math-validator-5/main/demo/1.3/START.html) i otwórz w przeglądarce. Wypróbujesz równanie kwadratowe i obliczenie ceny po rabacie. |
| Pełne | `Pełne/Walidator` | ok. 4,57 GB (4,25 GiB) | Skopiuj cały folder na dysk lokalny, najlepiej SSD, i uruchom `START.bat`. |

Rozmiary dotyczą plików w folderach wydania 1.3. Pełna paczka zawiera Pythona i modele. Panel otwiera się w przeglądarce na stronie **Start**. Kliknij figurę, aby przejść do działu. Po zakończeniu pracy serwer można zatrzymać przez `ZATRZYMAJ.bat`.

## Sprzęt i środowisko

- **System:** Windows x64. Do panelu wystarczy aktualna przeglądarka z JavaScriptem.
- **Procesor:** uruchomienie sprawdzono na Intel Core i5-3470T. Podstawowe obliczenia i sprawdzony dialog działają na CPU.
- **RAM i dysk:** jako praktyczny punkt wyjścia przyjmij **8 GB RAM**, SSD i **co najmniej 6 GB wolnego miejsca**. To zalecenie z zapasem na dane użytkownika. Formalnego minimum RAM ani wydajności przy obciążeniu całej klasy jeszcze nie zmierzono.
- **Internet:** podstawowe obliczenia i lokalny panel działają na komputerze użytkownika. Wyszukiwanie online i zewnętrzne usługi AI wymagają połączenia.

## Co zmieniło się w 1.3

- Nowa strona Start z powitaniem i figurami prowadzącymi do działów.
- Uporządkowany panel geometrii i podpowiedzi dopasowane do zakupów oraz rabatów w dziale Jednostki.
- TSI zachowuje długości boków w rozmowie o polu trójkąta, dopytuje o kąt i korzysta z odpowiedzi w kolejnym kroku. W pełnej paczce sprawdzono przez serwer panelu przypadek 7 cm, 9 cm i 30°, z wynikiem **15,75 cm²**.

## Dostępność

Aktualne demo 1.3 można pobrać jako pojedynczy plik HTML. Zapisz go i otwórz w przeglądarce. [Pobierz demo 1.3](https://raw.githubusercontent.com/jbackk-lang/TSI-math-validator-5/main/demo/1.3/START.html)

Pełna wersja 1.3 jest dostępna w lokalnym zestawie.

[Archiwalny opis i wcześniejsze wydania](docs/README-wydania-do-2026-11-04.md)

## Kod źródłowy — Math Validator i TSI 1.4

Repozytorium udostępnia pełny pakiet źródłowy `math-validator` oraz wspólny snapshot źródeł TSI 1.4 przez submoduł `tsi_runtime`. To kod modułu, a nie wyłącznie dokumentacja, przykłady ani demo.

- **Kod walidatora:** `tsi_runtime/TSI_lokalna/app/code/math_validator/` — m.in. parser, pipeline walidacji, filtry, obsługa jednostek i macierzy, CLI, opcjonalne API HTTP, przykłady, testy i konfiguracja pakietu.
- **Wspólny runtime TSI:** m.in. `tsi_runtime/TSI_lokalna/tsi_general/`, `tsi_runtime/TSI_lokalna/tsi_native/` oraz `tsi_runtime/TSI_lokalna/app/tsi_shared/`.
- **Wersja źródeł:** submoduł jest przypięty do wydania `tsi-1.4-2026-12-29`, commit `272b5e9e492367b4851afb4c8be8b8070b74e6c9`. MUZ korzysta z tego samego snapshotu.

### Pobranie pełnych źródeł

Klonuj repozytorium razem z submodułem:

```bash
git clone --recurse-submodules https://github.com/jbackk-lang/TSI-math-validator-5.git
```

Jeżeli repozytorium zostało już sklonowane bez submodułów:

```bash
git submodule update --init --recursive
```

Szczegóły struktury i integracji: [TSI_INTEGRATION_1_4.md](TSI_INTEGRATION_1_4.md).

**Uwaga:** dostępność kodu źródłowego nie oznacza jeszcze potwierdzenia pełnego uruchomienia całej aplikacji na każdym komputerze. Informacje o zakresie testów i ograniczeniach integracji znajdują się w dokumencie integracyjnym. Licencje komponentów zewnętrznych i zależności pozostają odrębne — zobacz `THIRD_PARTY_NOTICES.md`.
