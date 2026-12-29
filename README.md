# CP Competitive Programming

[English](#english) | [Русский](#русский)

## English

A collection of C++17 competitive programming patterns and reference implementations.
The repository focuses on recognizing when a pattern is useful, not only on showing
the final algorithm.

### Quick start

```bash
cmake -S . -B build
cmake --build build -j

# Executables are named from their source directory:
./build/bin/prefix-sum
./build/bin/sortings_bubble
```

Sample inputs are in `prefix-sum/input.txt` and `sortings/bubble/input.txt`.
Programs read from standard input and write to standard output.

### Repository map

| Pattern / utility | Location | Typical use |
|---|---|---|
| Prefix sums | [`prefix-sum/`](prefix-sum/) | Many sum/count queries on a static array |
| Bubble sort | [`sortings/bubble/`](sortings/bubble/) | Teaching, very small arrays, adjacent-swap answers |
| Profiler | [`pkg/`](pkg/) | Basic runtime, allocation, memory, thread, and trace reporting |
| CMake targets | [`CMakeLists.txt`](CMakeLists.txt) | Builds each first-level source directory as one executable |

---

### 1. Prefix sums

**Implementation:** [`prefix-sum/PrefixSum.cpp`](prefix-sum/PrefixSum.cpp)

#### Core idea

Build `prefix[i]` as the sum of the first `i` source elements. For an inclusive
0-based range `[l, r]`:

```cpp
prefix[r + 1] - prefix[l]
```

The build is paid once and every later range query is constant time.

#### Use it when

- There are multiple sum or count queries over a static array.
- The array is not changed between queries.
- You need sums of subarrays, 2D submatrices, or counts of values satisfying
  a predicate represented as `0/1`.
- The task uses phrases such as "range sum", "prefix", "cumulative sum",
  "static array", or "sum on a segment".
- Memory of `O(n)` is acceptable and overflow is controlled by using
  `long long` or an appropriate wider type.

#### Do not use it when

- There is only one range query. A direct scan is simpler and has no build cost.
- Updates and sum queries are mixed. Use a Fenwick tree or segment tree.
- Updates and queries are 2D. Use a 2D Fenwick tree or 2D segment tree.
- Values or sums can overflow the chosen integer type.
- The original array is only needed once and `O(n)` memory would be wasteful.

#### Limits and invariants

| Operation | Time | Extra space |
|---|---:|---:|
| Build prefix array | `O(n)` | `O(n)` |
| One range query | `O(1)` | `O(1)` |
| `q` queries | `O(n + q)` | `O(n)` |

- Keep the prefix length at `n + 1` and keep `prefix[0] = 0`.
- `l` and `r` must satisfy `0 <= l <= r < n`.
- Convert 1-based input indices to 0-based indices explicitly.
- The implementation does not perform bounds or overflow checks. These should
  be guaranteed by the problem and/or verified in debugging code.
- Range sums are not suitable for non-associative operations such as selecting
  a minimum or maximum; prefix sums require additive or 0/1 indicator values.

#### Variations

- **Fixed range count:** store `1` for matching elements and `0` otherwise.
- **Subarray sum:** compute the prefix difference.
- **Submatrix sum:** maintain a 2D prefix table and use four-corner
  inclusion-exclusion.
- **Difference array:** the inverse pattern for applying many range updates
  and reading the result once or infrequently.

---

### 2. Bubble sort

**Implementation:** [`sortings/bubble/Bubble.cpp`](sortings/bubble/Bubble.cpp)

#### Core idea

Repeatedly compare adjacent elements and swap an inverted pair. After each pass,
at least one more element is in its final position. The `swapped` flag stops the
algorithm early when no swaps occur.

#### Use it when

- The input is very small and a simple implementation is more important than
  throughput.
- A problem explicitly counts adjacent swaps required to sort an array.
- The array is nearly sorted and early exit may make it finish faster.
- The exercise requires implementing sorting manually.
- Stability matters and a custom comparator is sufficient.

#### Do not use it when

- `n` is large and the problem only requires the sorted result.
- `n` is typically around `10^5` or higher.
- You need a strict worst-case guarantee of `O(n log n)`.
- The answer requires fast comparisons, general sorting, or non-elementary
  data access. Use `std::sort` or a well-established sorting algorithm.
- You need to count inversions on a large array. Bubble-sort passes are not
  efficient; use Fenwick tree, merge sort, or another inversion-counting method.

#### Limits and invariants

| Case | Time | Extra space |
|---|---:|---:|
| Already sorted | `O(n)` | `O(1)` |
| Average | `O(n^2)` | `O(1)` |
| Reverse or worst order | `O(n^2)` | `O(1)` |

- Adjacent swaps are also the number of inversions for the source array.
- The implementation is stable because equal elements are not swapped.
- It sorts in place.
- The `swapped` flag changes the best case from `O(n^2)` to `O(n)`.
- Its implementation needs a strict comparator for ascending or descending order.
- It is mainly useful for educational, small-input, or adjacent-swap problems;
  production and competitive solutions should usually prefer `std::sort`.

---

### 3. Supporting patterns

#### Fast input/output and output buffering

Both solutions disable C++ stream synchronization and untie `cin` from `cout`.
They use `std::ostringstream` to buffer multiple output lines.

Use it for large result sequences and normal CP I/O. Do not mix buffered C I/O
(`scanf`/`printf`) and C++ streams in a way that relies on a shared ordering.

#### Type-width discipline

The examples use `long long` for array values and sums. Prefix sums and adjacent
swaps should use a width that covers the maximum possible result. `int` is enough
only when every intermediate and final value is guaranteed to fit.

#### Custom comparators

The bubble-sort helper accepts a comparator instead of a fixed `<` or `>` rule.
This makes one implementation reusable for ascending, descending, and custom
ordering.

Use comparator/sort patterns when the ordering rule is part of the problem.
Keep the comparator strict and deterministic: equal elements must not be
classified as greater or smaller.

#### Compile-time container check

The bubble-sort template includes `typename Collection::size_type` as a
compile-time requirement. It rejects types without a standard container-style
`size_type` during overload resolution.

This is a guard for a reusable template, not a runtime size check. It does not
validate comparability, swapping support, or range correctness.

#### Early exit

Bubble sort runs no more passes after `swapped` stays false. Use this pattern
when an operation can prove a complete or settled state. Do not infer correctness
from a step that only fixes part of the state.

#### Profiling and trace output

The [`pkg` profiler](pkg/) reports elapsed time, allocated bytes, live heap,
allocation count, peak RSS, thread count, and optional debug traces.

`pkg::StartProfiling()` begins the measurement and `pkg::StopProfiling()` prints
it to `stderr`. `pkg::Trace()` gates `pkg::Debug(...)` calls.

Use profiling on local testing and for finding hot paths. Do not leave profiler
tracing or high-volume debug output in time-limited submissions; keep the
separate trace stream out of the required stdout answer and treat external
platform measurements as the final authority.

### Build details

- C++ standard: C++17.
- CMake minimum: 3.16.
- Default build type: `Release`.
- CMake creates static library `pkg`.
- `pkg` is linked into executable targets.
- Source directories beneath the repository become targets, except `pkg`,
  `build`, `.git`, `.run-cache`, and `examples`.

---

## Русский

Коллекция паттернов и справочных реализаций для спортивного программирования на C++17.
Основной акцент сделан на распознавания задачи и границы применимости каждого
паттерна.

### Быстрый старт

```bash
cmake -S . -B build
cmake --build build -j

# Исполняемые файлы названы по каталогам с исходниками:
./build/bin/prefix-sum
./build/bin/sortings_bubble
```

Пример входных данных находится в `prefix-sum/input.txt` и
`sortings/bubble/input.txt`. Программы читают из стандартного ввода и пишут в
стандартный вывод.

### Карта репозитория

| Паттерн / утилита | Расположение | Когда применять |
|---|---|---|
| Префиксные суммы | [`prefix-sum/`](prefix-sum/) | Много запросов суммы/количества по статическому массиву |
| Сортировка пузырьком | [`sortings/bubble/`](sortings/bubble/) | Обучение, очень маленькие массивы, ответ через обмен соседей |
| Профилировщик | [`pkg/`](pkg/) | Время, память, аллокации, потоки и отладочные трассы |
| Сборка CMake | [`CMakeLists.txt`](CMakeLists.txt) | Собирает каждый каталог первого уровня как исполняемый файл |

---

### 1. Префиксные суммы

**Реализация:** [`prefix-sum/PrefixSum.cpp`](prefix-sum/PrefixSum.cpp)

#### Идея

`prefix[i]` хранит сумму первых `i` элементов исходного массива. Для включительного
отрезка `[l, r]` с нулевой нумерацией индексов используется разность:

```cpp
prefix[r + 1] - prefix[l]
```

Массив префиксов строится один раз, а каждый последующий запрос выполняется за
константное время.

#### Когда использовать

- Есть много запросов суммы или количества значений на статическом массиве.
- Массив не изменяется между запросами.
- Нужны суммы подотрезков, двумерных подматриц или количества элементов,
  удовлетворяющих предикату, представленного как индикаторы `0/1`.
- В условии встречаются слова «range sum», «prefix», «cumulative sum»,
  «static array» или «сумма на отрезке».
- Дополнительная память `O(n)` допустима, а переполнение контролируется выбором
  `long long` или другого подходящего типа.

#### Когда не использовать

- Есть только один запрос отрезка. Прямой проход проще и не требует предобработки.
- Запросы суммы смешаны с изменением элементов. Нужны дерево Фенвика или
  дерево отрезков.
- Обновления и запросы относятся к двумерному массиву. Нужны двумерный
  Fenwick tree или двумерное дерево отрезков.
- Значения или промежуточные суммы могут выйти за пределы выбранного типа.
- Массив нужен только для однократной обработки, а память `O(n)` не оправдана.

#### Ограничения и инварианты

| Операция | Время | Доп. память |
|---|---:|---:|
| Построение префиксов | `O(n)` | `O(n)` |
| Один запрос | `O(1)` | `O(1)` |
| `q` запросов | `O(n + q)` | `O(n)` |

- Длина массива префиксов должна быть `n + 1`, а `prefix[0] = 0`.
- Индексы должны удовлетворять `0 <= l <= r < n`.
- Для индексов с единицы переводите границы в нумерацию с нуля явно.
- Реализация не проверяет границы и переполнение. Это гарантируется условием
  задачи или проверяется отдельно в отладочном коде.
- Префиксные суммы не подходят для неассоциативных операций вроде поиска минимума
  или максимума.

#### Варианты

- **Количество подходящих элементов:** записываем `1` для подходящих элементов
  и `0` для остальных.
- **Сумма подотрезка:** разность значений префикса.
- **Сумма подматрицы:** двумерный префикс с формулой включения-исключения для
  четырёх углов.
- **Массив разностей:** обратный паттерн для многих обновлений на отрезках и
  однократного чтения результата.

---

### 2. Сортировка пузырьком

**Реализация:** [`sortings/bubble/Bubble.cpp`](sortings/bubble/Bubble.cpp)

#### Идея

На каждом проходе соседние элементы сравниваются и меняются местами при нарушении
порядка. После прохода как минимум один элемент оказывается на окончательной
позиции. Флаг `swapped` останавливает алгоритм, если обменов не произошло.

#### Когда использовать

- Входной массив очень маленький и простота важнее производительности.
- В задаче явно требуется посчитать обмены соседних элементов.
- Массив почти отсортирован и ранняя остановка может ускорить результат.
- Учебная задача требует реализовать сортировку вручную.
- Нужна устойчивость и достаточно переданного компаратора.

#### Когда не использовать

- `n` велик и задача лишь просит отсортировать массив.
- Ограничение обычно от `10^5` и выше.
- Нужна строгая гарантия худшей сложности `O(n log n)`.
- Требуется быстрая общая сортировка или произвольный порядок. Используйте
  `std::sort` или другой проверенный алгоритм сортировки.
- Нужно подсчитать инверсии в большом массиве. Проходы пузырька неэффективны;
  используйте дерево Фенвика, сортировку слиянием или другой метод подсчёта.

#### Ограничения и инварианты

| Случай | Время | Доп. память |
|---|---:|---:|
| Уже отсортирован | `O(n)` | `O(1)` |
| Средний | `O(n^2)` | `O(1)` |
| Обратный или худший порядок | `O(n^2)` | `O(1)` |

- Число обменов соседних элементов равно числу инверсий исходного массива.
- Реализация устойчивая: равные элементы не меняются местами.
- Сортировка выполняется на месте.
- Флаг `swapped` меняет лучший случай с `O(n^2)` на `O(n)`.
- Компаратор должен задавать строгий и детерминированный порядок.
- В соревнованиях этот алгоритм полезен прежде всего для учебных, маленьких или
  задач на обмен соседей; обычно вместо него используют `std::sort`.

---

### 3. Вспомогательные паттерны

#### Быстрый ввод/вывод и буферизация вывода

В решениях отключается синхронизация C++-потоков и привязка `cin` к `cout`.
Многострочный ответ собирается через `std::ostringstream`.

Применяйте при большом объёме вывода и стандартном CP-I/O. Не смешивайте в одном
фрагменте буферизованные потоки C (`scanf`/`printf`) и C++-потоки с предположением
об общем порядке вывода.

#### Разрядность типов

В примерах для значений и сумм используется `long long`. Для префиксных сумм и
сортировки тип должен покрывать максимальный промежуточный и итоговый результат.
`int` достаточен только при доказанной гарантии отсутствия переполнения.

#### Кастомные компараторы

Сортировка принимает компаратор извне вместо жёстко заданного `<` или `>`. Одна
реализация может использоваться для возрастания, убывания и произвольного порядка.

Компаратор должен быть строгим и детерминированным: равные элементы не должны
объявляться ни большими, ни меньшими друг друга.

#### Проверка контейнера на этапе компиляции

Шаблон пузырьковой сортировки использует `typename Collection::size_type` как
требование времени компиляции. Типы без `size_type` будут отклонены при выборе
перегрузки.

Это проверка повторно используемого шаблона, а не проверка размера во время
выполнения. Она не проверяет поддержку сравнения, обмена и корректность диапазона.

#### Ранняя остановка

Пузырьковая сортировка прекращает проходы, если флаг `swapped` остался ложным.
Используйте этот паттерн, если операция может доказать полный конечный или
устойчивый результат. Не считайте состояние завершённым по шагу, который исправил
только часть данных.

#### Профилирование и отладочные трассы

Профилировщик из [`pkg/`](pkg/) выводит время выполнения, суммарный объём
выделений, текущий heap, число аллокаций, peak RSS, число потоков и отладочные
трассы.

`pkg::StartProfiling()` начинает измерение, а `pkg::StopProfiling()` печатает
результат в `stderr`. `pkg::Trace()` управляет выводом `pkg::Debug(...)`.

Профилировщик полезен для локальной проверки и поиска горячих участков. Не оставляйте
трассировку или много отладочного вывода в сдаваемом решении: вывод трасс и требуемый
`stdout` должны быть разделены, а финальным ориентиром остаётся измерение платформы
проверяющей системы.

### Детали сборки

- Стандарт C++: C++17.
- Минимальная версия CMake: 3.16.
- Тип сборки по умолчанию: `Release`.
- CMake собирает статическую библиотеку `pkg`.
- Библиотека `pkg` линкуется с исполняемыми файлами.
- Каталоги исходников становятся таргетами, кроме `pkg`, `build`, `.git`,
  `.run-cache` и `examples`.
