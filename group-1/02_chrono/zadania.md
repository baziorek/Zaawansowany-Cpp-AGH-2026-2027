# Zadania — czas w C++: `std::chrono`

Pięć ćwiczeń opowiada jedną historię: piszemy fragmenty małego klienta zewnętrznego API. Każde da się zrobić
niezależnie od pozostałych. Pełna treść, wskazówki i komórka uruchamiająca testy są w notebooku obok teorii,
której ćwiczenie dotyczy.

| # | Ćwiczenie | Treść (na końcu notebooka) | Plik do edycji |
|--:|-----------|----------------------------|----------------|
| 1 | Rozliczanie wywołań API: konwersje i zaokrąglanie | [01. Odcinki czasu](materialy/01_durations/01_durations.ipynb) | [`usage.cpp`](materialy/01_durations/src/usage.cpp) |
| 2 | Timeouty i ponowienia klienta | [02. Zegary i punkty w czasie](materialy/02_clocks/02_clocks.ipynb) | [`client_timing.cpp`](materialy/02_clocks/src/client_timing.cpp) |
| 3 | Kiedy wygasa klucz API? Arytmetyka na datach | [03. Kalendarz](materialy/03_calendar/03_calendar.ipynb) | [`api_key.cpp`](materialy/03_calendar/src/api_key.cpp) |
| 4 | Cache odpowiedzi z TTL i sztuczny zegar | [04. Testowanie kodu zależnego od czasu](materialy/04_testing_time/04_testing_time.ipynb) | [`ttl_cache.h`](materialy/04_testing_time/cache/src/ttl_cache.h) |
| 5 | Ogranicznik liczby zapytań (token bucket) | [04. Testowanie kodu zależnego od czasu](materialy/04_testing_time/04_testing_time.ipynb) | [`rate_limiter.h`](materialy/04_testing_time/rate_limiter/src/rate_limiter.h) |

## Jak pracować

1. Przygotuj środowisko według [README](README.md) i uruchom test z [`_start.ipynb`](materialy/_start.ipynb).
2. W pliku do edycji zastąp każde `throw std::logic_error("TODO: …")` implementacją. Testów nie zmieniaj.
3. Zapisz plik i uruchom komórkę z testami. Ćwiczenie jest gotowe, gdy przechodzą wszystkie.

Bez Jupytera, np. ćwiczenie 1:

```bash
cd materialy/01_durations
cmake -S . -B build && cmake --build build --parallel && ctest --test-dir build --output-on-failure
```

Ćwiczenia 4 i 5 mają osobne projekty: `materialy/04_testing_time/cache` i `materialy/04_testing_time/rate_limiter`.
