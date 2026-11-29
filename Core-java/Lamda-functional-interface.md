# Java Lambdas, Functional Interfaces & Comparator

---

# Table of Contents

1. The Core Problem: Verbose OOP
2. The Comparator Example — Evolution of the Code
3. Functional Interfaces
4. Lambda Expressions
5. Target Typing
6. Built-in Functional Interfaces
7. Method References
8. Comparator Utilities
9. Quick Revision Summary
10. Interview Questions

---

# 1. The Core Problem: Verbose OOP

Java is **object-oriented**: every behavior must live inside a class and be called through an object.

For a simple task you must:

```text
1. Define a class
2. Create an object of it
3. Call a method on that object
```

That's a lot of ceremony for one line of logic.

Lambdas let you **pass behavior directly**, shifting Java toward functional programming.

---

# 2. The Comparator Example — Evolution of the Code

## The Student Class

```java
class Student {
    private final String name;
    private final int rollNo;
    private final double marks;

    public Student(String name, int rollNo, double marks) {
        this.name = name;
        this.rollNo = rollNo;
        this.marks = marks;
    }

    public String getName()   { return name; }
    public int getRollNo()    { return rollNo; }
    public double getMarks()  { return marks; }

    @Override
    public String toString() {
        return name + " (" + rollNo + ", " + marks + ")";
    }
}
```

```java
List<Student> students = new ArrayList<>(List.of(
    new Student("Ravi", 3, 82.5),
    new Student("Anita", 1, 91.0),
    new Student("Kiran", 2, 75.0)
));
```

Goal: sort by **name**, **roll number**, or **marks**.

`Comparator<T>` has one method: `int compare(T a, T b)`.

```text
negative  →  a comes BEFORE b
zero      →  equal
positive  →  a comes AFTER b
```

---

## Stage 1: Separate Classes (Cluttered)

```java
class SortByName implements Comparator<Student> {
    @Override
    public int compare(Student a, Student b) {
        return a.getName().compareTo(b.getName());
    }
}

class SortByMarks implements Comparator<Student> {
    @Override
    public int compare(Student a, Student b) {
        return Double.compare(a.getMarks(), b.getMarks());
    }
}
```

```java
Collections.sort(students, new SortByName());
```

One whole class per sorting strategy. Too much clutter.

---

## Stage 2: Anonymous Classes (Still Bulky)

No separate file/class, but the syntax is still heavy.

```java
Collections.sort(students, new Comparator<Student>() {
    @Override
    public int compare(Student a, Student b) {
        return a.getName().compareTo(b.getName());
    }
});
```

You're still creating an **object** just to carry **one method**.

---

## Stage 3: Lambda (Concise)

```java
Collections.sort(students, (a, b) -> a.getName().compareTo(b.getName()));
```

Or with `List.sort`:

```java
students.sort((a, b) -> a.getName().compareTo(b.getName()));
```

---

## Comparison

| Stage | Lines | Boilerplate |
|-------|-------|------------|
| Separate class | ~8 | High |
| Anonymous class | ~6 | Medium |
| **Lambda** | **1** | **None** |

## Different Criteria

```java
students.sort((a, b) -> a.getName().compareTo(b.getName()));       // by name
students.sort((a, b) -> Integer.compare(a.getRollNo(), b.getRollNo())); // by roll no
students.sort((a, b) -> Double.compare(b.getMarks(), a.getMarks()));    // by marks, descending
```

Prefer `Integer.compare` / `Double.compare` over `a - b`, which can overflow.

---

# 3. Functional Interfaces

A **functional interface** has **exactly one abstract method**.

```java
@FunctionalInterface
interface Greeting {
    void sayHello(String name);       // single abstract method
}
```

`Comparator` is one: its single abstract method is `compare`.

## Why Exactly One?

A lambda has **no method name**. Java must know which method it implements.

```text
One abstract method   →  unambiguous, lambda maps to it  ✓
Two abstract methods  →  which one does the lambda implement?  ❌
```

## `@FunctionalInterface`

Optional, but recommended. The compiler errors if the interface gets a second abstract method.

```java
@FunctionalInterface
interface Calculator {
    int calculate(int a, int b);
    // int extra();     // ❌ compile error: not a functional interface
}
```

## What Doesn't Count Toward the "One"

| Allowed in addition | Notes |
|---------------------|-------|
| `default` methods | Have a body |
| `static` methods | Have a body |
| Methods from `Object` (e.g., `equals`) | Why `Comparator` still qualifies even though it declares `equals` |

