# `std::bind` vs generyczne lambdy

**Materiały do zajęć z zaawansowanego C++**

> Wszystkie przykłady to kompletne programy. Skompilowano je i uruchomiono na GCC 13 i Clang 18 z flagą `-std=c++20`. Przykład z `std::bind_back` wymaga `-std=c++23` i biblioteki, która go implementuje (sprawdzono na GCC 14; libstdc++ z GCC 13 jeszcze go nie ma). Pod każdym programem jest blok **Wyjście** z tym, co program faktycznie wypisuje.

---

## Spis treści

1. [Wprowadzenie: po co obiekty funkcyjne?](#1-wprowadzenie-po-co-obiekty-funkcyjne)
2. [`std::bind`: teoria](#2-stdbind-teoria)
3. [`std::placeholders`: krótkie omówienie](#3-stdplaceholders-krótkie-omówienie)
4. [`std::bind` w praktyce: przykłady](#4-stdbind-w-praktyce-przykłady)
5. [Generyczne lambdy](#5-generyczne-lambdy)
6. [`std::bind` vs lambdy: różnice i pułapki](#6-stdbind-vs-lambdy-różnice-i-pułapki)
7. [Następcy: `std::bind_front` i `std::bind_back`](#7-następcy-stdbind_front-i-stdbind_back)
8. [Ściąga: tłumaczenie `std::bind` na lambdę](#8-ściąga-tłumaczenie-stdbind-na-lambdę)
9. [Bibliografia](#9-bibliografia)

---

## 1. Wprowadzenie: po co obiekty funkcyjne?

### 1.1. Problem: chcemy przekazać „co zrobić” jako argument

Zacznijmy od zwykłego zadania: policzyć, ile liczb w liście spełnia jakiś warunek. Raz chcemy policzyć liczby parzyste, raz większe od 10, raz ujemne. Pisanie osobnej pętli dla każdego warunku byłoby męczące, bo **pętla jest za każdym razem taka sama**, a zmienia się tylko **warunek**.

Lepszy pomysł: napisać pętlę raz, a warunek **przekazać jako argument**.

```text
funkcja policz_jeśli(lista, warunek):
    licznik = 0
    dla każdego x w lista:
        jeśli warunek(x) jest prawdą:
            licznik = licznik + 1
    zwróć licznik

policz_jeśli([3, 8, 12, 5], czy_parzysta)        → 2
policz_jeśli([3, 8, 12, 5], czy_większa_od_6)    → 2
```

Parametr `warunek` nie jest liczbą ani tekstem. To **coś, co można wywołać** jak funkcję: `warunek(x)`. Takie „coś” nazywamy **obiektem wywoływalnym** (_callable_). Biblioteka standardowa C++ działa dokładnie według tego pomysłu: `std::count_if`, `std::sort`, `std::find_if`, `std::transform` i wiele innych algorytmów przyjmuje obiekt wywoływalny, który mówi im, _co_ mają robić.

### 1.2. Co w C++ można „wywołać”?

W C++ są trzy podstawowe rodzaje obiektów wywoływalnych:

1. **Zwykła funkcja** (przekazywana jako wskaźnik do funkcji).
2. **Obiekt funkcyjny** (_funktor_): obiekt klasy, która ma `operator()`. Taki obiekt można „wywołać” jak funkcję, a do tego może **pamiętać dane** w swoich polach.
3. **Lambda**: krótki zapis funkcji wprost w miejscu użycia. Kompilator zamienia go na obiekt funkcyjny (patrz §5.1).

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

// 1) Zwykła funkcja
bool isEven(int x) { return x % 2 == 0; }

// 2) Obiekt funkcyjny (funktor): klasa z operator()
struct GreaterThan {
    int limit;                                       // funktor PAMIĘTA granicę
    bool operator()(int x) const { return x > limit; }
};

int main() {
    std::vector<int> numbers{3, 8, 12, 5, 20, 7};

    auto a = std::count_if(numbers.begin(), numbers.end(), isEven);          // funkcja
    auto b = std::count_if(numbers.begin(), numbers.end(), GreaterThan{6});  // funktor
    auto c = std::count_if(numbers.begin(), numbers.end(),                   // lambda
                           [](int x) { return x < 10; });

    std::cout << "parzyste: " << a << '\n'
              << "większe niż 6: " << b << '\n'
              << "mniejsze niż 10: " << c << '\n';
}
```

**Wyjście:**

```text
parzyste: 3
większe niż 6: 4
mniejsze niż 10: 4
```

### 1.3. Drugi problem: funkcja ma za dużo parametrów

Często mamy już gotową, ogólną funkcję, na przykład:

```text
funkcja większa(x, granica):
    zwróć x > granica
```

Algorytm `policz_jeśli` woła jednak `warunek(x)` **z jednym argumentem**, a nasza funkcja potrzebuje **dwóch**. Chcemy więc zrobić z niej **nową funkcję**, w której drugi argument jest już „wpisany na stałe”:

```text
większa_od_10(x)  =  większa(x, 10)       // granica „zamrożona” na 10
większa_od_0(x)   =  większa(x, 0)        // ta sama funkcja, inna granica
```

Dobrym porównaniem jest **formularz**, w którym część pól wypełniono z góry. Osoba, która go dostaje, uzupełnia już tylko puste pola. Tak samo tutaj: część argumentów ustalamy wcześniej, a resztę podaje dopiero ten, kto wywołuje funkcję.

Podobne sytuacje zdarzają się bardzo często:

- algorytm STL oczekuje funkcji jednoargumentowej, a nasza funkcja ma dwa argumenty,
- przycisk w programie ma wywołać metodę **konkretnego obiektu**, np. `logger.log("click", x)`, a przycisk zna tylko `x`,
- chcemy raz ustawić część konfiguracji (stały mnożnik, stały prefiks komunikatu) i potem już o niej nie myśleć.

### 1.4. Nazwa i zapis matematyczny

Dopiero teraz nazwijmy to, co robimy. Ustalanie z góry części argumentów funkcji to **częściowa aplikacja funkcji** (_partial function application_). Matematycznie: mamy funkcję `f` o _n_ parametrach i tworzymy z niej funkcję `g` o mniejszej liczbie parametrów (_m < n_), np.

```text
f(a, b, c) = a - b - c
g(a)       = f(a, 2, 3)        // b i c ustalone:  g(10) = 10 - 2 - 3 = 5
h(x, y)    = f(y, x, 0)        // przy okazji można też zmienić kolejność argumentów
```

W C++ mamy do tego dwa główne narzędzia:

```text
// 1) std::bind: "weź funkcję f, a w miejsce brakującego argumentu wstaw _1"
g = bind(f, _1, 2, 3)

// 2) lambda: "napisz nową, krótką funkcję, która woła f"
g = [](a) { return f(a, 2, 3); }
```

1. **`std::bind`** (z nagłówka `<functional>`) buduje nowy obiekt wywoływalny z funkcji i listy argumentów. Argumenty to konkretne wartości albo **placeholdery** `_1`, `_2`, … oznaczające „puste pola” do uzupełnienia przy wywołaniu.
2. **Lambdy**, a zwłaszcza **generyczne lambdy** (C++14), pozwalają zapisać to samo zwykłym kodem C++.

---

## 2. `std::bind`: teoria

### 2.1. Intuicja: binder to „funkcja z częściowo wypełnionymi polami”

Na początek wystarczy zapamiętać trzy rzeczy:

1. **`std::bind` niczego od razu nie wywołuje.** Tylko **przygotowuje** nowy obiekt (nazywany **binderem**), który można wywołać później.
2. **Binder zapamiętuje kopie** funkcji i wszystkich podanych argumentów.
3. **`_1` oznacza „pierwszy argument, który podasz przy wywołaniu”, `_2` drugi itd.** O tym, w które miejsce funkcji trafi argument, decyduje _miejsce_, w którym postawiliśmy `_1`, a nie jego numer.

Tak w uproszczeniu działa `std::bind` „od środka”:

```text
bind(funkcja, arg1, arg2, ...):
    zapamiętaj KOPIĘ funkcji
    zapamiętaj KOPIE argumentów          // placeholdery _1, _2, ... zapamiętaj jako "puste pola"
    zwróć nowy obiekt: binder

binder(w1, w2, ...):                     // późniejsze wywołanie bindera
    lista = []
    dla każdego zapamiętanego argumentu:
        jeśli to puste pole _k:        dopisz do listy wk          (k-ty argument wywołania)
        jeśli to std::ref(x):          dopisz oryginalne x         (nie kopię!)
        jeśli to inny binder:          wywołaj go z (w1, w2, ...) i dopisz wynik
        w przeciwnym razie:            dopisz zapamiętaną kopię
    zwróć funkcja(lista...)
```

**Przykład krok po kroku.** Niech `sub3(a, b, c) = a - b - c` i `g = std::bind(sub3, _2, 100, _1)`. Co zwróci `g(5, 7)`?

| Parametr `sub3` | Co zapamiętał binder   | Co trafia do funkcji przy `g(5, 7)` |
| --------------- | ---------------------- | ----------------------------------- |
| `a`             | `_2` (puste pole nr 2) | drugi argument wywołania: **7**     |
| `b`             | `100`                  | zapamiętana kopia: **100**          |
| `c`             | `_1` (puste pole nr 1) | pierwszy argument wywołania: **5**  |

Wynik: `sub3(7, 100, 5) = 7 - 100 - 5 = -98`.

**Binder to tak naprawdę funktor, którego nie musimy pisać sami.** Poniżej to samo zadanie rozwiązane trzema sposobami: ręcznie napisanym funktorem, `std::bind` i lambdą.

```cpp
#include <algorithm>
#include <functional>
#include <iostream>
#include <vector>

bool greaterThan(int value, int limit) { return value > limit; }
int sub3(int a, int b, int c) { return a - b - c; }

// Ręcznie napisany "binder": pamięta limit i dokłada go przy każdym wywołaniu
struct GreaterThanLimit {
    int limit;
    bool operator()(int value) const { return greaterThan(value, limit); }
};

int main() {
    using namespace std::placeholders;
    std::vector<int> v{3, 14, 7, 21, 10, 42, 1};

    auto byHand   = std::count_if(v.begin(), v.end(), GreaterThanLimit{10});
    auto byBind   = std::count_if(v.begin(), v.end(), std::bind(greaterThan, _1, 10));
    auto byLambda = std::count_if(v.begin(), v.end(), [](int x) { return greaterThan(x, 10); });
    std::cout << byHand << ' ' << byBind << ' ' << byLambda << '\n';

    auto g = std::bind(sub3, _2, 100, _1);   // przykład z tabeli
    std::cout << g(5, 7) << '\n';
}
```

**Wyjście:**

```text
3 3 3
-98
```

### 2.2. Deklaracja

Pierwszy argument `std::bind` mówi, _co_ wywołać. Pozostałe mówią, _z jakimi argumentami_.

Nagłówek: `<functional>`. `std::bind` i `std::placeholders` są w standardzie **od C++11** (wcześniej jako `std::tr1::bind` w TR1 i jako Boost.Bind). Od C++20 `std::bind` jest `constexpr`.

```cpp
template <class F, class... Args>
/* nieokreślony typ */ bind(F&& f, Args&&... args);            // (1)  C++11, constexpr od C++20

template <class R, class F, class... Args>
/* nieokreślony typ */ bind(F&& f, Args&&... args);            // (2)  C++11, constexpr od C++20
```

- **`f`**: obiekt wywoływalny (_Callable_): funkcja (referencja do funkcji), wskaźnik do funkcji, obiekt funkcyjny (funktor, lambda, `std::function`), **wskaźnik do metody** albo **wskaźnik do pola** klasy.
- **`args...`**: argumenty do związania. Każdy z nich to albo **konkretna wartość**, albo **placeholder** `_1`, `_2`, … oznaczający argument, który zostanie podany dopiero w momencie wywołania.
- Wersja (2) pozwala jawnie podać typ zwracany `R` (np. `std::bind<int>(...)`). `R` to jedyny parametr szablonu, którego nie da się wydedukować z argumentów.

### 2.3. Co zwraca `std::bind`?

`std::bind` zwraca nowy obiekt (binder), który trzyma _kopie_ funkcji i argumentów. Jego typu nie znamy z nazwy, dlatego zapisujemy go w `auto`.

`std::bind` **niczego nie wywołuje**. Zwraca **obiekt funkcyjny** (tzw. _forwarding call wrapper_, potocznie _binder_) o nieokreślonym typie `T`, dla którego `std::is_bind_expression<T>::value == true`.

Obiekt ten przechowuje:

- kopię (albo przeniesienie) wywoływanego obiektu, typu `std::decay_t<F>`,
- kopię (albo przeniesienie) **każdego** związanego argumentu, typu `std::decay_t<Arg_i>`.

(`std::decay_t<T>` to, mówiąc prościej, „goły” typ wartości: bez referencji i `const`, a tablice i funkcje zamienione na wskaźniki. Właśnie taki typ ma przechowywana kopia.)

Konsekwencje:

- argumenty są **kopiowane lub przenoszone, nigdy nie są przechowywane przez referencję**, chyba że opakujemy je w `std::ref` / `std::cref`,
- binder da się skopiować, jeśli wszystkie przechowywane składowe dają się skopiować; w przeciwnym razie da się go tylko przenieść (_move-only_),
- typu bindera nie da się zapisać ręcznie, więc przechowujemy go w zmiennej `auto` albo w `std::function<...>`.

### 2.4. Wyjątki i wielowątkowość

Sam `std::bind` rzuca wyjątek tylko wtedy, gdy nie uda się skopiować argumentów. Binder ma własny stan, więc trzeba na niego uważać przy pracy na wielu wątkach.

- `std::bind` może rzucić wyjątek tylko wtedy, gdy rzuci go konstruktor kopiujący lub przenoszący przechowywanego celu albo któregoś z argumentów (np. `std::bad_alloc` przy kopiowaniu `std::string`). Gwarancja jest _podstawowa_.
- Wywołanie bindera przekazuje dalej każdy wyjątek rzucony przez wywoływaną funkcję.
- Wywołanie bindera może odczytywać i modyfikować przechowywane argumenty (§4.5), więc współdzielony binder wywoływany z wielu wątków wymaga synchronizacji, tak jak każdy obiekt ze stanem.

## Ciekawostki:

### Co się dzieje przy wywołaniu?

To dokładna wersja pseudokodu z §2.1. Puste pola `_k` są wypełniane argumentami wywołania, `std::ref` daje oryginał, zagnieżdżony bind jest wywoływany, a reszta to zapamiętane kopie.

Niech `g = std::bind(f, arg_1, ..., arg_N)`. Wywołanie `g(u_1, ..., u_M)` działa tak, jakby wykonać

```cpp
std::invoke(fd, v_1, ..., v_N);    // fd – przechowywana kopia f
```

gdzie każdy `v_i` jest wyznaczany na podstawie **rodzaju** związanego argumentu `arg_i`:

| Związany argument `arg_i`                                                                                 | Co trafia do `f` jako `v_i`                                                                                                                                         |
| --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`std::reference_wrapper<T>`** (czyli `std::ref(x)` / `std::cref(x)`)                                    | `arg_i.get()`, czyli referencja `T&` do oryginalnego obiektu                                                                                                        |
| **wyrażenie bind** (`std::is_bind_expression_v<decltype(arg_i)> == true`), czyli zagnieżdżony `std::bind` | **wynik wywołania** `arg_i(u_1, ..., u_M)`. Zagnieżdżony bind dostaje **te same** argumenty wywołania co zewnętrzny (placeholdery są wspólne).                      |
| **placeholder `_j`** (`std::is_placeholder_v<decltype(arg_i)> == j`)                                      | `std::forward<U_j>(u_j)`, czyli j-ty argument wywołania, przekazany z zachowaniem kategorii wartości (_perfect forwarding_)                                         |
| **cokolwiek innego**                                                                                      | przechowywana kopia jako **l-wartość** (czyli jako nazwany obiekt, do którego można się odwołać i który można zmienić), z kwalifikatorami cv takimi, jak sam binder |

Dodatkowe reguły:

- **Nadmiarowe argumenty wywołania**, do których nie odwołuje się żaden placeholder, są **obliczane i ignorowane** (bez błędu kompilacji!).
- Wywołanie musi dostarczyć **co najmniej tyle argumentów, ile wynosi najwyższy użyty placeholder**. `std::bind(f, _3)` wymaga trzech argumentów, choć używa tylko trzeciego.
- Ten sam placeholder **może wystąpić wielokrotnie** (`std::bind(f, _1, _1)`). Wynik jest dobrze określony tylko wtedy, gdy odpowiadający mu argument jest l-wartością albo r-wartością, której nie da się przenieść. Inaczej pierwszy parametr mógłby „ukraść” zasoby drugiemu.
- Wartości związanych argumentów są ustalane **w momencie wywołania `std::bind`**, a nie w momencie wywołania bindera (wyjątek: zagnieżdżone wyrażenia bind, liczone przy każdym wywołaniu).

### Mechanizm `INVOKE`: jakie obiekty można „bindować”?

`std::bind` umie wywołać nie tylko funkcje, ale też metody obiektów. Wtedy pierwszym argumentem musi być obiekt (albo wskaźnik do niego), na którym metoda ma zadziałać.

`std::bind` wywołuje cel za pomocą standardowej operacji `INVOKE` ,tej samej, której używa `std::invoke` z C++17 (`std::invoke` jest mechanizmem umożliwiającym wywołanie obiektów typu `callable`). Dzięki temu obsługuje jednolicie:

| Cel `f`                                                                     | Jak wywoływany jest `INVOKE(f, a1, a2, ...)`              |
| --------------------------------------------------------------------------- | --------------------------------------------------------- |
| funkcja, wskaźnik do funkcji, funktor, lambda                               | `f(a1, a2, ...)`                                          |
| wskaźnik do metody `R (C::*pm)(Args...)`, gdy `a1` to obiekt lub referencja | `(a1.*pm)(a2, ...)`                                       |
| wskaźnik do metody, gdy `a1` to `std::reference_wrapper<C>`                 | `(a1.get().*pm)(a2, ...)`                                 |
| wskaźnik do metody, gdy `a1` to wskaźnik albo inteligentny wskaźnik         | `((*a1).*pm)(a2, ...)`                                    |
| wskaźnik do pola `T C::*pm`                                                 | `a1.*pm` albo `(*a1).*pm` (zwraca **referencję** do pola) |

> **Zapamiętaj:** dla wskaźnika do metody (lub pola) **pierwszym argumentem** po `f` jest obiekt, na którym metoda ma zostać wywołana: obiekt (kopiowany!), wskaźnik, `std::ref(obj)`, inteligentny wskaźnik albo placeholder.

---

## 3. `std::placeholders`: krótkie omówienie

Przestrzeń nazw `std::placeholders` (nagłówek `<functional>`, od C++11) zawiera obiekty `_1, _2, _3, …, _N`, gdzie **N jest zdefiniowane przez implementację**. Przykładowo libstdc++ (GCC) definiuje `_1` … `_29`.

- Placeholder `_k` użyty w `std::bind` oznacza: „w to miejsce wstaw **k-ty argument** wywołania bindera”.
- **Pozycja placeholdera** na liście `bind` mówi, **do którego parametru funkcji** trafi argument. **Numer placeholdera** mówi, **który argument wywołania** to będzie. Dzięki temu można zmieniać kolejność argumentów.
- **Najwyższy numer** placeholdera wyznacza minimalną liczbę argumentów bindera.
- Typy placeholderów są nieokreślone, ale da się je domyślnie konstruować i kopiować, a ich konstruktory kopiujące/przenoszące nie rzucają wyjątków.
- Do C++17 placeholdery deklarowano „jak gdyby” `extern /*unspecified*/ _1;`. Od C++17 zaleca się implementacjom deklarację `inline constexpr`.
- Cecha **`std::is_placeholder<T>`** (od C++11, `std::is_placeholder_v` od C++17) dziedziczy po `std::integral_constant<int, N>` dla placeholdera `_N` i po `std::integral_constant<int, 0>` dla pozostałych typów. Można ją **specjalizować dla własnego typu**, który `std::bind` będzie wtedy traktował jak placeholder.
- W zagnieżdżonych wyrażeniach bind placeholdery odnoszą się zawsze do argumentów **najbardziej zewnętrznego** bindera.

Typowe sposoby użycia:

```cpp
using namespace std::placeholders;        // cała przestrzeń: _1, _2, ...
using std::placeholders::_1;              // tylko wybrany placeholder (bezpieczniej w nagłówkach)
auto f = std::bind(g, std::placeholders::_1, 10);   // pełna kwalifikacja
```

> **Uwaga:** nie piszemy `using namespace std::placeholders;` w plikach nagłówkowych w zasięgu globalnym, z tych samych powodów, dla których unikamy `using namespace std;`.

#### Przykład 3.1: placeholdery, `is_placeholder` i własny placeholder

```cpp
#include <functional>
#include <iostream>

int sub(int a, int b) { return a - b; }

// Własny typ udający placeholder nr 2
struct Second {} second_arg;

template <>
struct std::is_placeholder<Second> : std::integral_constant<int, 2> {};

int main() {
    using namespace std::placeholders;

    std::cout << std::is_placeholder_v<decltype(_1)> << ' '
              << std::is_placeholder_v<decltype(_7)> << ' '
              << std::is_placeholder_v<int> << '\n';

    auto f = std::bind(sub, _2, _1);          // zamiana kolejności
    std::cout << f(1, 10) << '\n';            // sub(10, 1)

    auto g = std::bind(sub, second_arg, 100); // własny "placeholder 2"
    std::cout << g(0, 500) << '\n';           // sub(500, 100); 0 ignorowane

    std::cout << std::is_bind_expression_v<decltype(f)> << '\n';
}
```

**Wyjście:**

```text
1 7 0
9
400
1
```

---

## 4. `std::bind` w praktyce: przykłady

W każdym podrozdziale obok wersji z `std::bind` jest równoważna wersja z lambdą, żeby od razu widzieć różnicę w zapisie.

### 4.1. Zwykłe funkcje

```cpp
#include <functional>
#include <iostream>
#include <string>

double divide(double a, double b) { return a / b; }

void greet(const std::string& greeting, const std::string& name) {
    std::cout << greeting << ", " << name << "!\n";
}

int main() {
    using namespace std::placeholders;

    auto five    = std::bind(divide, 10.0, 2.0); // wszystko związane, 0 argumentów
    auto half    = std::bind(divide, _1, 2.0);   // x / 2
    auto inverse = std::bind(divide, 1.0, _1);   // 1 / x

    std::cout << five() << '\n'
              << half(9) << '\n'
              << inverse(4) << '\n';

    auto hello = std::bind(greet, "Cześć", _1);
    hello("Ania");

    // Odpowiedniki lambdą:
    auto half_l    = [](double x) { return divide(x, 2.0); };
    auto hello_l   = [](const std::string& n) { greet("Cześć", n); };
    std::cout << half_l(9) << '\n';
    hello_l("Bartek");
}
```

**Wyjście:**

```text
5
4.5
0.25
Cześć, Ania!
4.5
Cześć, Bartek!
```

### 4.2. Kolejność, duplikaty i ignorowanie argumentów

```cpp
#include <functional>
#include <iostream>

int sub3(int a, int b, int c) { return a - b - c; }

int main() {
    using namespace std::placeholders;

    auto same     = std::bind(sub3, _1, _2, _3);   // sub3(a, b, c)
    auto reversed = std::bind(sub3, _3, _2, _1);   // sub3(c, b, a)
    auto twice    = std::bind(sub3, _1, _1, 0);    // sub3(x, x, 0)
    auto only2nd  = std::bind(sub3, _2, 1, 1);     // pierwszy argument ignorowany
    auto nothing  = std::bind(sub3, 10, 1, 1);     // wszystkie argumenty ignorowane!

    std::cout << same(10, 3, 2)     << '\n'   // 10 - 3 - 2
              << reversed(10, 3, 2) << '\n'   // 2 - 3 - 10
              << twice(7)           << '\n'   // 7 - 7 - 0
              << only2nd(100, 10)   << '\n'   // 10 - 1 - 1
              << nothing(1, 2, 3)   << '\n';  // 10 - 1 - 1, a 1, 2, 3 przepadają

    // only2nd(5);  // BŁĄD kompilacji: _2 wymaga co najmniej 2 argumentów

    // Lambda odpowiadająca "reversed":
    auto reversed_l = [](int a, int b, int c) { return sub3(c, b, a); };
    std::cout << reversed_l(10, 3, 2) << '\n';
}
```

**Wyjście:**

```text
5
-11
0
8
8
-11
```

> **Na co uważać:** `nothing(1, 2, 3)` kompiluje się bez ostrzeżenia, choć argumenty nie są nigdzie używane. Lambda `[] { return sub3(10, 1, 1); }` wywołana z trzema argumentami dałaby błąd kompilacji. To często pożądana kontrola.

### 4.3. Wskaźniki i referencje do funkcji

```cpp
#include <functional>
#include <iostream>

int add(int a, int b)   { return a + b; }
int mul(int a, int b)   { return a * b; }
int power(int base, int exp) {
    int r = 1;
    while (exp-- > 0) r *= base;
    return r;
}

using BinOp = int (*)(int, int);           // typ: wskaźnik do funkcji (int, int) -> int

int apply(BinOp op, int a, int b) { return op(a, b); }

int main() {
    using namespace std::placeholders;

    // 1) Wskaźnik do funkcji w zmiennej: bind KOPIUJE wartość wskaźnika
    BinOp op = &add;
    auto add10 = std::bind(op, _1, 10);
    op = &mul;                              // nie wpływa na add10
    std::cout << add10(5) << '\n';

    // 2) Referencja do funkcji: zostaje "zdegradowana" (decay) do wskaźnika
    int (&ref)(int, int) = mul;
    auto times3 = std::bind(ref, _1, 3);
    std::cout << times3(7) << '\n';

    // 3) Tablica wskaźników: wybór operacji w czasie działania programu
    BinOp ops[] = {add, mul, power};
    const char* names[] = {"add", "mul", "power"};
    for (int i = 0; i < 3; ++i) {
        auto withTwo = std::bind(ops[i], _1, 2);
        std::cout << names[i] << "(5, 2) = " << withTwo(5) << '\n';
    }

    // 4) Wskaźnik do funkcji jako argument podawany przy wywołaniu
    auto on6and7 = std::bind(apply, _1, 6, 7);
    std::cout << on6and7(add) << ' ' << on6and7(mul) << '\n';

    // 5) Wskaźnik do funkcji jako argument związany
    auto powerOf2 = std::bind(apply, &power, 2, _1);
    std::cout << powerOf2(10) << '\n';

    // Odpowiednik lambdą (wariant 3):
    for (BinOp f : ops) {
        auto withTwo_l = [f](int x) { return f(x, 2); };
        std::cout << withTwo_l(5) << ' ';
    }
    std::cout << '\n';
}
```

**Wyjście:**

```text
15
21
add(5, 2) = 7
mul(5, 2) = 10
power(5, 2) = 25
13 42
1024
7 10 25
```

### 4.4. Funkcje przeciążone i szablony funkcji

To jedno z miejsc, w których `std::bind` wypada najsłabiej. Do `bind` przekazujemy **nazwę** funkcji, a nie jej wywołanie, więc kompilator nie ma argumentów, na podstawie których wybrałby przeciążenie albo wydedukował parametry szablonu.

```cpp
#include <functional>
#include <iostream>

int    scale(int x, int f)       { return x * f; }
double scale(double x, double f) { return x * f; }

template <typename T>
T clampTo(T v, T lo, T hi) { return v < lo ? lo : (hi < v ? hi : v); }

int main() {
    using namespace std::placeholders;

    // auto bad = std::bind(scale, _1, 2);        // BŁĄD: które "scale"?
    // auto bad2 = std::bind(clampTo, _1, 0, 100);  // BŁĄD: jakie T?

    // Rozwiązanie z bind: rzutowanie na konkretny typ wskaźnika / jawne T
    auto scaleD = std::bind(static_cast<double (*)(double, double)>(scale), _1, 2.5);
    auto clamp100 = std::bind(clampTo<int>, _1, 0, 100);
    std::cout << scaleD(2) << ' ' << clamp100(150) << ' ' << clamp100(-5) << '\n';

    // Rozwiązanie z generyczną lambdą: zwykłe rozstrzyganie przeciążeń przy wywołaniu
    auto twice = [](auto x) { return scale(x, decltype(x){2}); };
    std::cout << twice(3) << ' ' << twice(1.25) << '\n';      // scale(int), scale(double)

    auto clampL = [](auto v) { return clampTo(v, decltype(v){0}, decltype(v){100}); };
    std::cout << clampL(150) << ' ' << clampL(-2.5) << ' ' << clampL(42.5) << '\n';
}
```

**Wyjście:**

```text
5 100 0
6 2.5
100 0 42.5
```

> **Uwaga praktyczna:** nie należy pobierać adresów funkcji z biblioteki standardowej (np. `&std::max<int>`, `&std::string::size`, `std::toupper`). Od C++20 standard wprost mówi, że takie funkcje nie są „adresowalne”: skutek jest nieokreślony, a program może nie skompilować się na innej implementacji. Zamiast tego używamy lambdy albo obiektów funkcyjnych w rodzaju `std::plus<>{}`, `std::less<>{}`.

### 4.5. Przekazywanie przez referencję: `std::ref`, `std::cref` i stan wewnątrz bindera

```cpp
#include <functional>
#include <iostream>
#include <string>

int bump(int& x) { return ++x; }

void show(const std::string& label, const int& v) {
    std::cout << label << v << '\n';
}

int main() {
    using namespace std::placeholders;
    int counter = 0;

    // 1) Związany argument jest KOPIĄ: bump modyfikuje kopię wewnątrz bindera
    auto bumpCopy = std::bind(bump, counter);
    std::cout << bumpCopy() << ' ' << bumpCopy() << ' ' << bumpCopy() << '\n';
    std::cout << "counter = " << counter << '\n';

    // 2) std::ref: binder trzyma referencję do oryginału
    auto bumpRef = std::bind(bump, std::ref(counter));
    bumpRef();
    bumpRef();
    std::cout << "counter = " << counter << '\n';

    // 3) Kopia vs std::cref: wartość ustalona przy bind vs bieżąca wartość
    int value = 5;
    auto byValue = std::bind(show, "kopia: ", value);
    auto byCref  = std::bind(show, "cref:  ", std::cref(value));
    value = 42;
    byValue();
    byCref();

    // 4) Placeholder: argument wywołania jest przekazywany dalej (perfect forwarding)
    auto bumpArg = std::bind(bump, _1);
    bumpArg(counter);
    std::cout << "counter = " << counter << '\n';
    // bumpArg(5);                                // BŁĄD: r-wartość nie zwiąże się z int&
    // auto bad = std::bind(bump, std::cref(counter)); bad(); // BŁĄD: const int& -> int&

    // Odpowiedniki lambdą:
    auto bumpCopy_l = [c = counter]() mutable { return bump(c); };  // kopia + mutable
    auto bumpRef_l  = [&counter] { return bump(counter); };         // referencja
    std::cout << bumpCopy_l() << ' ' << bumpRef_l() << '\n';
}
```

**Wyjście:**

```text
1 2 3
counter = 0
counter = 2
kopia: 5
cref:  42
counter = 3
4 4
```

> **Wniosek:** w przypadku 1 binder po cichu ma **stan**: każde wywołanie zwiększa jego prywatną kopię. Lambda wymaga do tego jawnego `mutable`, więc intencja jest widoczna w kodzie.
>
> **Pułapka czasu życia:** `std::ref(x)` (podobnie jak przechwycenie `[&x]` w lambdzie) nie przedłuża życia `x`. Binder zwrócony z funkcji z `std::ref` do zmiennej lokalnej zostaje z wiszącą referencją (_dangling reference_).

### 4.6. Wskaźniki do metod konkretnych struktur

Najważniejszy przypadek praktyczny: wywołanie metody na obiekcie. Pokazujemy wszystkie sposoby podania obiektu.

```cpp
#include <functional>
#include <iostream>
#include <memory>
#include <string>

struct Account {
    std::string owner;
    double balance;

    void deposit(double amount) { balance += amount; }
    double withBonus(double pct) const { return balance * (1 + pct / 100); }
    void print() const { std::cout << owner << ": " << balance << '\n'; }
};

int main() {
    using namespace std::placeholders;
    Account acc{"Ania", 100};

    // 1) Obiekt PRZEZ WARTOŚĆ: bind kopiuje cały obiekt, więc oryginał się nie zmienia!
    auto depCopy = std::bind(&Account::deposit, acc, _1);
    depCopy(50);
    acc.print();

    // 2) Przez WSKAŹNIK: modyfikujemy oryginał
    auto depPtr = std::bind(&Account::deposit, &acc, _1);
    depPtr(50);
    acc.print();

    // 3) Przez std::ref: również oryginał
    auto depRef = std::bind(&Account::deposit, std::ref(acc), _1);
    depRef(25);
    acc.print();

    // 4) Obiekt jako PLACEHOLDER: podajemy go dopiero przy wywołaniu.
    //    Może to być referencja, wskaźnik albo inteligentny wskaźnik.
    auto add10 = std::bind(&Account::deposit, _1, 10.0);
    Account other{"Bartek", 0};
    auto sp = std::make_shared<Account>(Account{"Celina", 1000});
    add10(other);   // obiekt (referencja)
    add10(&other);  // wskaźnik
    add10(sp);      // std::shared_ptr
    other.print();
    sp->print();

    // 5) Inteligentny wskaźnik ZWIĄZANY w binderze
    auto spPrint = std::bind(&Account::print, sp);   // binder współdzieli własność
    spPrint();
    auto up = std::make_unique<Account>(Account{"Darek", 5});
    auto upBonus = std::bind(&Account::withBonus, std::move(up), _1); // binder move-only
    std::cout << upBonus(10) << '\n';

    // 6) Wskaźnik do metody zapisany w zmiennej
    void (Account::*op)(double) = &Account::deposit;
    auto add100 = std::bind(op, &acc, 100.0);
    add100();
    acc.print();
    (acc.*op)(1);              // wywołanie bezpośrednie: składnia .*
    std::invoke(op, acc, 1);   // to samo przez std::invoke (C++17)
    acc.print();

    // Odpowiedniki lambdą:
    auto dep_l    = [&acc](double a) { acc.deposit(a); };          // jak (2)/(3)
    auto add10_l  = [](Account& a) { a.deposit(10.0); };           // jak (4), tylko referencja
    auto bonus_l  = [p = std::make_unique<Account>(Account{"Ewa", 50})](double pct) {
        return p->withBonus(pct);                                  // jak (5)
    };
    dep_l(1);
    add10_l(acc);
    acc.print();
    std::cout << bonus_l(20) << '\n';
}
```

**Wyjście:**

```text
Ania: 100
Ania: 150
Ania: 175
Bartek: 20
Celina: 1010
Celina: 1010
5.5
Ania: 275
Ania: 277
Ania: 288
60
```

> **Najczęstszy błąd:** `std::bind(&Account::deposit, acc, _1)` (bez `&` i bez `std::ref`) **kopiuje obiekt**. Metoda działa na kopii przechowywanej w binderze, a oryginał pozostaje niezmieniony (pierwsza linia wyjścia).

### 4.7. Metody `const`, przeciążone, wirtualne i statyczne

```cpp
#include <functional>
#include <iostream>
#include <string>
#include <vector>

struct Shape {
    virtual ~Shape() = default;
    virtual std::string name() const { return "Shape"; }
    virtual double area() const = 0;
};
struct Circle : Shape {
    double r;
    explicit Circle(double r) : r(r) {}
    std::string name() const override { return "Circle"; }
    double area() const override { return 3.0 * r * r; } // przybliżenie dla czytelnego wyjścia
};
struct Square : Shape {
    double a;
    explicit Square(double a) : a(a) {}
    std::string name() const override { return "Square"; }
    double area() const override { return a * a; }
};

struct Printer {
    void print(int x) const                { std::cout << "int: " << x << '\n'; }
    void print(const std::string& s) const { std::cout << "string: " << s << '\n'; }
    static int twice(int x) { return 2 * x; }
};

int main() {
    using namespace std::placeholders;

    // 1) Metody wirtualne: bind wywołuje przez wskaźnik/referencję, więc działa dynamic dispatch
    Circle c{1.0};
    Square s{2.0};
    std::vector<const Shape*> shapes{&c, &s};
    auto describe = std::bind(&Shape::name, _1);
    auto areaOf   = std::bind(&Shape::area, _1);
    for (const Shape* p : shapes)
        std::cout << describe(p) << " -> " << areaOf(p) << '\n';

    // 2) Metody przeciążone: trzeba wskazać typ wskaźnika do metody
    Printer pr;
    // auto bad = std::bind(&Printer::print, &pr, _1);     // BŁĄD: niejednoznaczne
    using PrintInt = void (Printer::*)(int) const;
    auto printInt = std::bind(static_cast<PrintInt>(&Printer::print), &pr, _1);
    printInt(7);

    // Generyczna lambda: przeciążenie wybierane przy wywołaniu
    auto printAny = [&pr](const auto& v) { pr.print(v); };
    printAny(8);
    printAny(std::string{"tekst"});

    // 3) Metoda statyczna to zwykła funkcja: nie potrzeba obiektu
    auto tw = std::bind(&Printer::twice, _1);
    std::cout << tw(21) << '\n';
}
```

**Wyjście:**

```text
Circle -> 3
Square -> 4
int: 7
int: 8
string: tekst
42
```

### 4.8. Wskaźniki do pól (danych składowych)

```cpp
#include <algorithm>
#include <functional>
#include <iostream>
#include <iterator>
#include <string>
#include <vector>

struct Point {
    int x;
    int y;
};

struct Student {
    std::string name;
    double grade;
};

int main() {
    using namespace std::placeholders;

    Point p{10, 20};
    auto getX = std::bind(&Point::x, _1);   // odczyt pola obiektu podanego przy wywołaniu
    std::cout << getX(p) << '\n';

    // Wynikiem jest REFERENCJA do pola, więc można przez nią zapisywać
    auto refY = std::bind(&Point::y, std::ref(p));
    refY() = 99;
    std::cout << p.y << '\n';

    // Pole związane z KOPIĄ obiektu: odczyt ze "zamrożonej" kopii
    auto frozenX = std::bind(&Point::x, p);
    p.x = -1;
    std::cout << frozenX() << '\n';

    // Praktyczne użycie: wyciąganie pola w algorytmie
    std::vector<Student> group{{"Ala", 4.5}, {"Olek", 3.0}, {"Iza", 5.0}};
    std::vector<double> grades;
    std::transform(group.begin(), group.end(), std::back_inserter(grades),
                   std::bind(&Student::grade, _1));
    for (double g : grades) std::cout << g << ' ';
    std::cout << '\n';

    // Odpowiednik lambdą
    std::vector<std::string> names;
    std::transform(group.begin(), group.end(), std::back_inserter(names),
                   [](const Student& s) { return s.name; });
    for (const auto& n : names) std::cout << n << ' ';
    std::cout << '\n';
}
```

**Wyjście:**

```text
10
99
10
4.5 3 5
Ala Olek Iza
```

### 4.9. Zagnieżdżone wyrażenia bind: kompozycja funkcji

Gdy argumentem `std::bind` jest inne wyrażenie bind, wewnętrzne wyrażenie jest **wywoływane przy każdym wywołaniu** zewnętrznego, z **tymi samymi** argumentami, a jego wynik trafia do funkcji zewnętrznej.

```cpp
#include <algorithm>
#include <functional>
#include <iostream>
#include <vector>

int square(int x)       { return x * x; }
int add(int a, int b)   { return a + b; }

struct Point { int x, y; };

int main() {
    using namespace std::placeholders;

    // f(x, y) = square(x) + y
    auto f = std::bind(add, std::bind(square, _1), _2);
    std::cout << f(3, 4) << '\n';

    // Wspólne placeholdery: g(x) = square(x) + x
    auto g = std::bind(add, std::bind(square, _1), _1);
    std::cout << g(5) << '\n';

    // Predykat "10 <= x <= 20" złożony z obiektów funkcyjnych
    auto inRange = std::bind(std::logical_and<>{},
                             std::bind(std::greater_equal<>{}, _1, 10),
                             std::bind(std::less_equal<>{}, _1, 20));
    std::vector<int> v{5, 10, 15, 20, 25};
    std::cout << std::count_if(v.begin(), v.end(), inRange) << '\n';

    // Sortowanie po polu y
    std::vector<Point> pts{{1, 3}, {2, 1}, {3, 2}};
    std::sort(pts.begin(), pts.end(),
              std::bind(std::less<>{}, std::bind(&Point::y, _1), std::bind(&Point::y, _2)));
    for (auto [x, y] : pts) std::cout << '(' << x << ',' << y << ") ";
    std::cout << '\n';

    // To samo lambdami: zwykle znacznie czytelniej
    auto inRange_l = [](int x) { return x >= 10 && x <= 20; };
    std::sort(pts.begin(), pts.end(), [](const Point& a, const Point& b) { return a.x > b.x; });
    std::cout << std::count_if(v.begin(), v.end(), inRange_l) << ' ' << pts.front().x << '\n';
}
```

**Wyjście:**

```text
13
30
3
(2,1) (3,2) (1,3)
3 3
```

> **Ciekawostka:** `std::logical_and<>` w wersji z bind **nie ma krótkiego wartościowania** (_short-circuit_). Oba zagnieżdżone wyrażenia są obliczane zawsze, bo to po prostu argumenty funkcji. Operator `&&` w lambdzie zachowuje krótkie wartościowanie.

### 4.10. `std::bind` w algorytmach STL

```cpp
#include <algorithm>
#include <functional>
#include <iostream>
#include <numeric>
#include <string>
#include <vector>

bool greaterThan(int value, int limit) { return value > limit; }
void printWith(const std::string& prefix, int v) { std::cout << prefix << v << ' '; }

int main() {
    using namespace std::placeholders;
    std::vector<int> v{3, 14, 7, 21, 10, 42, 1};

    // count_if: ile elementów > 10
    auto n1 = std::count_if(v.begin(), v.end(), std::bind(greaterThan, _1, 10));
    auto n2 = std::count_if(v.begin(), v.end(), [](int x) { return greaterThan(x, 10); });
    std::cout << n1 << ' ' << n2 << '\n';

    // transform: pomnóż każdy element przez 2
    std::vector<int> doubled(v.size());
    std::transform(v.begin(), v.end(), doubled.begin(), std::bind(std::multiplies<>{}, _1, 2));
    // for_each: wypisz z prefiksem
    std::for_each(doubled.begin(), doubled.end(), std::bind(printWith, "#", _1));
    std::cout << '\n';

    // remove_if + erase: usuń elementy < 10 (bind przestawia argumenty greaterThan)
    v.erase(std::remove_if(v.begin(), v.end(), std::bind(greaterThan, 10, _1)), v.end());
    std::for_each(v.begin(), v.end(), [](int x) { printWith("", x); });
    std::cout << '\n';

    // accumulate z binderem dwuargumentowym: suma kwadratów
    auto sumSq = [](int acc, int x) { return acc + x * x; };
    std::cout << std::accumulate(v.begin(), v.end(), 0, std::bind(sumSq, _1, _2)) << '\n';
}
```

**Wyjście:**

```text
3 3
#6 #28 #14 #42 #20 #84 #2
14 21 10 42
2501
```

### 4.11. `std::bind` ze `std::function`: callbacki i zdarzenia

Typ bindera jest nieokreślony, ale da się go zapisać w `std::function` o zgodnej sygnaturze. To klasyczny wzorzec rejestrowania callbacków.

```cpp
#include <functional>
#include <iostream>
#include <string>
#include <vector>

class Button {
    std::vector<std::function<void(int)>> handlers_;
public:
    void onClick(std::function<void(int)> h) { handlers_.push_back(std::move(h)); }
    void click(int x) const { for (const auto& h : handlers_) h(x); }
};

class Logger {
    std::string prefix_;
public:
    explicit Logger(std::string p) : prefix_(std::move(p)) {}
    void log(const std::string& tag, int value) const {
        std::cout << prefix_ << ' ' << tag << '=' << value << '\n';
    }
};

class Counter {
    int total_ = 0;
public:
    void add(int v) { total_ += v; }
    int total() const { return total_; }
};

int main() {
    using namespace std::placeholders;
    Button btn;
    Logger logger{"[LOG]"};
    Counter counter;

    btn.onClick(std::bind(&Logger::log, &logger, "click", _1));   // metoda + stały argument
    btn.onClick(std::bind(&Counter::add, &counter, _1));          // metoda obiektu
    btn.onClick([&counter](int x) {                               // lambda: dowolna logika
        if (x > 5) std::cout << "duże kliknięcie, suma = " << counter.total() << '\n';
    });

    btn.click(3);
    btn.click(7);
    std::cout << "total = " << counter.total() << '\n';
}
```

**Wyjście:**

```text
[LOG] click=3
[LOG] click=7
duże kliknięcie, suma = 10
total = 10
```

### 4.12. Jawny typ zwracany: `std::bind<R>`

```cpp
#include <functional>
#include <iostream>

double divide(double a, double b) { return a / b; }

int main() {
    using namespace std::placeholders;

    auto real   = std::bind(divide, _1, _2);        // zwraca double
    auto intDiv = std::bind<int>(divide, _1, _2);   // wynik konwertowany do int
    std::cout << real(10, 4) << ' ' << intDiv(10, 4) << '\n';

    // Odpowiednik lambdą: jawny typ zwracany po strzałce
    auto intDiv_l = [](double a, double b) -> int { return divide(a, b); };
    std::cout << intDiv_l(10, 4) << '\n';
}
```

**Wyjście:**

```text
2.5 2
2
```

---

## 5. Generyczne lambdy

### 5.1. Przypomnienie: czym jest lambda (C++11)

Wyrażenie lambda tworzy obiekt **typu domknięcia** (_closure type_): unikalnej, nienazwanej klasy, którą kompilator generuje za nas. Przechwycone zmienne stają się jej polami, a ciało lambdy staje się jej `operator()` (domyślnie `const`).

```cpp
int limit = 10;
auto pred = [limit](int x) { return x > limit; };

// kompilator generuje mniej więcej:
class __Closure {
    int limit;                                 // przechwycona kopia
public:
    explicit __Closure(int l) : limit(l) {}
    bool operator()(int x) const { return x > limit; }
};
```

W C++11 parametry lambdy musiały mieć **konkretne typy**: lambda była monomorficzna.

### 5.2. Generyczna lambda (C++14)

Od C++14 parametr lambdy może mieć typ `auto` (także `auto&`, `const auto&`, `auto&&`, `auto...`). Taka lambda to **lambda generyczna**: jej `operator()` jest **szablonem funkcji składowej**, a każde `auto` to osobny, wymyślony parametr szablonu.

```cpp
auto add = [](auto a, auto b) { return a + b; };

// kompilator generuje mniej więcej:
class __Closure {
public:
    template <typename T1, typename T2>
    auto operator()(T1 a, T2 b) const { return a + b; }
};
```

Instancja `operator()` powstaje osobno dla każdej kombinacji typów argumentów, w miejscu wywołania. To ten sam mechanizm co przy zwykłych szablonach funkcji, więc działają dedukcja typów, rozstrzyganie przeciążeń i SFINAE.

```cpp
#include <iostream>
#include <string>
#include <vector>

int main() {
    auto add = [](auto a, auto b) { return a + b; };
    std::cout << add(2, 3) << ' '
              << add(1.5, 2) << ' '
              << add(std::string("ab"), "cd") << '\n';

    // Bezstanowa (bez przechwyceń) generyczna lambda konwertuje się na wskaźnik do funkcji
    int (*fp)(int, int) = add;          // instancja dla <int, int>
    std::cout << fp(40, 2) << '\n';

    // Generyczna lambda jako "uniwersalny" algorytm
    auto printAll = [](const auto& container) {
        for (const auto& e : container) std::cout << e << ' ';
        std::cout << '\n';
    };
    printAll(std::vector<int>{1, 2, 3});
    printAll(std::vector<std::string>{"x", "y"});
}
```

**Wyjście:**

```text
5 3.5 abcd
42
1 2 3
x y
```

> **Ważne:** binder z `std::bind` **nie** konwertuje się na wskaźnik do funkcji, więc nie przekażemy go do API w stylu C (np. `qsort`, `atexit`). Bezstanowa lambda, także generyczna, się konwertuje.

### 5.3. `auto&&`, parametry wariadyczne i perfect forwarding

`auto&&` w parametrze lambdy to **referencja przekazująca** (_forwarding reference_), taka sama jak `T&&` w szablonie. Typ argumentu pobieramy przez `decltype(param)`.

```cpp
#include <iostream>
#include <string>
#include <utility>

void sink(const std::string& s) { std::cout << "l-wartość: " << s << '\n'; }
void sink(std::string&& s)      { std::cout << "r-wartość: " << s << '\n'; }

int area(int w, int h) { return w * h; }
double area(double r)  { return 3.0 * r * r; }

// "Podniesienie" zbioru przeciążeń do jednego obiektu (makro dla wygody)
#define LIFT(f) [](auto&&... args) -> decltype(auto) { \
        return f(std::forward<decltype(args)>(args)...); }

int main() {
    auto forwardToSink = [](auto&& s) { sink(std::forward<decltype(s)>(s)); };
    std::string name = "Ala";
    forwardToSink(name);                 // l-wartość
    forwardToSink(std::string("Ola"));   // r-wartość

    // Lambda wariadyczna
    auto sumAll = [](auto... xs) { return (xs + ... + 0); };   // fold expression (C++17)
    std::cout << sumAll(1, 2, 3, 4) << '\n';

    // Cały zbiór przeciążeń "area" jako jeden obiekt: bind tego nie potrafi
    auto anyArea = LIFT(area);
    std::cout << anyArea(3, 4) << ' ' << anyArea(1.0) << '\n';
}
```

**Wyjście:**

```text
l-wartość: Ala
r-wartość: Ola
10
12 3
```

### 5.4. Init-capture (C++14): przenoszenie do domknięcia

Init-capture pozwala utworzyć w domknięciu nowe pole zainicjalizowane dowolnym wyrażeniem, w tym `std::move`. W C++11 nie dało się przenieść obiektu do lambdy i jedynym obejściem był właśnie `std::bind` (§6.9).

```cpp
#include <iostream>
#include <memory>
#include <vector>

int main() {
    auto data = std::make_unique<std::vector<int>>(std::vector<int>{1, 2, 3});

    auto sizeOf = [d = std::move(data)] { return d->size(); };   // przeniesienie unique_ptr
    std::cout << sizeOf() << ' ' << (data == nullptr) << '\n';

    auto counter = [n = 0]() mutable { return ++n; };            // nowe pole, bez zmiennej zewnętrznej
    counter();
    counter();
    std::cout << counter() << '\n';
}
```

**Wyjście:**

```text
3 1
3
```

### 5.5. C++20: lambdy z listą parametrów szablonu i z konceptami

`auto` nie pozwala nazwać typu ani wymusić, by dwa parametry miały **ten sam** typ. C++20 dodaje jawną listę parametrów szablonu `[]<typename T>(...)` i skrócony zapis z konceptami (`std::integral auto x`).

```cpp
#include <concepts>
#include <iostream>
#include <vector>

int main() {
    // Ten sam typ obu argumentów
    auto maxOf = []<typename T>(T a, T b) { return a < b ? b : a; };
    std::cout << maxOf(3, 7) << ' ' << maxOf(2.5, 1.5) << '\n';
    // maxOf(3, 7.5);   // BŁĄD: T nie da się wydedukować jednoznacznie

    // Dostęp do typu elementu kontenera
    auto firstOr = []<typename T>(const std::vector<T>& v, T def) {
        return v.empty() ? def : v.front();
    };
    std::cout << firstOr(std::vector<int>{}, -1) << ' ' << firstOr(std::vector<int>{9}, -1) << '\n';

    // Koncepty w skróconej składni
    auto half = [](std::integral auto x) { return x / 2; };
    std::cout << half(9) << '\n';
    // half(9.0);       // BŁĄD: double nie spełnia std::integral
}
```

**Wyjście:**

```text
7 2.5
-1 9
4
```

### 5.6. Krótko o nowszych możliwościach

- **C++17:** lambdy mogą być `constexpr` (niejawnie, jeśli spełniają wymagania), przechwytywanie `*this` przez kopię (`[*this]`).
- **C++20:** bezstanowe lambdy dają się domyślnie konstruować i przypisywać, lambdy mogą występować w kontekstach nieewaluowanych (`decltype([]{})`), pakiety w init-capture (`[...xs = std::move(xs)]`).
- **C++23:** `static operator()` (`[](int x) static { ... }`) i _deducing this_ (`[](this auto&& self, int n)`), co pozwala na rekurencyjne lambdy.

---

## 6. `std::bind` vs lambdy: różnice i pułapki

### 6.1. Tabela zbiorcza

| Kryterium                               | `std::bind`                                                                                       | Lambda (generyczna)                                           |
| --------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| Dostępność                              | C++11 (wcześniej TR1/Boost)                                                                       | lambdy C++11, generyczne C++14                                |
| Czytelność                              | niska przy złożonych wyrażeniach (`_1`, `_2`, zagnieżdżenia)                                      | zwykły kod C++                                                |
| Funkcje przeciążone / szablony          | wymaga `static_cast` / jawnych argumentów szablonu                                                | działa naturalnie                                             |
| Argumenty domyślne                      | **niedostępne** (bind widzi tylko wskaźnik do funkcji)                                            | dostępne                                                      |
| Moment obliczenia związanych argumentów | **przy tworzeniu bindera**                                                                        | przy każdym wywołaniu (ciało lambdy)                          |
| Nadmiarowe argumenty wywołania          | po cichu ignorowane                                                                               | błąd kompilacji                                               |
| Przechowywanie                          | zawsze kopia lub przeniesienie, referencja tylko przez `std::ref`                                 | jawny wybór: `[x]`, `[&x]`, `[x = expr]`                      |
| Typy move-only jako argument funkcji    | binder przekazuje je jako l-wartość, więc wywołanie z parametrem przez wartość się nie skompiluje | `[p = std::move(p)]() mutable { f(std::move(p)); }`           |
| Zagnieżdżone wywołania                  | specjalna, łatwa do przeoczenia semantyka                                                         | zwykłe wywołanie w ciele                                      |
| Krótkie wartościowanie (`&&`, `\|\|`)   | brak (wszystko to argumenty)                                                                      | zachowane                                                     |
| Konwersja do wskaźnika do funkcji       | nie                                                                                               | tak (dla lambd bez przechwyceń)                               |
| Rozmiar obiektu, inlining               | zwykle przechowuje wskaźnik do funkcji, co utrudnia inlining                                      | typ unikalny, wywołanie znane kompilatorowi, łatwo inlinowane |
| Komunikaty błędów                       | bardzo długie (szablony biblioteczne)                                                             | zwykle krótsze i trafniejsze                                  |
| `constexpr`                             | od C++20                                                                                          | od C++17                                                      |

Przejdźmy przez najważniejsze różnice na przykładach.

### 6.2. Moment obliczenia argumentów

```cpp
#include <functional>
#include <iostream>
#include <string>

int nextId() {
    static int id = 0;
    return ++id;
}
void report(int id, const std::string& msg) { std::cout << '#' << id << ' ' << msg << '\n'; }

int main() {
    using namespace std::placeholders;

    auto b = std::bind(report, nextId(), _1);                        // nextId() wywołane RAZ, teraz
    auto l = [](const std::string& m) { report(nextId(), m); };      // przy KAŻDYM wywołaniu

    b("bind A");
    b("bind B");
    l("lambda C");
    l("lambda D");

    // Jeśli w bind chcemy obliczać przy każdym wywołaniu, trzeba zagnieździć bind:
    auto b2 = std::bind(report, std::bind(nextId), _1);
    b2("bind E");
    b2("bind F");
}
```

**Wyjście:**

```text
#1 bind A
#1 bind B
#2 lambda C
#3 lambda D
#4 bind E
#5 bind F
```

Klasyczny przykład z literatury (S. Meyers): `std::bind(setAlarm, steady_clock::now() + 1h, _1)` ustawia alarm na godzinę **od utworzenia bindera**, a nie od jego wywołania. Lambda `[](Sound s){ setAlarm(steady_clock::now() + 1h, s); }` nie ma tego problemu.

### 6.3. Przeciążenia, szablony i argumenty domyślne

Przeciążenia i szablony pokazano w §4.4 i §4.7. Argumenty domyślne to osobny problem: `std::bind` dostaje **wskaźnik do funkcji**, a argumenty domyślne nie są częścią typu funkcji, więc znikają.

```cpp
#include <functional>
#include <iostream>
#include <string>

std::string connect(const std::string& host, int port = 80) {
    return host + ":" + std::to_string(port);
}

int main() {
    using namespace std::placeholders;

    // auto c1 = std::bind(connect, _1);       // BŁĄD przy wywołaniu: brakuje argumentu port
    auto c2 = std::bind(connect, _1, 80);      // trzeba powtórzyć wartość domyślną ręcznie
    auto c3 = [](const std::string& h) { return connect(h); };   // argument domyślny działa

    std::cout << c2("example.org") << '\n' << c3("example.org") << '\n';
}
```

**Wyjście:**

```text
example.org:80
example.org:80
```

### 6.4. Pułapka: niechciana „kompozycja” zagnieżdżonego bindera

Ponieważ `std::bind` **zawsze** wywołuje zagnieżdżone wyrażenia bind, nie da się po prostu przekazać bindera jako _wartości_ do funkcji wyższego rzędu.

```cpp
#include <functional>
#include <iostream>

template <typename F>
int applyTwice(F f, int x) { return f(f(x)); }

int main() {
    using namespace std::placeholders;
    auto inc = std::bind(std::plus<>{}, _1, 1);

    // auto bad = std::bind(applyTwice<decltype(inc)>, inc, _1);
    //   BŁĄD: bind najpierw WYWOŁA inc(x) i spróbuje przekazać int jako F

    // Obejście 1: opakować binder w std::function (to już nie jest wyrażenie bind)
    std::function<int(int)> incF = inc;
    auto ok1 = std::bind(applyTwice<std::function<int(int)>>, incF, _1);

    // Obejście 2 (zalecane): lambda
    auto ok2 = [inc](int x) { return applyTwice(inc, x); };

    std::cout << ok1(10) << ' ' << ok2(10) << '\n';
    std::cout << std::is_bind_expression_v<decltype(inc)> << ' '
              << std::is_bind_expression_v<decltype(incF)> << '\n';
}
```

**Wyjście:**

```text
12 12
1 0
```

(Boost.Bind miał do tego funkcję `boost::protect`. Standard jej nie przejął.)

### 6.5. Typy move-only

```cpp
#include <functional>
#include <iostream>
#include <memory>

void consume(std::unique_ptr<int> p) { std::cout << "consume " << *p << '\n'; }
void peek(const std::unique_ptr<int>& p) { std::cout << "peek " << *p << '\n'; }

int main() {
    auto p1 = std::make_unique<int>(42);
    auto b = std::bind(consume, std::move(p1));  // utworzenie bindera: OK (binder jest move-only)
    // b();   // BŁĄD: związany argument jest przekazywany jako l-wartość,
    //        //       a unique_ptr nie da się skopiować do parametru przez wartość

    auto b2 = std::bind(peek, std::make_unique<int>(7));   // przez const& działa
    b2();

    // Lambda: pełna kontrola nad przenoszeniem
    auto l = [q = std::make_unique<int>(8)]() mutable { consume(std::move(q)); };
    l();
}
```

**Wyjście:**

```text
peek 7
consume 8
```

### 6.6. Nadmiarowe argumenty i diagnostyka błędów

`std::bind(f, 1, 2)(10, 20, 30)` kompiluje się i ignoruje argumenty. Pomyłka w liczbie argumentów (np. przy zmianie sygnatury callbacku) może więc przejść niezauważona. Gdy natomiast coś się nie zgadza z typami, kompilator zgłasza błąd głęboko w implementacji `std::_Bind<...>::operator()`, często w kilkudziesięciu liniach o instancjach szablonów. Błąd w lambdzie wskazuje zwykle konkretną linię jej ciała.

### 6.7. Wydajność i rozmiar obiektu

Binder utworzony z **wskaźnika do funkcji** przechowuje ten wskaźnik jako pole. Wywołanie idzie przez wskaźnik, a kompilator może (choć nie musi) zamienić je na wywołanie bezpośrednie i wstawić kod (_inlining_). Lambda ma unikalny typ, w którym wywoływana funkcja jest znana statycznie, więc inlining jest prosty i niemal zawsze następuje. Różnicę widać już w rozmiarze obiektów:

```cpp
#include <cstdio>
#include <functional>

int add(int a, int b) { return a + b; }

int main() {
    using namespace std::placeholders;
    auto b = std::bind(add, _1, 10);
    auto l = [](int x) { return add(x, 10); };
    auto lc = [k = 10](int x) { return add(x, k); };
    std::function<int(int)> f = b;

    std::printf("bind: %zu, lambda: %zu, lambda z przechwyceniem: %zu, std::function: %zu\n",
                sizeof(b), sizeof(l), sizeof(lc), sizeof(f));
    std::printf("%d %d %d %d\n", b(1), l(1), lc(1), f(1));
}
```

**Wyjście** (GCC 13 / libstdc++, x86-64; wartości zależą od implementacji):

```text
bind: 16, lambda: 1, lambda z przechwyceniem: 4, std::function: 32
11 11 11 11
```

Binder trzyma 8-bajtowy wskaźnik i `int` (z wyrównaniem), lambda bez przechwyceń jest pustą klasą, a `std::function` dodaje wymazywanie typu (_type erasure_) i wywołanie pośrednie. Przy optymalizacji (`-O2`) proste bindery często bywają zoptymalizowane do tego samego kodu co lambda. Nie ma jednak takiej gwarancji, więc w kodzie krytycznym wydajnościowo trzeba mierzyć.

### 6.8. Czytelność: to samo zadanie dwa razy

Zadanie: policz elementy `x`, dla których `lo <= x * factor < hi`.

```cpp
#include <algorithm>
#include <functional>
#include <iostream>
#include <vector>

int main() {
    using namespace std::placeholders;
    std::vector<int> v{1, 2, 3, 4, 5, 6};
    int factor = 3, lo = 6, hi = 15;

    auto scaled = std::bind(std::multiplies<>{}, _1, factor);
    auto viaBind = std::count_if(v.begin(), v.end(),
        std::bind(std::logical_and<>{},
                  std::bind(std::greater_equal<>{}, scaled, lo),
                  std::bind(std::less<>{}, scaled, hi)));

    auto viaLambda = std::count_if(v.begin(), v.end(), [=](int x) {
        int s = x * factor;
        return lo <= s && s < hi;
    });

    std::cout << viaBind << ' ' << viaLambda << '\n';
}
```

**Wyjście:**

```text
3 3
```

Obie wersje są poprawne. Wersja z lambdą da się jednak przeczytać na głos jednym zdaniem.

### 6.9. Gdzie `std::bind` miał przewagę i dlaczego C++14 ją odebrał

W C++11 `std::bind` umiał dwie rzeczy, których lambdy nie umiały:

1. **Polimorficzny operator wywołania.** `std::bind(std::plus<>{}, _1, 1)` (analogicznie z własnym szablonowym funktorem) przyjmuje argumenty dowolnego typu, bo binder ma szablonowy `operator()`. Lambda C++11 miała parametry o ustalonych typach. **C++14:** generyczne lambdy `[](auto x) { ... }`.
2. **Przeniesienie obiektu do „domknięcia”.** W C++11 lambda przechwytywała tylko przez kopię lub referencję. Obejście (opisane przez S. Meyersa) wyglądało tak:

   ```cpp
   std::vector<double> data = /* ... duży wektor ... */;
   // C++11: emulacja "move capture" przez bind
   auto f = std::bind([](const std::vector<double>& d) { /* użyj d */ }, std::move(data));
   // C++14: init-capture
   auto g = [d = std::move(data)] { /* użyj d */ };
   ```

Od C++14 nie ma więc sytuacji, w której `std::bind` potrafi coś, czego nie potrafi lambda. Stąd popularna rekomendacja _„Prefer lambdas to std::bind”_ (S. Meyers, _Effective Modern C++_, Item 34).

### 6.10. Kiedy `std::bind` nadal można spotkać lub uzasadnić?

- **Utrzymanie kodu C++11** (i starszych bibliotek opartych na Boost.Bind/TR1).
- Bardzo proste przypadki „przypnij metodę do obiektu”, np. `std::bind(&Widget::onClick, this, _1)` w kodzie GUI. Dziś lepiej pasuje do nich `std::bind_front(&Widget::onClick, this)` (C++20).
- Gdy przestawienie argumentów (`_2, _1`) jest jedyną operacją, a zespół jest przyzwyczajony do tego zapisu. To kwestia stylu, nie możliwości.

---

## 7. Następcy: `std::bind_front` i `std::bind_back`

`std::bind_front` (C++20) i `std::bind_back` (C++23) zaprojektowano jako **prostsze i bezpieczniejsze zamienniki `std::bind`** w najczęstszym przypadku, czyli wiązaniu początkowych lub końcowych argumentów:

- `std::bind_front(f, a, b)(x, y)` ≡ `std::invoke(f, a, b, x, y)`
- `std::bind_back(f, a, b)(x, y)` ≡ `std::invoke(f, x, y, a, b)`

Różnice względem `std::bind`:

- **brak placeholderów**, więc nie da się dowolnie przestawiać argumentów,
- **brak specjalnego traktowania** zagnieżdżonych wyrażeń bind i `std::reference_wrapper` (referencja jest przekazywana dalej jako `reference_wrapper`, który zwykle niejawnie konwertuje się do `T&`),
- **perfect forwarding** argumentów wywołania i zachowanie specyfikacji `noexcept`,
- **nadmiarowe argumenty nie są ignorowane**, więc dają błąd kompilacji,
- argumenty związane nadal są **kopiowane lub przenoszone** (referencja tylko przez `std::ref`/`std::cref`),
- funkcje są `constexpr`.

```cpp
#include <functional>
#include <iostream>
#include <string>

int minus(int a, int b) { return a - b; }

struct Account {
    std::string owner;
    double balance;
    void deposit(double amount) { balance += amount; }
};

int main() {
    auto fiftyMinus = std::bind_front(minus, 50);        // minus(50, x)
    auto minusOne   = std::bind_back(minus, 1);          // minus(x, 1)    (C++23)
    std::cout << fiftyMinus(8) << ' ' << minusOne(8) << '\n';

    Account acc{"Ania", 100};
    auto dep = std::bind_front(&Account::deposit, &acc); // wzorzec "metoda + this"
    dep(23);
    std::cout << acc.balance << '\n';

    auto greet = std::bind_front([](const std::string& g, const std::string& n) {
        return g + ", " + n + "!";
    }, "Hej");
    std::cout << greet("Ola") << '\n';

    // fiftyMinus(1, 2);   // BŁĄD: za dużo argumentów (std::bind by je zignorował)
}
```

**Wyjście:**

```text
42 7
123
Hej, Ola!
```

---

## 8. Ściąga: tłumaczenie `std::bind` na lambdę

| `std::bind`                                       | Lambda                                                         |
| ------------------------------------------------- | -------------------------------------------------------------- |
| `std::bind(f, _1, 10)`                            | `[](auto&& x) { return f(std::forward<decltype(x)>(x), 10); }` |
| `std::bind(f, _2, _1)`                            | `[](auto&& a, auto&& b) { return f(b, a); }`                   |
| `std::bind(f, x, _1)` _(kopia `x` w chwili bind)_ | `[x](auto&& a) { return f(x, a); }`                            |
| `std::bind(f, std::ref(x), _1)`                   | `[&x](auto&& a) { return f(x, a); }`                           |
| `std::bind(f, std::bind(g, _1))`                  | `[](auto&& a) { return f(g(a)); }`                             |
| `std::bind(&C::m, &obj, _1)`                      | `[&obj](auto&& a) { return obj.m(a); }`                        |
| `std::bind(&C::m, _1, 5)`                         | `[](auto& o) { return o.m(5); }` _(dla wskaźnika: `o->m(5)`)_  |
| `std::bind(&C::field, _1)`                        | `[](auto& o) -> auto& { return o.field; }`                     |
| `std::bind<int>(f, _1)`                           | `[](auto&& a) -> int { return f(a); }`                         |
| `std::bind(f, std::move(big))`                    | `[b = std::move(big)] { return f(b); }`                        |

_(W tabeli dla zwięzłości pominięto `std::forward` w kilku wierszach. W kodzie generycznym, gdy argument ma być przekazany dalej, należy go użyć tak jak w pierwszym wierszu.)_

---

## 9. Bibliografia

1. cppreference.com, _std::bind_. https://en.cppreference.com/cpp/utility/functional/bind
   _(Podczas przygotowywania materiałów strona pod tym adresem nie odpowiadała. Treść, w tym strony `std::placeholders`, `std::is_placeholder` i `std::bind_front`/`std::bind_back`, zweryfikowano na kopiach lustrzanych dokumentacji cppreference, m.in. https://manpages.opensuse.org/Tumbleweed/stdman/std::bind.3.en.html oraz https://www.fi.muni.cz/~xvaclav/cppreference/en/cpp/utility/functional/is_placeholder.html.)_
2. cplusplus.com, _std::bind (function template)_. https://cplusplus.com/reference/functional/bind/
3. GeeksforGeeks, _Working and Examples of bind() in C++ STL_. https://www.geeksforgeeks.org/cpp/working-and-examples-of-bind-in-cpp-stl/
4. GeeksforGeeks, _Bind function and placeholders in C++_. https://www.geeksforgeeks.org/cpp/bind-function-placeholders-c/
5. CodeSignal Learn, _Designing Higher-Order Functions in C++: std::bind and Its Alternatives_. https://codesignal.com/learn/courses/designing-higher-order-functions-in-cpp/lessons/stdbind-and-its-alternatives
6. cppscripts.com, _C++ std::bind_. https://cppscripts.com/cpp-stdbind
7. Microsoft Learn, _&lt;functional&gt; functions_ (bind, mem_fn, bind1st, bind2nd, ptr_fun, invoke). https://learn.microsoft.com/en-us/cpp/standard-library/functional-functions?view=msvc-170
8. cplusplus.com, _std::placeholders_. https://cplusplus.com/placeholders
9. cppreference.com (kopia lustrzana), _std::bind_front, std::bind_back_. https://www.fi.muni.cz/~xvaclav/cppreference/en/cpp/utility/functional/bind_front.html
10. S. Meyers, _Effective Modern C++: 42 Specific Ways to Improve Your Use of C++11 and C++14_, O'Reilly, 2014. Item 32 („Use init capture to move objects into closures”) i Item 34 („Prefer lambdas to std::bind”).
11. F. Vali, H. Sutter, D. Abrahams, _N3649: Generic (Polymorphic) Lambda Expressions (Revision 3)_, 2013 (propozycja generycznych lambd przyjęta do C++14).
12. T. Kamiński, _P0356: Simplified partial function application_ (propozycja `std::bind_front`, C++20).
13. B. Revzin, _P2387: Pipe support for user-defined range adaptors_ (wprowadza `std::bind_back`, C++23).
