# Integracja TSI 1.4 — Math Validator

Wspólny kod TSI jest podłączony jako submoduł `tsi_runtime`, przypięty do oficjalnego wydania `tsi-1.4-2026-12-29` (commit `272b5e9e492367b4851afb4c8be8b8070b74e6c9`). MUZ i Walidator wskazują ten sam commit, dzięki czemu współdzielą identyczny snapshot rdzenia TSI.

## Kod walidatora

Pełny pakiet `math-validator` z wydania TSI 1.4 znajduje się pod ścieżką:

`tsi_runtime/TSI_lokalna/app/code/math_validator/`

Pakiet obejmuje parser, pipeline walidacji, filtry, obsługę jednostek i macierzy, CLI, opcjonalne API HTTP, przykłady, testy, plik `pyproject.toml` i licencję MIT. To kod modułu walidatora, a nie tylko dokumentacja.

## Wspólny runtime TSI

Wspólne komponenty systemu znajdują się m.in. w:
- `tsi_runtime/TSI_lokalna/tsi_general/`
- `tsi_runtime/TSI_lokalna/tsi_native/`
- `tsi_runtime/TSI_lokalna/app/tsi_shared/`

Pobranie repozytorium wraz z runtime:

```bash
git clone --recurse-submodules https://github.com/jbackk-lang/TSI-math-validator-5.git
```

Dla istniejącego klonu:

```bash
git submodule update --init --recursive
```

## Zakres i kontrola

Submoduł wskazuje dokładnie ten sam commit TSI 1.4, który jest używany w repozytorium MUZ. Wspólny runtime jest utrzymywany w jednym źródle; repozytoria aplikacyjne nie mają niezależnych kopii rdzenia.

Pakiet `math-validator` ma własne testy, ale ich istnienie nie potwierdza pełnego uruchomienia całej aplikacji Walidatora na Windows. Pozostaje sprawdzenie ścieżek, zależności oraz połączenia nauczyciela/dialogu z runtime TSI w pełnej aplikacji. Nie uruchamiano treningu i nie zmieniano wag.

Licencja MIT pakietu znajduje się w `math-validator/LICENSE` wewnątrz źródłowego snapshotu.
