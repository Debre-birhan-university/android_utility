---
theme: night
transition: slide
slideNumber: true
controls: true
---

# Kotlin Lab Exercises

Show each slide **right after its demo**

Exercise A: guided (about 10 min) | Exercise B: challenge (about 15 min)

note: One slide per part, with Exercise A and B together. Slides follow the lab manual order (Volumes 1 and 2).

---

## Part 0: Project Setup

### Exercise

- Create the **KotlinBasics** project and the `HelloKotlin` file on your own machine
- Write an empty `main` function
- Confirm the green triangle appears and the **Run** window opens with no errors

note: Show after the Part 0 demo. Single task, 15 min.

---

## Part 1: main, println, comments

### Exercise A
Print your name, course, and favorite language on **three lines**. Add one single-line comment above each.

### Exercise B
Print an **ASCII banner** (a box of `*`) containing your name using only `println`. Add a **multi-line comment** at the top: what the program does and who wrote it.

note: Show after the Part 1 demo. 30 min total.

---

## Part 2: Variables and Data Types

### Exercise A
Declare a student record: name `String`, age `Int`, GPA `Double`, enrolled `Boolean`, grade `Char`. Print each with a label. Then reassign a `val` and write down the compiler message.

### Exercise B
Predict which lines fail, then fix **all six** (keep the intended types) and explain each fix in a comment:

```kotlin
val a: Byte = 127
val b: Byte = 128
val c: Float = 1.5
val d = 1.5f
val e: Long = 3000000000
val f: Int = 3000000000
```

note: Show after the Part 2 demo.

---

## Part 3: Operators and Strings

### Exercise A
Given `val a = 17` and `val b = 5`, print the sum, difference, product, integer quotient, and remainder with string templates, e.g. `17 % 5 = 2`.

### Exercise B
Given `val totalSeconds = 98765`, print `27 hours, 26 minutes, 5 seconds` using only `/` and `%` and **one** string template. Then print whether `totalSeconds` is even (using `%`).

note: Show after the Part 3 demos (operators and strings).

---

## Part 4: Conditional Statements

### Exercise A
Extend the `when` to cover **all seven days**. Add a combined weekend case: `6, 7 -> println("Weekend")`.

### Exercise B
Grade calculator for `val mark = 78`: **A** 90 to 100, **B** 80 to 89, **C** 70 to 79, **D** 60 to 69, **F** below 60, otherwise **"Invalid mark"**.

Write it **twice**: `if / else if`, then `when` with ranges (`in 90..100 ->`).

Test: `100`, `89`, `60`, `59`, `105`.

note: Show after the Part 4 demo.

---

## Part 5: Loops and Ranges

### Exercise A
Print the multiplication table of 7 from 1 to 10 as `7 x 3 = 21`.

### Exercise B
1. Sum of all **even numbers 1 to 100** (`for`)
2. First **power of 2 above 1000** with its exponent (`while`)
3. A star triangle with 5 rows (nested loops):

```
*
**
***
****
*****
```

**Stretch:** number pyramid, or FizzBuzz 1 to 30

note: Show after the Part 5 demo.

---

## Part 6: Arrays

### Exercise A
Create an array of five cities. Print the first and last (use `size - 1`), replace the middle one, then print all with a `for` loop.

### Exercise B
Given `val marks = arrayOf(55, 82, 91, 47, 68, 73)` print the **highest, lowest, average**, and how many students **passed (60+)**.

First with a loop and variables (no `max()`/`min()`), then verify with the built-in functions.

note: Show after the Part 6 demo.

---

## Part 7: Functions

### Exercise A
Write `fun square(n: Int): Int` and `fun isEven(n: Int): Boolean`. Call both with three different values.

### Exercise B
Write and test each in `main`:
1. `factorial(n: Int): Long` using a loop. Check `factorial(10) == 3628800L`
2. `isPrime(n: Int): Boolean`, then print all primes below 50
3. `average(a, b)` plus an **overload** `average(a, b, c)` returning `Double`
4. `greet(name, greeting = "Hello", punctuation = "!")`: call with all defaults, one override, and **named arguments**

