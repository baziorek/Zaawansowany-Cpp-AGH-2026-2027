# Quiz — literały w C++

Każde pytanie ma dokładnie jedną poprawną odpowiedź. Programy kompilujemy jako C++20 (`-std=c++20`)
kompilatorem GCC albo Clang. Odpowiedź z wyjaśnieniem jest pod każdym pytaniem — rozwiń ją dopiero po
wybraniu swojej.

## Pytanie 1 (łatwe)

Który literał daje napis o treści `C:\temp\new` (11 znaków, pojedyncze ukośniki odwrotne)?

- **A)** `"C:\temp\new"`
- **B)** `R"(C:\\temp\\new)"`
- **C)** `R"(C:\temp\new)"`
- **D)** `R"C:\temp\new"`

<details>
<summary>Odpowiedź</summary>

**C.** W surowym napisie `R"(...)"` wszystko między nawiasami trafia do napisu dosłownie. W zwykłym literale (A)
`\t` to tabulator, a `\n` — nowa linia: napis ma 9 znaków i kompilator nawet nie ostrzega. W surowym napisie nic nie
jest przetwarzane, więc podwojone ukośniki (B) zostają podwojone (13 znaków). Nawiasy są obowiązkowe: bez nich (D)
kompilator czyta tekst po cudzysłowie jako ogranicznik i zgłasza błąd.

Materiały: [01. Literały wbudowane](materialy/01_builtin/01_builtin.ipynb), sekcja „Surowe napisy”.

</details>

## Pytanie 2 (średnie)

Co się stanie przy kompilacji tego kodu?

<!-- nie-kompiluj -->
```cpp
#include <chrono>
#include <string>
using namespace std::chrono_literals;

auto a = "abc"s;
auto b = 2s;
```

- **A)** kompiluje się; `a` to `std::string`, a `b` to `std::chrono::seconds`
- **B)** nie kompiluje się linia z `a`
- **C)** kompiluje się; `a` to `const char*`, a `b` to `std::chrono::seconds`
- **D)** nie kompiluje się linia z `b`

<details>
<summary>Odpowiedź</summary>

**B.** Sufiks `s` jest zdefiniowany dwa razy, w dwóch różnych przestrzeniach nazw: w `std::literals::string_literals`
(dla literału napisowego, daje `std::string`) i w `std::literals::chrono_literals` (dla literału liczbowego, daje
`std::chrono::seconds`). `using namespace std::chrono_literals;` udostępnia tylko wersję liczbową, więc `2s` jest
poprawne, a dla `"abc"s` nie ma pasującego operatora. Samo dołączenie `<string>` tego nie zmienia: potrzebne jest jeszcze
`using namespace std::string_literals;` (albo `std::literals`).

Materiały: [01. Literały wbudowane](materialy/01_builtin/01_builtin.ipynb), sekcja „Literały biblioteki standardowej”.

</details>

## Pytanie 3 (średnie)

To jedyny operator literałowy z sufiksem `_m` w programie:

```cpp
struct Meters { double value; };
constexpr Meters operator""_m(unsigned long long v) { return Meters{static_cast<double>(v)}; }
```

Która linia w `main` się **nie** kompiluje?

- **A)** `Meters a = 1'000_m;`
- **B)** `Meters a = 0x10_m;`
- **C)** `auto a = 7_m;`
- **D)** `Meters a = 2e3_m;`

<details>
<summary>Odpowiedź</summary>

**D.** Forma `unsigned long long` obsługuje każdy literał całkowity: w dowolnym systemie liczbowym (`0x10_m` → 16, B),
z separatorami cyfr (`1'000_m` → 1000, A), także z `auto` (C — typem jest `Meters`). `2e3` nie ma kropki, ale wykładnik
też czyni literał **zmiennoprzecinkowym**, a ten wymaga operatora z parametrem `long double` (albo formy surowej).
Między formami nie ma konwersji.

Materiały: [02. Literały definiowane przez użytkownika](materialy/02_udl/02_udl.ipynb), sekcje „Forma całkowita: `unsigned long long`”
i „Dozwolone listy parametrów”.

</details>

## Pytanie 4 (trudne)

Co się stanie po skompilowaniu i uruchomieniu programu?

```cpp
#include <iostream>
#include <stdexcept>
constexpr int checked_month(unsigned long long v) {
    if (v < 1 || v > 12) throw std::out_of_range("month");
    return static_cast<int>(v);
}
constexpr int operator""_month(unsigned long long v) { return checked_month(v); }
int main() {
    try {
        int m = 13_month;
        std::cout << "m = " << m << '\n';
    } catch (const std::out_of_range&) {
        std::cout << "out_of_range\n";
    }
}
```

- **A)** wypisze `out_of_range`
- **B)** wypisze `m = 13`
- **C)** program się nie kompiluje
- **D)** program zakończy się przez `std::terminate`, nic nie wypisując

<details>
<summary>Odpowiedź</summary>

**A.** `constexpr` pozwala obliczyć funkcję podczas kompilacji, ale gwarantuje to tylko tam, gdzie wymagane jest
wyrażenie stałe (np. inicjalizacja zmiennej `constexpr`, `static_assert`). `int m = 13_month;` to zwykła zmienna, więc
wywołanie może się wykonać w czasie działania programu i nie jest błędem kompilacji (C). `throw` to wtedy zwykły wyjątek:
łapie go `catch`, więc nie dochodzi do `std::terminate` (D), a linia wypisująca `m` się nie wykona (B). Gdyby operator
był `consteval` albo zmienna `constexpr`, ten sam literał byłby błędem kompilacji.

Materiały: [03. Literały w czasie kompilacji](materialy/03_compile_time/03_compile_time.ipynb), sekcje „`constexpr`: kompilacja możliwa,
ale nie zawsze gwarantowana” i „`throw` w funkcji `constexpr`”.

</details>

## Pytanie 5 (średnie)

Która deklaracja operatora literałowego jest poprawna? (`UserId` to zwykła struktura, nagłówki `<cstddef>`
i `<string_view>` są dołączone.)

- **A)** `UserId operator""_id(unsigned int v);`
- **B)** `UserId operator""_id(std::string_view s);`
- **C)** `UserId operator""_id(const char* s, std::size_t n);`
- **D)** `UserId operator""_id(long double v, std::size_t n);`

<details>
<summary>Odpowiedź</summary>

**C.** Standard podaje zamkniętą listę parametrów operatora literałowego: `unsigned long long`, `long double`,
`const char*`, typy znakowe (`char`, `wchar_t`, `char8_t`, `char16_t`, `char32_t`) oraz pary
`(const CharT*, std::size_t)` dla literałów napisowych. Żadna inna lista nie jest dozwolona, także typy „prawie dobre”:
`unsigned int` (A) i `std::string_view` (B — operator dostaje wskaźnik i długość, a `string_view` można z nich zbudować
dopiero w jego ciele). `std::size_t` występuje tylko w parze ze wskaźnikiem na znaki, więc D też jest błędem.

Materiały: [02. Literały definiowane przez użytkownika](materialy/02_udl/02_udl.ipynb), sekcja „Dozwolone listy parametrów”.

</details>