```java
@FunctionalInterface
interface Validator {
    boolean validate(String s);                          // the one abstract method

    default Validator and(Validator other) {             // default method OK
        return s -> validate(s) && other.validate(s);
    }
}
```

---

# 4. Lambda Expressions

A lambda is **behavior passed as a value**: a short, anonymous function.

## Syntax

```text
(parameters) -> expression
(parameters) -> { statements }
```

```java
Calculator add = (a, b) -> a + b;
System.out.println(add.calculate(3, 4));   // 7
```

## Syntax Variations

```java
// No parameters
Runnable r = () -> System.out.println("Running");

// One parameter: parentheses optional
Consumer<String> c = s -> System.out.println(s);

// Multiple parameters
Calculator mul = (a, b) -> a * b;

// Block body: needs `return` when it returns a value
Calculator safeDiv = (a, b) -> {
    if (b == 0) return 0;
    return a / b;
};

// Explicit types (optional)
Calculator sub = (int a, int b) -> a - b;
```

| Body | `return` keyword |
|------|-----------------|
| Single expression | Not needed |
| Block `{ ... }` | Required to return a value |

## Capturing Variables

A lambda can use local variables only if they're **effectively final** (never reassigned).

```java
int bonus = 5;
Calculator addBonus = (a, b) -> a + b + bonus;   // ✓ bonus not changed

int count = 0;
// Runnable r = () -> count++;    // ❌ count is modified, not effectively final
```

## Lambda vs Anonymous Class

| | Anonymous Class | Lambda |
|--|----------------|--------|
| Works with | Any class or interface | **Functional interfaces only** |
| `this` refers to | The anonymous object | The **enclosing** class |
| Creates a new class file | Yes | No (uses `invokedynamic`) |
| Syntax | Verbose | Concise |

---

# 5. Target Typing

Java **infers** the lambda's parameter types from the **context**, the interface type it's assigned to or passed into.

```java
Comparator<Student> byName =
    (a, b) -> a.getName().compareTo(b.getName());
//   ↑ ↑
//   Java knows these are Student, because the target type is Comparator<Student>
```

```java
students.sort((a, b) -> a.getName().compareTo(b.getName()));
//            sort() expects Comparator<Student> → a and b are Student
```

You didn't write `Student` anywhere. The compiler figured it out from the target type.

```text
Same lambda text, different target type → different meaning
```

```java
// (a, b) -> a + b  could be a BinaryOperator<Integer>, a BinaryOperator<String>, a Calculator...
// the target type decides
```

---

# 6. Built-in Functional Interfaces

Java ships ready-made ones in `java.util.function`.

| Interface | Method | Input → Output | Example |
|-----------|--------|---------------|---------|
| `Predicate<T>` | `boolean test(T)` | T → boolean | `n -> n > 10` |
| `Function<T,R>` | `R apply(T)` | T → R | `s -> s.length()` |
| `Consumer<T>` | `void accept(T)` | T → nothing | `s -> System.out.println(s)` |
| `Supplier<T>` | `T get()` | nothing → T | `() -> new ArrayList<>()` |
| `BiFunction<T,U,R>` | `R apply(T,U)` | (T,U) → R | `(a, b) -> a + b` |
| `UnaryOperator<T>` | `T apply(T)` | T → T | `s -> s.toUpperCase()` |
| `BinaryOperator<T>` | `T apply(T,T)` | (T,T) → T | `(a, b) -> a * b` |
| `Runnable` | `void run()` | nothing → nothing | `() -> doWork()` |
| `Comparator<T>` | `int compare(T,T)` | (T,T) → int | `(a, b) -> a - b` |

```java
Predicate<Integer> isEven = n -> n % 2 == 0;
Function<String, Integer> length = String::length;
Supplier<String> greeting = () -> "Hello";

System.out.println(isEven.test(4));        // true
System.out.println(length.apply("Java"));  // 4
System.out.println(greeting.get());        // Hello
```

These power Streams: `filter(Predicate)`, `map(Function)`, `forEach(Consumer)`.

---

# 7. Method References

A shorthand when a lambda **only calls an existing method**.

| Kind | Lambda | Method Reference |
|------|--------|-----------------|
| Static method | `s -> Integer.parseInt(s)` | `Integer::parseInt` |
| Instance method of a given object | `s -> System.out.println(s)` | `System.out::println` |
| Instance method of the parameter type | `s -> s.length()` | `String::length` |
| Constructor | `() -> new ArrayList<>()` | `ArrayList::new` |

