# Prerequisites

* [010numberSystem.md](010numberSystem.md)

# Data types

* Kotlin `Int`, `Long`, etc.

# Memory allocation

* How much memory does Kotlin reserve for an `Int`, `Long`, etc.?

# Unused bits

* If we store `25` in an `Int`, which occupies `32` bits, what happens to the remaining bits?

# Overflow

* If we try to store a number that needs more bits than the data type provides, what happens?

# Explanation

* Imagine that we have three boxes.
* Small box: Can hold 8 items.
* Medium box: Can hold 16 items.
* Large box: Can hold 32 items.
* And so on...
* Each box has a fixed capacity.
* Suppose we put only `5` items into the large box.
* Does it resize and become a small box automatically? 
* No. 
* Either we use compatible box or we manage the remaining storage.
* Computers work similarly.
* The difference is that computers store information using bits, rather than items.

---

## Space Capacity

**What is a bit?**

* A bit is the smallest unit of binary system.
* Storage capacity for different data types:

`Byte`: 8 bits
`Short`: 16 bits
`Int`: 32 bits
`Long`: 64 bits

---

## Bit Allocation

* How do we represent the decimal `25` in a binary?

| Step | Number ÷ 2 | Quotient | Remainder |
|:----:|:----------:|:--------:|:---------:|
| 1    | 25 ÷ 2     | 12       | 1         |
| 2    | 12 ÷ 2     | 6        | 0         |
| 3    | 6 ÷ 2      | 3        | 0         |
| 4    | 3 ÷ 2      | 1        | 1         |
| 5    | 1 ÷ 2      | 0        | 1         |

* Read the remainders from bottom to top:

```markdown

Bottom → Top

1
1
0
0
1

```

* Therefore:

$25_{10} = 11001_{2}$

* Now, suppose that we take `25` as `Int`.
* And we just derived that:

$25_{10} = 11001_{2}$

* But our `Int` has `32` bits.
* So, what happens to the remaining space?
* **The remaining positions are filled with leading (prefixed) zeroes.**

```markdown

25 in binary (5 bits):

11001

The same value in a 32-bit Int:

0000 0000 0000 0000 0000 0000 0001 1001

```

| Position 0  | Position 1  | Position 2  | Position 3  | Position 4  | Position 5  | Position 6  |
|-------------|-------------|-------------|-------------|-------------|-------------|-------------|
| 0           | 0           | 0           | 0           | 0           | 0           | 0           |
| Position 7  | Position 8  | Position 9  | Position 10 | Position 11 | Position 12 | Position 13 |
| 0           | 0           | 0           | 0           | 0           | 0           | 0           |
| Position 14 | Position 15 | Position 16 | Position 17 | Position 18 | Position 19 | Position 20 |
| 0           | 0           | 0           | 0           | 0           | 0       | 0       |
| Position 21 | Position 22 | Position 23 | Position 24 | Position 25 | Position 26 | Position 27 |
| 0           | 0           | 0       | 0           | 0           | 0           | 1           |
| Position 28 | Position 29 | Position 30 | Position 31 |             |             |             |
| 1           | 0           | 0           | 1           |             |             |             |

* We can see that only the lower-half, only the last 5 positions represent the number `25`.
* Everything else, all the leading, higher positions are filled with zeros.

## Primitive data types Vs. Non-primitive data types

### Primitive data type

* To represent fundamental and simple values.

| Primitive type |     Memory    | Example |      Purpose     |
|:--------------:|:-------------:|:-------:|:----------------:|
| byte           | 8 bits        | 10      | Small integer    |
| short          | 16 bits       | 1000    | Integer          |
| int            | 32 bits       | 100000  | Integer          |
| long           | 64 bits       | 100000L | Large integer    |
| float          | 32 bits       | 10.5f   | Decimal          |
| double         | 64 bits       | 10.5    | More precision   |
| char           | 16 bits       | 'A'     | UTF-16 code unit |
| boolean        | JVM-dependent | true    | True/false       |


### Non-primitive data type

* To represent more complex information, combines multiple information, values, properties, behavior, etc.
* For example:

- String
- Arrays
- Classes
- Objects
- Interfaces
- Collections
- Enums

* For example:

```kotlin

data class Student(
    val id: Int,
    val name: String,
    val isActive: Boolean
)

val student = Student(
    id = 101,
    name = "Sagar",
    isActive = true
)

```

* Here, `Student` is a custom data class that combines three different pieces of information.

**How does it work?**

* Reference to the `Student` object in memory.
* This is the place where we try to understand why having primitive data types instead of custom objects when data size is around half of GB or more matters.

## Boxing and unboxing

* Boxing converts a primitive value into its corresponding wrapper object.
* For example:

```java

int number = 10;

Integer boxedNumber = number;

```

* And unboxing converts the wrapper object back into the primitive value.

```java

Integer boxedNumber = 10;

int number = boxedNumber;

```

| Primitive | Wrapper class |
|:---------:|:-------------:|
| byte      | Byte          |
| short     | Short         |
| int       | Integer       |
| long      | Long          |
| float     | Float         |
| double    | Double        |
| char      | Character     |
| boolean   | Boolean       |


* Boxing can introduce additional object allocations and memory overhead.
