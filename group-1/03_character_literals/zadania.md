# Zadania — literały w C++

Pięć ćwiczeń o własnych literałach. Pełna treść, wskazówki i komórka uruchamiająca testy są w notebooku
obok teorii, której ćwiczenie dotyczy.

| # | Ćwiczenie | Treść | Plik do edycji |
|--:|-----------|-------|----------------|
| 1 | Odległości: `5_m`, `2_km` | [02. Literały definiowane przez użytkownika](materialy/02_udl/02_udl.ipynb) | [`distance_literals.h`](materialy/02_udl/ex1_distance/src/distance_literals.h) |
| 2 | Kąty: `45.5_deg`, `0.5_rad` | [02. Literały definiowane przez użytkownika](materialy/02_udl/02_udl.ipynb) | [`angle_literals.h`](materialy/02_udl/ex2_angle/src/angle_literals.h), [testy](materialy/02_udl/ex2_angle/tests/test_angle_literals.cpp) |
| 3 | Prędkość: `Distance` / `std::chrono::duration`, `36_kmh` | [02. Literały definiowane przez użytkownika](materialy/02_udl/02_udl.ipynb) | [`speed.h`](materialy/02_udl/ex3_speed/src/speed.h) |
| 4 | Kolory sprawdzane podczas kompilacji: `"#ff8800"_rgb` | [03. Literały w czasie kompilacji](materialy/03_compile_time/03_compile_time.ipynb) | [`color_literal.h`](materialy/03_compile_time/ex4_color/src/color_literal.h), [testy](materialy/03_compile_time/ex4_color/tests/test_color_literal.cpp) |
| 5 | Czas trwania: `"1h30m"_dur` | [03. Literały w czasie kompilacji](materialy/03_compile_time/03_compile_time.ipynb) | [`duration_literal.h`](materialy/03_compile_time/ex5_duration/src/duration_literal.h), [testy](materialy/03_compile_time/ex5_duration/tests/test_duration_literal.cpp) |

## Jak pracować

1. Przygotuj środowisko według [README](README.md) i uruchom test z [`_start.ipynb`](materialy/_start.ipynb).
2. W pliku do edycji zastąp fragmenty `TODO` implementacją. W ćwiczeniach 2, 4 i 5 treść każe też odkomentować
   część testów.
3. Zapisz plik i uruchom komórkę z testami. Ćwiczenie jest gotowe, gdy przechodzą wszystkie.

Bez Jupytera, np. ćwiczenie 1:

```bash
cd materialy/02_udl/ex1_distance
cmake -S . -B build && cmake --build build --parallel && ctest --test-dir build --output-on-failure
```
