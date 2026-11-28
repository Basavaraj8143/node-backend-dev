# Java Stream Methods — Intermediate & Terminal Operations

---

# Table of Contents

1. The Pipeline Idea
2. Intermediate Operations
3. Stateless vs Stateful Operations
4. Terminal Operations
5. Short-Circuiting Operations
6. Collectors: groupingBy & partitioningBy
7. Putting It Together
8. Quick Revision Summary
9. Interview Questions

---

# 1. The Pipeline Idea

```text
Source → Intermediate (lazy) → Intermediate (lazy) → Terminal (eager)
```

- **Intermediate** operations are **lazy** and return a new Stream
- A **terminal** operation triggers the whole pipeline and consumes the stream

All examples use this list:

```java
List<Integer> numbers = List.of(3, 5, 10, 13, 17, 11);
```

---

# 2. Intermediate Operations

## `filter()`: Keep Matching Elements

Takes a `Predicate`.

```java
numbers.stream()
       .filter(n -> n > 10)
       .toList();
// [13, 17, 11]
```

## `map()`: Transform Each Element

Takes a `Function`. One input → one output.

```java
numbers.stream()
       .map(n -> n * 2)
       .toList();
// [6, 10, 20, 26, 34, 22]
```

```java
List.of("java", "spring").stream()
    .map(String::toUpperCase)
    .toList();
// [JAVA, SPRING]
```

## `flatMap()`: Flatten Nested Structures

`map()` keeps the hierarchy. `flatMap()` flattens it into one level.

```java
List<List<Integer>> nested = List.of(
    List.of(1, 2),
    List.of(3, 4),
    List.of(5)
);

nested.stream()
      .map(List::stream)             // Stream<Stream<Integer>> (still nested)
      .toList();

nested.stream()
      .flatMap(List::stream)         // Stream<Integer>
      .toList();
// [1, 2, 3, 4, 5]
```

Splitting sentences into words:

```java
List.of("hello world", "java streams").stream()
    .flatMap(s -> Arrays.stream(s.split(" ")))
    .toList();
// [hello, world, java, streams]
```

```text
map:      [ [1,2], [3,4], [5] ]  →  [ [1,2], [3,4], [5] ]   (same shape)
flatMap:  [ [1,2], [3,4], [5] ]  →  [ 1, 2, 3, 4, 5 ]       (flattened)
```

## `sorted()`

Natural order, or pass a `Comparator`.

```java
numbers.stream().sorted().toList();
// [3, 5, 10, 11, 13, 17]

numbers.stream().sorted(Comparator.reverseOrder()).toList();
// [17, 13, 11, 10, 5, 3]
```

## `distinct()`: Remove Duplicates

Uses `equals()` / `hashCode()`.

```java
List.of(1, 2, 2, 3, 3, 3).stream()
    .distinct()
    .toList();
// [1, 2, 3]
```

## `limit()` and `skip()`

```java
numbers.stream().limit(3).toList();           // [3, 5, 10]       first 3
numbers.stream().skip(2).toList();            // [10, 13, 17, 11] skip first 2
numbers.stream().skip(2).limit(2).toList();   // [10, 13]         pagination
```

## `peek()`: Debugging

```java
numbers.stream()
       .peek(n -> System.out.println("Processing " + n))
       .filter(n -> n > 10)
       .toList();
```

Use it only for debugging, not for real logic.

---

# 3. Stateless vs Stateful Operations

| Type | Needs other elements? | Examples |
|------|----------------------|----------|
| **Stateless** | No. Each element handled independently | `filter`, `map`, `flatMap`, `peek` |
| **Stateful** | Yes. Must see **many/all** elements | `sorted`, `distinct`, `limit`, `skip` |

## `sorted()` Is a Barrier

Streams normally process **vertically** (one element through the whole pipeline). `sorted()` can't emit anything until it has seen **every** element.

```java
List.of(3, 1, 2).stream()
    .peek(n -> System.out.println("before " + n))
    .sorted()
    .forEach(n -> System.out.println("after " + n));
```

```text
before 3
before 1
before 2
after 1
after 2
after 3
```

All elements reach `sorted()` first, and only then flow downstream.

## `distinct()`

Remembers every value it has seen (via hashing) to drop duplicates, which is also stateful.

---

# 4. Terminal Operations

## `forEach()`

Performs an action on each element.

```java
numbers.stream().forEach(System.out::println);
```

## `collect()`: Accumulate into a Collection

Uses the `Collectors` utility class.