note: Show after the Part 7 demo.

---

## Part 8: Classes and Objects

### Exercise A
Create a `Car(val brand: String, val year: Int)` class with `start()` and `honk()`. Create two cars and call their functions.

### Exercise B
Create `BankAccount(val owner: String, var balance: Double)` with `deposit`, `withdraw`, and `printStatement()`.

The withdrawal must **refuse to overdraw** (print a message, balance unchanged). Create two accounts and show their balances stay separate.

note: Show after the Part 8 demo.

---

## Part 9: Inheritance, init, Constructors

### Exercise A
Create `open class Vehicle(val brand: String)` with `describe()`. Make `Bicycle` and `Truck` subclasses, each with one extra function. Call inherited and extra functions.

### Exercise B
Add `modelYear` to `Vehicle` and a **secondary constructor** (brand only, year defaults to `"Unknown"`). Add an `init` block printing `Vehicle created: <brand>`. Create 4+ objects using both constructors.

**Discuss:** why prefer the primary constructor?

note: Show after the Part 9 demos.

---

## Part 10: Getters, Setters, Visibility

### Exercise A
Give `BankAccount` a **private** balance with a **public read-only** view, so outside code cannot set it directly.

### Exercise B
`Student` with `grade` (0 to 100): the **setter rejects** values outside the range (print an error, keep the old value).

Add a read-only computed `letter` (A to F) and `protected var studentId`. Create `GraduateStudent : Student`: it can read `studentId`, `main` cannot.

note: Show after the Part 10 demos.

---

## Part 11: Abstract Classes and Interfaces

### Exercise A
Create `interface Drivable` with `accelerate()` and `brake()`. Implement it in `Car` and `Motorbike`. Store each in a `Drivable` variable and call both functions.

### Exercise B
**Shapes:**
1. `abstract class Shape(val name: String)` with `abstract fun area(): Double` and a concrete `describe()`
2. `Circle`, `Rectangle`, `Triangle`
3. `Array<Shape>`: loop, call `describe()`, print the **total area**
4. `interface Printable { fun printInfo() }` implemented **only** by `Rectangle`

note: Show after the Part 11 demo.

---

## Part 12: Capstone 1, Robot Fleet Manager

Work in pairs (about 90 min)

1. `interface RobotActions` with `start()` and `stop()`
2. `abstract class GeneralRobot(name, modelYear)`: secondary constructor (name only), `init` message, `walk()`, `speak()`, `protected` serial number, `modelYear` setter rejecting future years
3. **3+ subclasses**, each with its own skill and `start()`/`stop()`
4. `runDiagnostics(robots: Array<GeneralRobot>)`: start, walk, speak, stop
5. `main`: 5+ robots (both constructors), run diagnostics, print count and number with unknown model year

**Stretch:** overloaded `speak` with repeat count, oldest-robot function, `Rechargeable` interface

note: Show after the Part 11 demo, or as the end of Volume 1. Marking: hierarchy 25, constructors 15, interface 15, setter/visibility 15, functions/loops 15, readability 10, demo 5.

---

## Part 13: Lists (read-only)

### Exercise A
Create a read-only list of five countries. Print the first and last, the size, and each as `1. Ethiopia`, `2. Kenya`, ...

### Exercise B
Given `val temps = listOf(21, 25, 19, 30, 27, 22, 18)` compute the **highest, lowest, average** (`Double`), and how many days were **above average**.

Loop first, then confirm with `max()`, `min()`, `average()`, `count { }`.

note: Show after the Part 13 demo.

---

## Part 14: Mutable Lists

### Exercise A
Build a **to-do list** with `mutableListOf`: add four tasks, remove the second, change the first, print the final list with numbers.

### Exercise B
**Shopping cart simulator** starting from an empty `mutableListOf<String>()`. Process these commands:

`"add milk"`, `"add eggs"`, `"add bread"`, `"remove eggs"`, `"add rice"`, `"remove salt"`

