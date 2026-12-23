# Quiz — czas w C++: `std::chrono`

Każde pytanie ma dokładnie jedną poprawną odpowiedź. Programy kompilujemy jako C++20 (`-std=c++20`)
kompilatorem GCC albo Clang. Odpowiedź z wyjaśnieniem jest pod każdym pytaniem — rozwiń ją dopiero po
wybraniu swojej.

## Pytanie 1 (łatwe)

Co wypisze poniższy program?

<!-- nie-kompiluj -->
```cpp
#include <chrono>
#include <iostream>

int main() {
    using namespace std::chrono_literals;
    std::chrono::seconds s = 3500ms;
    std::cout << s.count() << '\n';
}
```

- **A)** `3`
- **B)** `4`
- **C)** Program się nie skompiluje.
- **D)** `0`

<details>
<summary>Odpowiedź</summary>

**C.** Konwersja `milliseconds` → `seconds` z licznikiem całkowitym może zgubić część wartości, więc nie jest
niejawna ([\[time.duration.cons\]/3](https://eel.is/c++draft/time.duration.cons#3)). Trzeba jawnie wybrać
zaokrąglenie: `duration_cast` (3), `floor` (3), `ceil` (4) albo `round` (4). A i B to wyniki, które dałyby
te funkcje.

Materiały: [01. Odcinki czasu](materialy/01_durations/01_durations.ipynb), sekcja „Konwersje: niejawne tylko wtedy, gdy są dokładne”.

</details>

## Pytanie 2 (średnie)

Co wypisze poniższy program?

```cpp
#include <chrono>
#include <iostream>

int main() {
    using namespace std::chrono;
    auto a = duration_cast<seconds>(-2700ms);
    auto b = floor<seconds>(-2700ms);
    std::cout << a.count() << ' ' << b.count() << '\n';
}
```

- **A)** `-2 -2`
- **B)** `-3 -3`
- **C)** `-2 -3`
- **D)** `-3 -2`

<details>
<summary>Odpowiedź</summary>

**C.** `duration_cast` obcina w stronę zera: −2,7 s → −2 s. `floor` zaokrągla w dół, w stronę −∞: −2,7 s → −3 s
([P0092R1](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0092r1.html#Introduction)).
Dla wartości dodatnich obie funkcje dają to samo — różnica pojawia się dopiero dla ujemnych.

Materiały: [01. Odcinki czasu](materialy/01_durations/01_durations.ipynb), sekcja „Zaokrąglanie: `duration_cast`, `floor`, `ceil`, `round`”.

</details>

## Pytanie 3 (średnie)

Co wypisze poniższy program?

<!-- nie-kompiluj -->
```cpp
#include <chrono>
#include <iostream>

int main() {
    using namespace std::chrono;
    year_month_day d = 2025y / May / 31d;
    auto next = d + days{1};
    std::cout << static_cast<unsigned>(next.day()) << '\n';
}
```

- **A)** `1`
- **B)** `32`
- **C)** Program się nie skompiluje.
- **D)** Program się skompiluje, ale rzuci wyjątek w czasie wykonania.

<details>
<summary>Odpowiedź</summary>

**C.** `year_month_day` obsługuje arytmetykę miesięcy i lat, ale nie dni: nie ma `operator+(year_month_day, days)`
([\[time.cal.ymd.overview\]](https://eel.is/c++draft/time.cal.ymd.overview#1)). Dni dodaje się przez `sys_days`:
`year_month_day next = sys_days{d} + days{1};` — wtedy wynik to 1 czerwca (odpowiedź A byłaby poprawna dla tej wersji).

Materiały: [03. Kalendarz](materialy/03_calendar/03_calendar.ipynb), sekcja „Dodawanie dni: tylko przez `sys_days`”.

</details>

## Pytanie 4 (trudne)

Co wypisze poniższy program?

```cpp
#include <chrono>
#include <cstdint>
#include <iostream>

int main() {
    using namespace std::chrono;
    duration<std::int32_t, std::milli> c = seconds{3'000'000};
    std::cout << c.count() << '\n';
}
```

- **A)** `3000000000`
- **B)** Program się nie skompiluje.
- **C)** `-1294967296`
- **D)** `2147483647`

<details>
<summary>Odpowiedź</summary>

**C.** Sekundy → milisekundy to konwersja „dokładna” (okres sekundy jest wielokrotnością milisekundy), więc
kompilator wykonuje ją niejawnie (B odpada) — sprawdza **jednostki**, nie zakres wartości
([\[time.duration.cons\]/3](https://eel.is/c++draft/time.duration.cons#3)). Wartość jest liczona zwykłym
`static_cast`, bez kontroli przepełnienia
([\[time.duration.cast\]/2](https://eel.is/c++draft/time.duration.cast#2)): 3 000 000 000 ms nie mieści się
w `int32_t` (maks. 2 147 483 647), a od C++20 konwersja do typu ze znakiem jest zdefiniowana jako reszta modulo 2³²,
czyli 3 000 000 000 − 4 294 967 296 = −1 294 967 296. A to wynik matematycznie poprawny, który nie mieści się
w typie; D to nasycenie, którego biblioteka nie robi.

Materiały: [01. Odcinki czasu](materialy/01_durations/01_durations.ipynb), sekcje „Konwersje: niejawne tylko wtedy, gdy są dokładne”
i „Przepełnienie i zbyt wąski licznik”.

</details>

## Pytanie 5 (dla bardziej zaawansowanych)

Nikt nie wywołuje `cv.notify_one()` ani `cv.notify_all()`. Co w praktyce zrobi ten program skompilowany
GCC albo Clangiem (z libstdc++ lub libc++)?

```cpp
#include <chrono>
#include <condition_variable>
#include <iostream>
#include <mutex>

int main() {
    std::mutex m;
    std::condition_variable cv;
    bool ready = false;

    std::unique_lock<std::mutex> lk(m);
    bool ok = cv.wait_for(lk, std::chrono::hours::max(), [&] { return ready; });
    std::cout << ok << '\n';
}
```

- **A)** Będzie czekał bez końca.
- **B)** Od razu wypisze `0`.
- **C)** Program się nie skompiluje.
- **D)** Rzuci wyjątek `std::overflow_error`.

<details>
<summary>Odpowiedź</summary>

**B.** Standard definiuje `wait_for(lock, d, pred)` jako
`wait_until(lock, steady_clock::now() + ceil<steady_clock::duration>(d), pred)`
([\[thread.condition.condvar\]/36](https://eel.is/c++draft/thread.condition.condvar#36),
[\[thread.condition.general\]/6](https://eel.is/c++draft/thread.condition.general#6)). Zamiana `hours::max()`
na nanosekundy i dodawanie do `now()` przepełnia licznik — formalnie to zachowanie niezdefiniowane, a w praktyce
termin wypada w przeszłości, więc `wait_for` od razu zwraca wynik predykatu, czyli `false`. Program się kompiluje (C),
a wyjątku nie ma (D).

Materiały: [02. Zegary i punkty w czasie](materialy/02_clocks/02_clocks.ipynb), sekcja „Timeouty i pułapka `max()`”.

</details>