```java
List<Integer> list = numbers.stream()
        .filter(n -> n > 10)
        .collect(Collectors.toList());               // [13, 17, 11]

Set<Integer> set = numbers.stream()
        .collect(Collectors.toSet());

Map<String, Integer> map = Stream.of("apple", "fig", "kiwi")
        .collect(Collectors.toMap(s -> s, String::length));
// {apple=5, fig=3, kiwi=4}

String joined = Stream.of("a", "b", "c")
        .collect(Collectors.joining(", "));          // "a, b, c"
```

`toMap` throws `IllegalStateException` on duplicate keys unless you give a merge function:

```java
Collectors.toMap(String::length, s -> s, (a, b) -> a + "," + b)
```

## `reduce()`: Combine into One Value

```java
int sum = numbers.stream()
        .reduce(0, (a, b) -> a + b);        // 59
// or
int sum2 = numbers.stream().reduce(0, Integer::sum);   // 59
```

```text
identity 0 → 0+3 → 3+5 → 8+10 → 18+13 → 31+17 → 48+11 → 59
```

Without an identity it returns an `Optional` (the stream might be empty):

```java
Optional<Integer> max = numbers.stream().reduce(Integer::max);   // Optional[17]
```

## `count()`

Returns a **`long`**.

```java
long count = numbers.stream()
        .filter(n -> n > 10)
        .count();                            // 3
```

## Matching Operations (Return `boolean`)

```java
numbers.stream().anyMatch(n -> n > 15);     // true  (17)
numbers.stream().allMatch(n -> n > 2);      // true
numbers.stream().allMatch(n -> n > 5);      // false (3 and 5 fail)
numbers.stream().noneMatch(n -> n > 20);    // true
```

| Method | `true` when... |
|--------|---------------|
| `anyMatch` | **At least one** element matches |
| `allMatch` | **Every** element matches |
| `noneMatch` | **No** element matches |

## `min()` / `max()`

```java
numbers.stream().max(Integer::compare);     // Optional[17]
numbers.stream().min(Integer::compare);     // Optional[3]
```

---

# 5. Short-Circuiting Operations

They **stop early** once the answer is known, so the rest of the stream isn't processed.

| Operation | Stops when |
|-----------|-----------|
| `findFirst()` | First element found |
| `findAny()` | Any element found (useful with parallel streams) |
| `anyMatch()` | First match found |
| `allMatch()` | First non-match found |
| `noneMatch()` | First match found |
| `limit(n)` | n elements taken |

```java
Optional<Integer> first = numbers.stream()
        .filter(n -> n > 10)
        .findFirst();                       // Optional[13]
```

```text
3 → no, 5 → no, 10 → no, 13 → yes → STOP (17 and 11 never checked)
```

---

# 6. Collectors: groupingBy & partitioningBy

## `groupingBy()`: Group into a Map

Groups elements by a key function.

```java
Map<String, List<Integer>> byParity = numbers.stream()
        .collect(Collectors.groupingBy(n -> n % 2 == 0 ? "even" : "odd"));
// {odd=[3, 5, 13, 17, 11], even=[10]}   (map order may vary)
```

Group words by length:

```java
Map<Integer, List<String>> byLength = Stream.of("apple", "fig", "kiwi", "plum", "banana")
        .collect(Collectors.groupingBy(String::length));
// {3=[fig], 4=[kiwi, plum], 5=[apple], 6=[banana]}
```

With a downstream collector (count per group):

```java
Map<String, Long> counts = numbers.stream()
        .collect(Collectors.groupingBy(
            n -> n % 2 == 0 ? "even" : "odd",
            Collectors.counting()));
// {odd=5, even=1}
```

Grouping employees by department:

```java
Map<String, List<Employee>> byDept = employees.stream()
        .collect(Collectors.groupingBy(Employee::getDepartment));
```

## `partitioningBy()`: Split into Two Groups

Takes a `Predicate`. The map always has keys `true` and `false`.

```java
Map<Boolean, List<Integer>> parts = numbers.stream()
        .collect(Collectors.partitioningBy(n -> n > 10));
// {false=[3, 5, 10], true=[13, 17, 11]}
```

## groupingBy vs partitioningBy

| | `groupingBy` | `partitioningBy` |
|--|-------------|-----------------|
| Function | Any key function | A `Predicate` |
| Map keys | Any type, any number of groups | Only `true` / `false` |
| Empty group | Key absent | Key still present (empty list) |

---

# 7. Putting It Together