Use `split(" ")` and `when`. Print a friendly message when removing an item **not in the cart**. Print the final cart and its size.

note: Show after the Part 14 demo.

---

## Part 15: Sets and Mutable Sets

### Exercise A
Take `listOf(3, 7, 3, 9, 7, 1)`, convert with `toSet()`, and print how many **unique** numbers there are.

### Exercise B
`classA = setOf("Sara","Liya","Abel","Noah")`, `classB = setOf("Abel","Mina","Noah","Hana")`

Print: in **both** (`intersect`), in **either** (`union`), **only in A** (`subtract`), and whether `"Liya"` is in B.

Then write a function returning the **first duplicate** in a `List<Int>` using a `mutableSetOf`.

note: Show after the Part 15 demo.

---

## Part 16: Maps and Mutable Maps

### Exercise A
Map **five countries to capitals**. Look one up, add one, change one, remove one, then print every pair as `Kenya -> Nairobi`.

### Exercise B
**Word counter** for `"the cat saw the dog and the cat ran"`: build a `mutableMapOf<String, Int>()` with each word's count. Print the map, then the **most frequent word** and its count.

Hint: `counts[word] = (counts[word] ?: 0) + 1`

note: Show after the Part 16 demo.

---

## Part 17: Lambda Expressions

### Exercise A
Write one lambda of **each of the four types** (params + return, params only, return only, neither) for a topic of your choice. Call each and observe the output.

### Exercise B
Store lambdas with explicit function types and test each twice:
1. `isEven: (Int) -> Boolean`
2. `max: (Int, Int) -> Int` (no `maxOf`)
3. `fullName: (String, String) -> String` returning `Last, First`
4. `repeatText: (String, Int) -> String`

Group them in a `mapOf` by signature and call one by key.

note: Show after the Part 17 demos.

---

## Part 18: Anonymous Functions

### Exercise A
Write an anonymous function `cube` returning `x * x * x`. Apply it to `listOf(1, 2, 3, 4)` with `map` and print the result.

### Exercise B
Write an anonymous function `classify(score: Int): String` with an **early `return`**: `"Invalid"` outside 0 to 100, otherwise `"Pass"` or `"Fail"`.

Apply it with `map` to `listOf(95, 40, -5, 60, 101)`.

Then rewrite it as a lambda: what changes with `return`?

note: Show after the Part 18 demos.

---

## Part 19: Higher-Order Functions and `it`

### Exercise A
Using `listOf(10, 15, 20, 25, 30)` write one-liners with `map`, `filter`, and `it`:
- each number plus 5
- only numbers divisible by 10
- each as `"Item: 10"`

### Exercise B
1. `applyTwice(x: Int, f: (Int) -> Int)` returns `f(f(x))`
2. `transformAll(list, f)` **without** `map` (loop + `mutableListOf`)
3. `makeMultiplier(factor): (Int) -> Int` returns a lambda: create `double` and `triple`
4. Chain on `1..10`: keep evens, square them, print the **sum**

note: Show after the Part 19 demos.

---

## Part 20: Capstone 2, Student Records Analyzer

Work in pairs (about 90 min)

```kotlin
val scores = mutableMapOf("Sara" to 88, "Abel" to 54, "Liya" to 92,
    "Noah" to 67, "Mina" to 73, "Hana" to 49)
```

1. Print every student and score
2. Names of students who **passed (60+)** with `filter` and `map`
3. A **set** of unique courses and a **map** course to students
4. `gradeAll(scores, gradeRule: (Int) -> String)`: A to F
5. `report(title, scores, filterRule: (Int) -> Boolean)`: call 3 times (top, at risk, everyone)
6. Add, update, remove a student, then print **average, highest, lowest**

**Stretch:** `Student` class + `sortedByDescending`, `groupBy` + `average()`

note: Show after the Part 19 demos. Starting data also includes `enrollments`: Sara-Math, Abel-Physics, Liya-Math, Noah-Chemistry, Mina-Physics, Hana-Math, Liya-Physics. Marking: types 25, lambdas 20, higher-order functions 25, output 20, readability 10.
