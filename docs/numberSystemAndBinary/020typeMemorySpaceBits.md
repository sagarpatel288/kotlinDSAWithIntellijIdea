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

## Memory

* A variable holds a reference of the object.
* An object is more than its properties.
* JVM needs to know:
  * Object's class
  * Metadata
  * Synchronization flag
  * Hash code
  * Runtime information
* Object header holds runtime metadata.
* On HotSpot JVM, a typical object header includes two things:
  * Mark word.
  * Class pointer (Klass pointer).
* Mark word can contain:
  * Object identity hash code
  * Locking and synchronization state
  * GC information
* Class pointer
  * To know the class of the object
* Breakdown when we use a custom object like: `Edge(to: Int, weight: Int)`

|        Component       | Illustrative size |
|:----------------------:|:-----------------:|
| Mark word              | 8 bytes           |
| Class pointer          | 4 bytes           |
| to: Int                | 4 bytes           |
| weight: Int            | 4 bytes           |
| Total before alignment | 20 bytes          |

* Notice that the two properties of the object consume only 8 bytes.
* But the object also needs a header.
* This is why object overhead matters when we have millions of objects.
* Alignment
  * Because hardware and runtime systems often have preferred memory boundaries.
  * For example, 0-3, 4-7, 8-11, or 0-7, 8-15, 16-23, and so on...
  * They store information in this specific slots, ranges, or positions.
  * For example, 4-byte alignment = Address divisible by 4.
  * 8-byte alignment = Address divisible by 8.
  * 16-byte alignment = Address divisible by 16.
  * And so on...
* Padding
  * Suppose the object occupies 20 bytes before alignment.
  * But JVM wants the total object size to be a multiple of 8 bytes.
  * So, we get 4 bytes of padding to convert 20 bytes into 24 bytes.
  * These additional 4 bytes are called padding.
  * When the address position is completely divisible by a certain number (e.g.,) we can find it quickly.
* Now, the object becomes 24 bytes.
* And we have millions of objects.
* And on top of that, we have lists.

---

* Each list stores the references of the objects it holds.
* We have two lists: Outer and inner (Adjacency list).

```kotlin

List(totalVertices) { mutableListOf<Edge>() }

```

* First, we talk about the inner list that stores the references of the edge objects.
* These references do not have to be raw physical memory addresses.
* The JVM controls their representation.
* A reference might occupy 4 bytes due to compressed ordinary object pointers (OOP).
* OOP does not store the full address, but it stores enough information to reconstruct the object's address.
* If the list has only 3 references of edge objects, it becomes 12 bytes.
* References are not actual objects, but we still pay the price (memory) for the references.
* We discussed the references the list hold.
* But where does the list physically store those references?
* How and where does the list store those references?
* 
---

* A list uses an array called the backing array!
* A backing array is an internal array used by a collection to store the references.
* It is the backing array that provides the storage to hold the references.
* The list holds two important pieces of information.
  * Size: How many references does the list hold?
  * Capacity: How many references can the list hold before the backing array needs to grow?
* The backing array is the dynamic array that grows to hold more references.
* It means that we have: A list, a backing array, and the references.

---

* And we have a list of lists!
* The outer list size is equivalent to the number of vertices.
* And we have millions of vertices.
* The outer list has its own header (Mark word, Class pointer).
* It contains the references to list objects.
* And each inner list contains the references to the edge objects.
* The inner list also holds size, capacity, backing-array reference, runtime metadata, etc.
* Backing array holds references to the edge objects.
* Edge object holds actual edge properties along with metadata.
* List size and list capacity are two different things.
* We might get unused list capacity - pure waste of memory.
* So, a collection of objects involves multiple layers of memory allocation.
* We can optimize this by minimizing non-primitive objects and collections.
* That's the main reason we use forward-start with primitive data types.

---

| Level | What is allocated? |               What does it contain?              |
|:-----:|:------------------:|:------------------------------------------------:|
| 1     | Outer array        | References to lists                              |
| 2     | List objects       | Size, backing-array reference, object metadata   |
| 3     | Backing arrays     | References to Edge objects                       |
| 4     | Edge objects       | Destination and weight                           |
| 5     | Object headers     | Runtime metadata for each object                 |
| 6     | Padding            | Possible unused bytes for alignment              |
| 7     | Unused capacity    | Allocated reference slots not currently occupied |

---

* Object headers, alignment, padding, etc. are parts of the object memory allocation.
* It is not a separate allocation.
* Similarly, unused capacity is part of the backing array allocation.
* And backing array is part of the list.
* They are not separate allocation.

---

* When we use a forward-star primitive types, we avoid many extra allocations.
* For example:

```kotlin

data class Edge(
    val to: Int,
    val weight: Int
)

val graph = Array(vertexCount) {
    mutableListOf<Edge>()
}

```

* It becomes:

```kotlin

val head = IntArray(vertexCount) { -1 }

val to = IntArray(edgeCount)

val weight = IntArray(edgeCount)

val next = IntArray(edgeCount) { -1 }

```

* It changes the memory structures fundamentally.

|         Memory overhead         |        Adjacency list       |           Forward-star           |
|:-------------------------------:|:---------------------------:|:--------------------------------:|
| Outer array                     | Yes                         | No separate outer array of lists |
| One list object per vertex      | Yes                         | No                               |
| Backing array per nonempty list | Yes                         | No                               |
| Unused list capacity            | Possible                    | No per-list capacity             |
| Edge objects                    | Yes                         | No                               |
| Edge references                 | Yes                         | No individual edge references    |
| Object header per edge          | Yes                         | No                               |
| Edge-related padding            | Yes                         | No                               |
| Primitive array storage         | No, for the edge properties | Yes                              |


* Forward-star still has array objects, array headers, and possible array-level alignment overhead.
* But it avoids the large collection of small objects.

|       Concept       |             Remember it as             |          Example          |
|:-------------------:|:--------------------------------------:|:-------------------------:|
| Object header       | Object's runtime identity/metadata     | Mark word, class pointer  |
| Alignment           | Required memory boundary               | 8-byte alignment          |
| Padding             | Extra unused bytes                     | 4 bytes added to reach 24 |
| Reference           | A way to access an object              | edge1                     |
| Backing array       | Internal storage of a list             | Object[]                  |
| One list per vertex | Independent collection for each vertex | graph[v]                  |
| Outer array         | Holds references to all vertex lists   | graph[]                   |
| Unused capacity     | Allocated but unoccupied slots         | Size 3, capacity 10       |

---

|        Operation        | Time complexity |             Memory consideration            |
|:-----------------------:|:---------------:|:-------------------------------------------:|
| Create one Edge         | O(1)            | Object header + fields + padding            |
| Add to ArrayList        | Amortized O(1)  | Reference slot; possible resizing           |
| Access list element     | O(1)            | Reference indirection                       |
| Traverse adjacency list | O(degree(v))    | Access list, backing array and Edge objects |
| Access IntArray[index]  | O(1)            | Primitive array access                      |
| Traverse forward-star   | O(degree(v))    | Array-index traversal                       |

---

* The benefit of forward-star is the reduced memory overhead and potentially better hardware utilization.
* Without forward-star, we get:
  * Outer array → References to lists → memory overhead
  * One list object per vertex → memory overhead
  * Backing array → memory overhead
  * Unused list capacity → memory overhead
  * Edge objects → memory overhead
  * Edge references → memory overhead
  * Object header per edge → memory overhead
  * Object alignment → memory overhead
  * Object padding → memory overhead

---