## Sum of Numbers Greater Than 10

```java
int sum = numbers.stream()
        .filter(n -> n > 10)            // [13, 17, 11]
        .mapToInt(Integer::intValue)    // IntStream (no boxing)
        .sum();                         // 41
```

`mapToInt()` converts to an `IntStream`, giving `sum()`, `average()`, and avoiding boxing overhead.

## Imperative vs Stream (Grouping)

```java
// Imperative
Map<String, List<Integer>> result = new HashMap<>();
for (int n : numbers) {
    String key = (n % 2 == 0) ? "even" : "odd";
    if (!result.containsKey(key)) {
        result.put(key, new ArrayList<>());
    }
    result.get(key).add(n);
}

// Stream
Map<String, List<Integer>> result2 = numbers.stream()
        .collect(Collectors.groupingBy(n -> n % 2 == 0 ? "even" : "odd"));
```

---

# 8. Quick Revision Summary

| Operation | Type | Purpose |
|-----------|------|---------|
| `filter` | Intermediate | Keep elements matching a predicate |
| `map` | Intermediate | Transform each element |
| `flatMap` | Intermediate | Transform and flatten nested streams |
| `sorted` | Intermediate (stateful) | Sort; waits for all elements |
| `distinct` | Intermediate (stateful) | Remove duplicates |
| `limit` / `skip` | Intermediate | Cap / bypass elements |
| `forEach` | Terminal | Perform an action |
| `collect` | Terminal | Gather into List/Set/Map |
| `reduce` | Terminal | Combine into a single value |
| `count` | Terminal | Number of elements (`long`) |
| `anyMatch` / `allMatch` / `noneMatch` | Terminal | Boolean checks |
| `findFirst` / `findAny` | Terminal | First/any element, short-circuits |

```text
Intermediate = lazy, returns Stream
Terminal     = eager, triggers pipeline, ends stream
Stateful     = sorted, distinct (need to see many elements)
```

---

# 9. Interview Questions

## Q1

What does it mean that intermediate operations are lazy?

**Answer:**

They don't run when called. They only describe the pipeline, and nothing executes until a terminal operation is invoked.

---

## Q2

`map()` vs `flatMap()`?

**Answer:**

`map()` transforms each element one-to-one and keeps the structure. `flatMap()` transforms each element into a stream and flattens all of them into a single stream, such as turning a list of lists into one list.

---

## Q3

What is a stateful intermediate operation?

**Answer:**

One that needs to see multiple or all elements before producing output, like `sorted()` and `distinct()`. Stateless operations like `filter` and `map` handle each element independently.

---

## Q4

Why does `sorted()` break the element-by-element flow?

**Answer:**

It must collect every element before it can emit the first sorted one, so all elements reach it before any moves further down the pipeline.

---

## Q5

How does `distinct()` work?

**Answer:**

It tracks elements already seen using hashing (`equals()`/`hashCode()`) and drops duplicates.

---

## Q6

`limit()` vs `skip()`?

**Answer:**

`limit(n)` keeps only the first n elements. `skip(n)` discards the first n elements. Together they enable pagination.

---

## Q7

What does `reduce()` do?

**Answer:**

Combines all elements into a single value using an accumulator function, such as `reduce(0, Integer::sum)` for a total. Without an identity it returns an `Optional`.

---

## Q8

What does `count()` return?

**Answer:**

A `long`, the number of elements in the stream.

---

## Q9

`anyMatch` vs `allMatch` vs `noneMatch`?

**Answer:**

`anyMatch` is true if at least one element matches, `allMatch` if all match, `noneMatch` if none match. All return a boolean and short-circuit.

---

## Q10

What are short-circuiting operations?

**Answer:**

Operations that can stop processing early, like `findFirst`, `findAny`, `anyMatch`, `allMatch`, `noneMatch`, and `limit`.

---

## Q11

`groupingBy()` vs `partitioningBy()`?

**Answer:**

`groupingBy()` groups by any key into a map with any number of groups. `partitioningBy()` splits by a predicate into exactly two groups, keyed `true` and `false`.

---

## Q12

Why use `mapToInt()` before `sum()`?

**Answer:**

`Stream<Integer>` has no `sum()`. `mapToInt()` produces an `IntStream` with `sum()` and `average()`, and avoids boxing overhead.

---

## Q13

What happens if `toMap()` encounters duplicate keys?

**Answer:**

It throws `IllegalStateException`. Provide a merge function as the third argument to resolve conflicts.