```java
students.sort(Comparator.comparing(Student::getName));
```

---

# 8. Comparator Utilities

Modern Java makes lambdas for comparators mostly unnecessary.

## `Comparator.comparing()`

```java
students.sort(Comparator.comparing(Student::getName));
students.sort(Comparator.comparingInt(Student::getRollNo));
students.sort(Comparator.comparingDouble(Student::getMarks));
```

## `reversed()`

```java
students.sort(Comparator.comparingDouble(Student::getMarks).reversed());
// Anita (91.0), Ravi (82.5), Kiran (75.0)
```

## `thenComparing()`: Tie-Breakers

```java
students.sort(
    Comparator.comparingDouble(Student::getMarks).reversed()
              .thenComparing(Student::getName)
);
```

Sort by marks (high to low); equal marks are sorted by name.

## Results on the Sample Data

```text
By name:          Anita, Kiran, Ravi
By roll no:       Anita (1), Kiran (2), Ravi (3)
By marks (desc):  Anita (91.0), Ravi (82.5), Kiran (75.0)
```

## Null Handling

```java
Comparator.comparing(Student::getName, Comparator.nullsFirst(String::compareTo));
```

---

# 9. Quick Revision Summary

```text
Problem               → OOP needs a class + object just to pass one piece of logic
Functional interface  → exactly ONE abstract method (e.g., Comparator.compare)
Lambda                → (params) -> body, behavior as a value
Target typing         → compiler infers parameter types from the expected interface
Why one method        → no ambiguity about which method the lambda implements
```

| Evolution | Code |
|-----------|------|
| Class | `class SortByName implements Comparator<Student> { ... }` |
| Anonymous class | `new Comparator<Student>() { public int compare(...) { ... } }` |
| Lambda | `(a, b) -> a.getName().compareTo(b.getName())` |
| Method reference | `Comparator.comparing(Student::getName)` |

---

# 10. Interview Questions

## Q1

What is a functional interface?

**Answer:**

An interface with exactly one abstract method (it may also have default and static methods). Examples: `Runnable`, `Comparator`, `Predicate`.

---

## Q2

Why must a functional interface have only one abstract method?

**Answer:**

A lambda has no method name, so Java must know unambiguously which method it implements. With multiple abstract methods, that mapping would be impossible.

---

## Q3

What is a lambda expression?

**Answer:**

A concise, anonymous function that provides the implementation of a functional interface's single abstract method, with the syntax `(parameters) -> body`.

---

## Q4

What is target typing?

**Answer:**

The compiler infers a lambda's parameter types and meaning from the context, such as the interface type it's assigned to or passed into, so you needn't write the types.

---

## Q5

What does `@FunctionalInterface` do?

**Answer:**

It tells the compiler to verify the interface has exactly one abstract method, giving a compile error if someone adds another. It's optional but good practice.

---

## Q6

Lambda vs anonymous class?

**Answer:**

Anonymous classes can implement any interface or extend a class, and `this` refers to the anonymous object. Lambdas work only with functional interfaces, are concise, and `this` refers to the enclosing class.

---

## Q7

What does `compare(a, b)` return?

**Answer:**

A negative number if `a` should come before `b`, zero if equal, and a positive number if `a` should come after `b`.

---

## Q8

Why use `Integer.compare(a, b)` instead of `a - b`?

**Answer:**

Subtraction can overflow for large or opposite-sign values and give the wrong sign. `Integer.compare` is safe.

---

## Q9

Why can `Comparator` be a functional interface when it declares `equals()`?

**Answer:**

Methods that match public methods of `Object` don't count as abstract methods for this purpose, so `Comparator` still has just one (`compare`).

---

## Q10

What does "effectively final" mean for lambdas?

**Answer:**

A local variable used inside a lambda must not be reassigned after initialization. The lambda captures its value, so changing it would cause inconsistency.

---

## Q11

Name common built-in functional interfaces.

**Answer:**

`Predicate` (test), `Function` (apply), `Consumer` (accept), `Supplier` (get), `BiFunction`, `UnaryOperator`, `BinaryOperator`, `Runnable`, and `Comparator`.

---

## Q12

How do you sort by marks descending, then name ascending?

**Answer:**

`Comparator.comparingDouble(Student::getMarks).reversed().thenComparing(Student::getName)`

---

## Q13

What is a method reference?

**Answer:**

A shorthand for a lambda that only calls an existing method, such as `String::length` instead of `s -> s.length()`.
