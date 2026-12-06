# Problem Description

## Task 

* Compute the distance between several pairs of nodes in the network.

## Input Format 

* The first line contains two integers 𝑛 and 𝑚 — the number of nodes and edges in the network, respectively. 
* The nodes are numbered from 1 to 𝑛. 
* Each of the following 𝑚 lines contains three integers 𝑢, 𝑣 and 𝑙 describing a directed edge (𝑢, 𝑣) of length 𝑙 from the node number 𝑢 to the node number 𝑣. 
* Note that some social networks are represented by directed graphs while some other correspond naturally to undirected graphs. 
* For example, Twitter is a directed graph (with a directed edge (𝑢, 𝑣) meaning that 𝑢 follows 𝑣). 
* While Facebook is an undirected graph (where an undirected edge {𝑢, 𝑣} means that 𝑢 and 𝑣 are friends). 
* In this problem, we work with directed graphs only for a simple reason. 
* It is easy to turn an undirected graph into a directed one: just replace each undirected edge {𝑢, 𝑣} with a pair of directed edges (𝑢, 𝑣) and (𝑣, 𝑢). 
* The next line contains an integer 𝑞 — the number of queries for computing the distance. 
* Each of the following 𝑞 lines contains two integers 𝑢 and 𝑣 — the numbers of the two nodes to compute the distance from 𝑢 to 𝑣.

## Constraints 

```markdown

1 ≤ 𝑛 ≤ 1 000 000; 
1 ≤ 𝑚 ≤ 6 000 000; 
1 ≤ 𝑢, 𝑣 ≤ 𝑛; 
1 ≤ 𝑙 ≤ 1 000; 
1 ≤ 𝑞 ≤ 1 000.

```

* For Python2, Python3, Ruby and JavaScript, 1 ≤ 𝑚 ≤ 2 000 000.

## Output Format 

* For each query, output one integer on a separate line. 
* If there is no path from 𝑢 to 𝑣, output −1. 
* Otherwise, output the distance from 𝑢 to 𝑣.

### Time Limit

| Language   | C | C++ | Java | Python | C# | Haskell | JavaScript | Ruby | Scala |
|------------|---|-----|------|--------|----|---------|------------|------|-------|
| Time (Sec) | 25 | 25   | 125    | 150     | 37.5  | 50       | 150         | 150   | 150     |


### Memory Limit

* 2048 MB

### Sample 1

**Input**

```markdown

2 1
1 2 1
4
1 1
2 2
1 2
2 1

```

**Output**

```markdown

0
0
1
-1

```

**Explanation**

```mermaid
---
config:
  theme: redux
  layout: fixed
  themeVariables:
    primaryColor: '#FFFFFF'
    primaryTextColor: '#334155'
    lineColor: '#94A3B8'
    edgeLabelColor: '#FF0000'
    edgeLabelBackground: '#26272B'
    textColor: '#F59E0B'
---
flowchart TB
    n1(("1")) L_n1_n3_0@-- 1 --> n3(("2"))

    linkStyle 0 stroke:#AA00FF,fill:none

    L_n1_n3_0@{ animation: slow }

    classDef vertex fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px
    class n1,n2,n3,n4,n5 vertex
```

```markdown

 ------                         ------  
|       |           1          |       |
|   1   +--------------------->|   2   |
|       |                      |       |
 ------                         ------  

```

* The distance from a node to itself is always 0. 
* The distance from 1 to 2 is 1, and there is no path from 2 to 1.

### Sample 2

**Input**

```markdown

4 4
1 2 1
4 1 2
2 3 2
1 3 5
1
1 3

```

**Output**

```markdown

3

```

**Explanation**

```mermaid
---
config:
  theme: redux
  layout: fixed
  themeVariables:
    primaryColor: '#FFFFFF'
    primaryTextColor: '#334155'
    lineColor: '#94A3B8'
    edgeLabelColor: '#FF0000'
    edgeLabelBackground: '#26272B'
    textColor: '#F59E0B'
---
flowchart TB
    n1(("2")) L_n1_n3_0@-- 2 --> n3(("3"))
    n4(("1")) L_n4_n3_2@-- 5 --> n3
    n4 L_n4_n1_1@-- 1 --> n1
    n5(("4")) L_n5_n4_0@-- 2 --> n4

    linkStyle 0 stroke:#AA00FF,fill:none
    linkStyle 1 stroke:#AA00FF,fill:none
    linkStyle 2 stroke:#AA00FF,fill:none
    linkStyle 3 stroke:#AA00FF,fill:none

    L_n1_n3_0@{ animation: slow }
    L_n4_n3_2@{ animation: slow } 
    L_n5_n4_0@{ animation: slow }
    L_n4_n1_1@{ animation: slow }

    classDef vertex fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px
    class n1,n2,n3,n4,n5 vertex

```

* There is a direct edge from node 1 to node 3 of length 5, but there is a shorter path 1 → 2 → 3 of length 1 + 2 = 3.

## Prerequisites

* [010bidirectionalDijkstra.md](../010lectures/010bidirectionalDijkstra.md)
* 

## Thought Process

### Problem to Technical Model

|           Problem statement          |       Graph terminology       |
|:------------------------------------:|:-----------------------------:|
| Person                               | Vertex (node)                 |
| Relationship / connection            | Edge                          |
| Cost / length of a connection        | Edge weight                   |
| Network                              | Weighted directed graph       |
| Distance between two people          | Shortest-path distance        |
| Question asking distance from u to v | Shortest-path query           |
| No possible connection               | Unreachable vertex; output -1 |

* The given graph is a directed graph.

|        Constraint        |      Value      |            What it tells us            |
|:------------------------:|:---------------:|:--------------------------------------:|
| Number of vertices \(n\) | Up to 1,000,000 | Very large graph                       |
| Number of edges \(m\)    | Up to 6,000,000 | Very large graph                       |
| Edge weight \(l\)        | 1 to 1,000      | Strictly positive weights              |
| Number of queries \(q\)  | Up to 1,000     | Multiple shortest-path questions       |
| Memory                   | 2,048 MB        | We need memory-conscious graph storage |

* Multiple queries.
* Not a fixed source and a fixed target.
* We can get different sources and targets.

---

* `n` up to 1,000,000 vertices
* `m` up to 6,000,000 edges
* `q` up to 1,000 queries, where each query can have a different source and the target
* Cost of Dijkstra's per query: `(V + E) log V` = `(n + m) log n` $\approx {7 * 10^6} * 20 \approx 14 * {10^8}$!
* For `q = 1,000`, Total cost becomes: $\approx 10^{11}$!

---

* The Dijkstra's algorithm grows the radius, and explores many unnecessary paths.
* The optimization: Bidirectional Dijkstra

---

> [!Tip]
> Bidirectional Dijkstra

---

* Dijkstra: $b^{d} \approx 10^{12}$
* Six degrees of separation: If `b = 100`, `d = 6`; then: $2 * b^{\frac{d}{2}}$
* Bidirectional Dijkstra: $\approx 2 * 100^{3} = 2 * 10^{6}$ 

---

* How do we perform the backward search?
* Our graph is a directed graph.
* So, we reverse the graph.

| Variable |                    Meaning                   |
|:--------:|:--------------------------------------------:|
| distF[v] | Best known distance from S to v              |
| distB[v] | Best known distance from v to T              |
| pqF      | Forward priority queue                       |
| pqB      | Backward priority queue                      |
| mu       | Best complete S-to-T route discovered so far |


* A complete path means: 
  * If there is an edge, u - v, then: `d(S, u)`, `w(u, v)`, and `d(v, T)`.
* Maintain the reference: Shortest complete path found so far: `mu`
* `mu = minOf(mu, currentCompletePath)`
* The stop condition: $pqF(min) + pqB(min) &ge; mu$

### Huge Graph Size: Optimization

> [!Caution]
> The graph size is enormous! How do we store it?

* We used to store a simple graph as:

```kotlin

Array(totalVertices) { mutableListOf<Edge>() }

```

* Where each vertex can store multiple edges.
* A custom object requires a header that occupies 12 bytes, even when the object is empty.
* Our custom object `Edge` holds (to: Int, weight: Int).
* Each `Int` occupies 4 bytes, making it a total of 8 bytes.
* For each custom `Edge` object, it becomes a total of 12 + 8 = 20 bytes.
* HotSpot puts each object at an address that is a multiple of 8 bytes.
* That is to keep the memory access simple, and fast.
* And it also makes compressed references (4 bytes) possible.
* So, 20 bytes becomes 24 bytes to support the "multiple of 8 bytes" and "compressed reference".
* We store it in an array list, whose reference takes around 4 bytes.
* That makes it 24 + 4 = 28 bytes.
* Each array list holds a few empty slots to grow by 1.5x when it fills up.
* Now the total becomes around 30 bytes per edge.
* With 6M edges, it becomes around 180 MB.
* We also have vertices.
* And an array list is also an object itself.
* So, it also takes 24 bytes.
* Each array list holds a plain array.
* An array list is a small wrapper object around the ordinary array.
* We call the ordinary array a backing array.
* It holds: 16 bytes.
* Each array slot holds: 4 bytes (For `Int`).
* So an array of capacity 10 costs: 16 + (10 * 4) = 56 bytes.
* For 50-90 bytes per vertex.
* For 1M vertices, it becomes roughly 50-90 MB.
* 180 MB + 70 MB = 250 MB per direction.
* For two directions, it becomes around 500 MB.
* And each of the million lists adds its own overhead.
* With 6M edges, two directions, and 1M lists, it becomes roughly half a gigabyte of small, scattered (non-contiguous) objects.
* That means slow allocation, heavy garbage collection, and poor cache use.
* So, when we have millions of edge objects, we need to think different.

> [!Tip]
> We will use **forward-star adjacency lists**, implemented **with primitive arrays**.

* Instead of storing all the edges of a vertex, and having a list of all the vertices in this way, we separate things.
* Instead of using custom objects, we use primitive `Int`.
* 5 `IntArray` of `m` plus 2 `IntArray` of `n`, with no header (12 bytes) and padding (that requires multiple of 8 bytes).
* (5 * 6M * 4 bytes) + (2 * 1M * 4 bytes)  $\approx 128 MB$ for both directions!
* That is about 4x less memory!
* and the garbage collector sees 7 large arrays instead of about 14M (7 * 2) small objects!
* The collector has to trace each live object.
* Whereas seven big primitive arrays contain no references.
* So, there is almost nothing to trace inside them!
* Cache use: Arrays are contiguous!

---

#### Input reading and parsing

* When we use `readln().split`, it **creates** strings for each line.
* And a string is a custom object!
* It uses `byte[]` to hold characters.
* Just like an array list is a wrapper of `object[]`.
* For the input like `from, to, weight`, `split` creates 3 strings.
* And then we apply `.map { it.toInt() }` which creates an array list with up to 3 boxed `Integer`s.
* Because a map produces a `List<Int>`, and a list can only hold objects!
* So, each `Int` gets wrapped in an `Integer` object!
* That is about 12-14 objects per line!
* The garbage collector has to pause and work several times.
* Whereas for the byte reader, one 64 KB buffer is reused for the whole file!
* So, there is nothing to collect!
* The `Split` version is about 10-18x times slower than the byte reader.
* The `BufferedReader + StringTokenizer` also creates a string for each line, and a string for each token.
* The `BufferedReader + StringTokenizer` is around 3x slower than the byte reader.

---

#### Bit Manipulation: Packing (distance, vertex) into one number

##### Decimal Position and Weight

* The familiar (normal, regular, conventional, daily) digit (number) system is the decimal where we use numbers like 0, 1, 2, 3, 4, 5, 6, 7, 8, and 9.
* They are a total of `10` numbers (symbols).
* It is the decimal representation.
* Decimal means where the base of the number is `10`.
* That is why we call it a decimal (-number-) system or the base-10 system.
* For example: `25` means: $(2 * 10^{1}) + (5 * 10^{0}) = 20 + 5 = 25$.
* Notice that each position represents a power (base) of `10`.

---

* Consider the number `583`.
* We normally write it like:

```markdown

Hundreds   Tens   Ones
   5        8      3

```

* Each position of a digit has a different numerical weight.

| Position | Weight |
|----------|--------|
| Hundreds | 100    |
| Tens     | 10     |
| Ones     | 1      |

* Notice that `ones` is the lowest position.
* `Tens` is higher than `ones`.
* And `Hundreds` is higher than `Tens`.

**Why? How do we calculate the weight?**

> [!Tip]
> **Because the numerical weight increases as we move towards the left.**
> For a decimal system, it increases in the multiplication of `10`.
> That is why we say that for the decimal system, the base is `10`.

```markdown

Higher Position (Most significant) <----------- Lower Position (Least significant)

```

* Or:

```markdown

Higher Position (Most significant)

^
|
|
|
|
|

Lowe Position (Least significant)

```

**How to remember?** 

```markdown

100000000 <---------- Higher Position (Most Significant)
10000000
1000000
100000
10000
1000
100
10
1 <------------------- Lower Position (Least Significant)

```

> The weight (smallest weight, the least significant weight) starts from `1`.
> 
> For the decimal system, the weight increases from left to right (or from low to high) in the multiplication of `10`.

---

##### Binary System

* Another number system uses only two digits: `0` or `1`.
* We call it the Binary (-number-) system or the base-2 system.
* A bit is the smallest unit in binary.
* In other words, a single digit of the binary is called a bit.
* It can be `0` or `1`.
* The binary (or base-2) system represents any number using only two digits: `0` or/and `1`.
* And a group of 8 bits is called a byte.
* 8 bits = 1 byte.
* 1024 bytes = 1KB.
* 1024 KB = 1MB.
* 1024 MB = 1GB.
* 1024 GB = 1TB.
* And so on...

---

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

---

* Similar to the decimal system:

> The weight (smallest weight, the least significant weight) starts from `1`.
> 
> For the binary system, weight increases as we go from the left to the right (or from low to high) in the multiplication of `2`.


| Position | 7   | 6  | 5  | 4  | 3 | 2 | 1 | 0 |
|----------|-----|----|----|----|---|---|---|---|
| Weight   | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |


* Now, let us justify the definition of the least significant and the most significant concept.
* Suppose that we have the following binary value:

```markdown

Binary:  00000101

```

* The rightmost bit has position `0` and weight `1`.
* The leftmost bit has position `7` and weight `128`.
* If we change the rightmost bit:

```markdown

00000101 = 5
00000100 = 4

```

* The decimal number changes by only `1` from `5` to `4`.
* But if we change the leftmost bit:

```markdown

00000101 = 5
10000101 = 133

```

* Therefore:
* The rightmost bit has the least numerical significance.
* The leftmost bit has the most numerical significance.
* That's why, the rightmost bit is the least significant bit (LSB).
* And the leftmost bit is the most significant bit (MSB).

---

* There is an explicit way to show that the representation is in the binary form.
* For example:

```markdown

val a = 15 // Decimal representation
val c = 0b1111 // Binary representation by using `0b`

```

* We use the prefix `0b` to explicitly show that the representation is in the binary form.

---

**Why do we use the Binary system?**

* To show one of the state out of a total of two possible states.
* For example, true or false, on or off, low or high, etc.

---

##### Hexadecimal System

* We saw that Binary uses only two symbols: `0` and `1`.
* Another number system uses sixteen symbols: `0` to `9`, and `A` to `F`.
* We call it the Hexadecimal, or base-16 system.
* These 16 symbols are as following:


| Hex | Bits |   | Hex | Bits |
|:---:|:----:|:-:|:---:|:----:|
| 0   | 0000 |   | 8   | 1000 |
| 1   | 0001 |   | 9   | 1001 |
| 2   | 0010 |   | A   | 1010 |
| 3   | 0011 |   | B   | 1011 |
| 4   | 0100 |   | C   | 1100 |
| 5   | 0101 |   | D   | 1101 |
| 6   | 0110 |   | E   | 1110 |
| 7   | 0111 |   | F   | 1111 |

* Computers fundamentally work with binary, but programmers frequently use hexadecimal because it is much shorter and easier for humans to read and understand.
* 

---

**Why do we have a Hexadecimal system?**

* Consider a 32-bit integer.
* Its binary representation requires 32 characters (symbols).
* For example:

```markdown

11111111111111111111111111111111

```

* It is difficult to read and it is error-prone. 
* But we can represent the same 32-bits using 8 hexadecimal symbols as following: 


```markdown

FFFFFFFF

```

**How? Why and how is it possible?**

* Because

$16 = 2^{4}$

* One hexadecimal symbol (bit, digit, character) represents exactly four binary bits.
* So, we can replace four binary bits with one hexadecimal bit.
* The following table shows the relationship between (among) the decimal value, the equivalent four binary bits, and the equivalent hexadecimal bit.

| Decimal | Binary (4 bits) | Hexadecimal |
|:-------:|:---------------:|:-----------:|
| 0       | 0000            | 0           |
| 1       | 0001            | 1           |
| 2       | 0010            | 2           |
| 3       | 0011            | 3           |
| 4       | 0100            | 4           |
| 5       | 0101            | 5           |
| 6       | 0110            | 6           |
| 7       | 0111            | 7           |
| 8       | 1000            | 8           |
| 9       | 1001            | 9           |
| 10      | 1010            | A           |
| 11      | 1011            | B           |
| 12      | 1100            | C           |
| 13      | 1101            | D           |
| 14      | 1110            | E           |
| 15      | 1111            | F           |

* Notice:
* Binary `0000` to `1111` gives us `16` possible combinations.
* Hexadecimal `0` to `F` gives us exactly `16` symbols.
* Therefore, one hexadecimal symbol can represent every possible combination of four binary bits.

---

**How do we convert a binary number into hexadecimal?**

* Suppose that we have:

```markdown

Binary:

10110110

```

* We divide the binary digits (bits, symbols, characters) into groups of four. 
* We start from the right, and move towards the left.

```markdown

1011 0110

```

* Then, we convert each group independently.

```markdown

1011 = B
0110 = 6

```

* Finally, we combine the hexadecimal symbols:

```markdown

10110110 (Binary) = B6 (Hexadecimal)
0b10110110 (Binary) = 0xB6 (Hexadecimal)

```

* We use the prefix `0x` to explicitly show that the representation is in the hexadecimal form.

---

**But what if we cannot divide the binary bits into equal groups of four bits?**

* In that case, we add leading zeros.
* For example:

```markdown

Binary: 10110

Group:  0001 0110

Hex:    1    6

```

* Therefore:

$10110_{2} = 16_{16}$.

---

**And how do we convert hexadecimal back into the binary?**

* Suppose that we have:

```markdown

Hexadecimal: 0xB6

```

* We convert each hexadecimal symbol into four binary bits from left to right as following:

```markdown

B = 1011
6 = 0110

```

* And then we simply combine them from left to right (one by one, one after another) as following:

```markdown

10110110

```

* Therefore:

$B6_{16} = 10110110_{2}$

---

**How do we convert Hexadecimal into Decimal?**

* In a decimal system (base-10), we saw that the rightmost digit gets the power of `0`.
* And as we move towards the left, the power increases by `1`.
* For example, suppose that we have the following decimal number:

```markdown

25

```

* Then, we can represent it as:

$(2 * 10^{1}) + (5 * 10^{0}) = 20 + 5 = 25$

* Similarly, in the hexadecimal system (base-16) also, the rightmost digit gets the power of `0`.
* And as we move towards the left, the power increases by `1`.
* Suppose that we have the following hexadecimal value:

```markdown

2A

```

* The rightmost position has weight $16^{0}$.
* The next position (as we move towards left) has weight $16^{1}$.
* Therefore:

$2A_{16} = (2 * 16^{1}) + (A * 16^{0})$

* Now, recall that `A` of hexadecimal is `10` in decimal.

```markdown

A = 10

```

* Therefore:

$(2 * 16^{1}) + (10 * 16^{0}) = 32 + 10 = 42$.

* So:

$2A_{16} = 42_{10}$

---

**Remember:**

|   Purpose    |       Binary        | Hexadecimal | Decimal Value |
|:------------:|:-------------------:|:-----------:|---------------|
| 4 bits of 1  |        1111         |     0xF     | 15            |
| 8 bits of 1  |      1111 1111      |    0xFF     | 255           |
| 12 bits of 1 |   1111 1111 1111    |    0xFFF    | 4,095         |
| 16 bits of 1 | 1111 1111 1111 1111 |   0xFFFF    | 65,535        |
| 20 bits of 1 |       20 ones       |   0xFFFFF   | 1,048,575     |
| 24 bits of 1 |       24 ones       |  0xFFFFFF   | 16,777,215    |
| 32 bits of 1 |       32 ones       | 0xFFFFFFFF  | 4,294,967,295 |

* Every additional `F` adds four `1` bits.
* The general formula is:

$\text{Maximum value } = 2^{4k} - 1$

* Where `k` is the number of hexadecimal `F` digits.
* For example:

$0xFFFF = 2^{16} - 1 = 65535$

---

##### Idea

* The distance goes in the high (large, major) bits, and the vertex in the low (remaining) bits.
* For example, in a hotel, a room number 1204 means floor 12, room 04.
* One number carries two facts, two information.
* How do we decode these two facts? 
* Floor: 1204 / 100 = 12
* Room on that floor: 1204 mod 100 = 04
* This structure also sorts the information.
* For example, if we sort room numbers, every room on the floor 3 comes before any room on the floor 4, because the floor sits in the "more important" digits (place).
* However, this works only because each floor has fewer than 100 rooms.
* So the room part never spills into the floor part.
* We have done something similar at:
  * [060longestCommonSubstring03.kt](../../../../../../src/courses/uc/course02dataStructures/module04hashTables/060longestCommonSubstring03.kt)

|                    Hotel                   |                  Heap key                 |
|:------------------------------------------:|:-----------------------------------------:|
| Floor                                      | distance (what we sort by)                |
| Room on the floor                          | vertex (what we need back afterwards)     |
| "× 100", making space for 2 decimal digits | shl 20, making space for 20 binary digits |
| ÷ 100                                      | ushr 20                                   |
| mod 100                                    | and 0xFFFFF                               |
| "fewer than 100 rooms per floor"           | vertex < 2²⁰ = 1,048,576                  |


* In decimal, we can write it as `key = distance * 1,000,000 + vertex`.
* For example, distance 37 and vertex 4,215 give the key 37,004,215.
* The bit version is the same idea using a power (base) of 2 instead of a power (base) of 10, because shifts and masks are single, very cheap CPU instructions.

---

* In a normal Bidirectional Dijkstra, we store a pair of distance (Long) and vertex (Int).
  * Reference: [010bidirectionalDijkstraUndirected.kt](../../../../../../src/courses/uc/course03algorithmsOngraph/module06advancedShortestPathProject/part01concepts/010bidirectionalDijkstraUndirected.kt)
* But a pair is a custom object, and here, we can have millions of vertices.
* And each pair is about 3 objects.
* The pair itself, and the `Long` and `Int` inside it get boxed as well.
* So, instead of creating separate `Long` and `Int`, we pack both values into one `Long`.
* One primitive value per entry that: 
  * (1) holds both numbers (distance and vertex), 
  * (2) Can be split back apart exactly,
  * (3) Sorts by distance just by comparing the values.

##### Shl

```markdown

`shl` = shift left

`shl 20` = shift left by 20 bits

```

* This moves every bit 20 places left and fills the right with zeros.
* It is the same as multiplying by $2^{20} = 1,048,576$.
* It leaves 20 empty slots at the bottom. 
* This is like adding two zeros to 12 to get 1200 in our hotel floor + room example we mentioned above.

---

* A Kotlin `Long` contains 64 bits.
* Imagine one long box:

```markdown

┌──────────────────────────────────────────────────────────────────┐
│                         64 bit slots                             │
└──────────────────────────────────────────────────────────────────┘

```

* We can divide it into two halves:

```markdown

┌────────────────────────────────┬────────────────────────────────┐
│        upper 32 bits           │         lower 32 bits          │
├────────────────────────────────┼────────────────────────────────┤
│ 31 30 29 ...                 0 │ 31 30 29 ...                 0 │
└────────────────────────────────┴────────────────────────────────┘

```

* Now, we have two compartments.
* Think of it like having a suitcase that has two compartments: 

```markdown

64-bit suitcase

| Left Compartment | Right Compartment |
|:----------------:|:-----------------:|
|      32 bits     |      32 bits      |

```

| Left Compartment | Right Compartment |
|------------------|-------------------|
| 32 bits          | 32 bits           |


* We want:

```markdown

left compartment = distance
right compartment = vertex

```

* Therefore:

```markdown

|    Distance   |     Vertex    |
|:-------------:|:-------------:|
| Upper 32 bits | Lower 32 bits |

```


| Distance      | Vertex        |
|---------------|---------------|
| Upper 32 bits | Lower 32 bits |


* This is what we are trying to achieve.
* To fit both the distance and the vertex value into one `Long`.

---

###### Why is it possible?

* The vertex fits in 20 bits.
  * Vertices are 0..999,999 and $2^{20} = 1,048,576 > 999,999$.
  * But if we had `n = 2,000,000`, we would have used `21` bits.
* The distance fits in the remaining bits.
  * A `Long` has 63 usable bits for non-negative values, leaving 63-20 = 43 bits for distance.
  * Our largest pushed distance is about $10^9 < 2^{30}$.
  * So, it uses at most 30 + 20 = 50 bits.
* The key stays non-negative.
  * Because it never reaches bit 63 (the sign bit).

---

###### How does it work?

```kotlin

value shl count // Move the binary bits of `value` to the left by `count` positions.

```

* For example, suppose `value = 5`.
* The binary representation of `5` is: `0101`.
* Now:

```kotlin

5 shl 4 // Move every bit four positions to the left.

```

* Before:

```markdown

0000 0101

```

* After:

```markdown

0101 0000

```

* Notice what happened.
* **We created four empty zero bits on the right**.

```markdown

0101 0000
     ↑↑↑↑
     empty space

```

* Mathematically:

```markdown

5 = 5

5 shl 4
= 5 × 2^4
= 5 × 16
= 80

```

* So:

```kotlin

x shl n // It is generally equivalent to: x * 2^n when overflow/sign issues do not interfere.

```

* When we move a value to the left, we get:

| Distance at the left side | Empty / Zero reserved space for the vertex |
|---------------------------|--------------------------------------------|

```markdown

┌────────────────────────────────┬────────────────────────────────┐
│             Distance           │         EMPTY / ZERO           │
└────────────────────────────────┴────────────────────────────────┘

```

* And then, we can fill the empty/zero/reserved space for the vertex value.

---

* `shl` opens empty slots and `or` fills them.
* Decoding: 
  * Shift right to see the floor, mask to see the room.
  * `ushr  20` and `and 0xFFFFF`.

---

##### Bitwise OR

```markdown

`or` = bitwise OR that we write as `|` or by using the `or`

key = (distance << 20) | vertex

key = distance shl 20 or vertex

```

* `or` = For each bit position, the result is 1 if either input has a 1 there.
* For example:

```markdown

0101
OR
0011
----
0111

```

---

##### The mask

* A bit is the smallest unit in the binary.
* We represent it either as `0` or as `1`.
* A mask is a filter we apply to get the specific information.

###### How do we use it?

* Suppose we have:

```markdown

Original value:

10110110

```

* And we only want the last four bits:

```markdown

10110110
    ^^^^

```

* We create a mask:

```markdown

00001111

```

* And apply it:

```markdown

Original:  10110110
Mask:      00001111
           --------
Result:    00000110

```

* The result is:

```markdown

00000110

```

* This is possible because the mask has the following property (characteristic):

> Only if both the bits are `1`, it gives `1`. 
> Otherwise, it gives `0`.
> In other words: `1` gives the original bit, whereas `0` always gives `0`.
> It means that the information that we want to avoid, we use `0`.
> Otherwise, we use `1`.
> Because `0` will give `0`, whereas `1` will give the original value!

###### When and why do we use it?

* When we want to apply a filter on bits.
* We use it to apply a filter on bits to keep, remove, check, or modify them.
* We apply it on the bits that we are interested in, and to ignore other bits.

---

###### The mask: 0xFFFFF

* `0x` means the number is written in **hexadecimal** (base 16).
* Each hex digit stands for exactly 4 bits.
* `F` is the largest hex digit (15), which is `1111` in binary.
* So, five `F`s are `5 * 4 = 20 bits.
* And all the bits are `1`.

```markdown

0xFFFFF = 1111 1111 1111 1111 1111   (binary)
        = 1,048,575                    (decimal)
        = 2^20 − 1

```

* Any value with all its 1-bits in the low positions is called a `mask`.
* It says: **Keep these positions**.
* $2^{20}$ is a `1 followed by 20 zeros`.
* And when we subtract it by `1`, it turns all the zeros into `1`.
* This is like subtracting `1000 - 1 = 999`.

---

**The `and` operator: bitwise AND**

```markdown

0101
AND
0011
----
0001

```

* If both the bits are `1`, then only it results into `1`.
* Otherwise, everything is `0`.
* The low 20 bits (mask = 1) are copied unchanged. 
  * That's the vertex.
* Every bit above (mask = 0) is cleared. That removes the distance.
* Let us understand this with an example.
* Distance = 1234
* Vertex = 567890
* `1234` in hex = `4D2`
* `567890` in hex = `8AA52` (Exactly 5 hex digits, which are 20 bits).
* Shifting left by 20 bits is shifting by 5 hex digits. How?
* Because one hex digit is exactly 4 bits.
* So, 20 bits is 20/4 = 5 hex digits.
* And shifting left by 20 bits adds five hex zeros to the end of the number.
* For example, in decimal, multiplying by 10 adds zero at the end.
* 42 * 10 = 420.
* Multiplying by 1,000 = 10^3 adds three zeros: 42,000.
* The reason is that each decimal position is worth 10 times the one to its right.
* For example: 1, 10, 100, 1000, and so on...
* Multiplying by 10 moves every digit one position left, and the empty position on the right side gets a zero.
* The rule: In base b, multiplying by b^k adds k zeros at the end.
* The same rule in binary and hex:
* Binary (base 2): Multiplying by 2^k adds k zeros.
  * That is what `shl k` does.
  * `x shl k = x * 2^k`.
* Hex (base 16): Multiplying by 16^k adds k hex zeros.
* Now, 16 = 2^4.
* So:

$2^{20} = 2^{4 * 5} = (2^{4})^{5} = 16^{5}$.

* So, `x shl 20` multiplies x by 2^20, which is the same as multiplying by 16^5. 
* In hex, multiplying by 16^5 adds five hex zeros.

```markdown

x shl 20 = x * 2^20 = x * 16^5 = add 5 zeros in hex.

```

| Hex | Bits |   | Hex | Bits |
|:---:|:----:|:-:|:---:|:----:|
| 0   | 0000 |   | 8   | 1000 |
| 1   | 0001 |   | 9   | 1001 |
| 2   | 0010 |   | A   | 1010 |
| 3   | 0011 |   | B   | 1011 |
| 4   | 0100 |   | C   | 1100 |
| 5   | 0101 |   | D   | 1101 |
| 6   | 0110 |   | E   | 1110 |
| 7   | 0111 |   | F   | 1111 |

* So, to turn any binary number into hex, split the binary representation into groups of 4 bits from the right.
* And replace each group with its equivalent hex digit.
* Each group converts on its own, without affecting the others.
* Because each group's place value is a power of 16.
* The bits at positions 4k to 4k + 3 together make up the 16^k digit.
* A 4-bit group is called a nibble, half of an 8-bit byte.
* 1 byte = 8 bits.
* Now, we apply this to our example.
* Distance = 1234 = 0x4D2.
* In binary, grouped in fours:

```markdown

0x4D2  =  0100 1101 0010
           4    D    2

```

* Shift left by 4 (one group): Every bit moves 4 places left, and a new group of `0000` appears on the right:

```markdown

0100 1101 0010 0000   =  0x4D20
 4    D    2    0

```

* The hex digits are unchanged.
* They just move one place left, with a 0 (zero) added.
* Shift left by 20 (five groups):

```markdown

0100 1101 0010 0000 0000 0000 0000 0000   =  0x4D200000
 4    D    2    0    0    0    0    0
                └──── five empty slots ────┘

```

* Then `or 0x8AA52` (the vertex, exactly 5 hex digits) fills those five slots:

```markdown

    0x4D2 00000
or        8AA52
  = 0x4D2 8AA52   →  distance and vertex sit side by side

```

* In decimal, 0x4D28AA52 - 1,294,510,674, the same key as before.

---

**When and why does it work?**

* It only works when the shift is a multiple of 4.
* A shift that is not a whole nibble moves the bits across group boundaries so that every hex digit changes.
* For example:

|     Shift    |   Result   | Same digits as 4D2? |
|:------------:|:----------:|:-------------------:|
| 0x4D2 shl 1  | 0x9A4      | ✗ all digits change |
| 0x4D2 shl 2  | 0x1348     | ✗                   |
| 0x4D2 shl 3  | 0x2690     | ✗                   |
| 0x4D2 shl 4  | 0x4D20     | ✔ one zero added    |
| 0x4D2 shl 20 | 0x4D200000 | ✔ five zeros added  |



---

**How do we decode?**

```kotlin

val distance = key ushr 20               // shift right: remove the room number, keep the floor
val vertex   = (key and 0xFFFFF).toInt() // keep only the low 20 bits

```

* `0xFFFFF`, which is equivalent to `(1L shl 20) - 1)`, are 20 bits, a mask.
* When we use it with `and` (after `and`), it clears every bit above position 20 and keeps the vertex.
* Let us understand it with a working example.
* distance = 5 = 101 in binary, and vertex = 3 = 11 in binary.

```markdown

distance shl 4   = 101 0000     (80)
             or    000 0011     ( 3)
key              = 101 0011     (83)

```

* Decoding:

```markdown

83 ushr 4 = 101 = 5

83 and 1111 = 0011 = 3

```

* Another example:
* Distance = 1234 = which is in binary = 00000000010011010010 
* Vertex = 567890 = which is in binary = 10001010101001010010
* `1234 shl 20` = 1234 * 1,048,576 = 1,293,942,784
* `1,293,942,784 or 567890` → key = 1,294,510,674
* `key ushr 20` → 1234
* `key and 0xFFFFF` → 567890


---

* Each edge holds the reference of the next edge.
* And we have two graphs: Original and reversed.
* So, it will be like:

```markdown

headF[u] -> edge 0 -> edge 3 -> edge 5
headF[v] -> edge 1 -> edge 4

```

* And:

```markdown

headR[u] -> original incoming edges
headR[v] -> original incoming edges

```

* Breakdown:

|  Array  | input           | output                                          |                               Purpose                               |
|:-------:|-----------------|-------------------------------------------------|:-------------------------------------------------------------------:|
|  headF  | fromVertexIndex | edgeIndex                                       |         Edge index of the first outgoing edge of the vertex         |
|   toF   | edgeIndex       | Destination vertex index                        |                       Destination of the edge                       |
| weightF | edgeIndex       | Weight of the edge                              |                         Weight of the edge                          |
|  nextF  | edgeIndex       | Next edge (Edge index) of the `fromVertexIndex` |            Index of the next outgoing edge of the vertex            |
|  headR  | fromVertexIndex | edgeIndex                                       |         Edge index of the first reversed edge of the vertex         |
|   toR   | edgeIndex       | Destination vertex index                        |                  Destination in the reversed graph                  |
| weightR | edgeIndex       | Weight of the edge                              |                     Weight of the reversed edge                     |
|  nextR  | edgeIndex       | Next edge (Edge index) of the `fromVertexIndex` | Index of the next outgoing edge of the vertex in the reversed graph |


* The benefit is to be able to use primitive `int` instead of custom object (`Edge`).
* And when we use primitive `int` type instead of custom object, it solves memory usage problem. 
* Also, an array is a contiguous data structure. 
  * So, we get the benefit of better cached memory due to sparse memory locality.
  * For more information on how an array has better benefit of cached memory, check:
  * [questionsOnBasicDataStructures.md](../../../../../02dataStructures/courses/uc/module01BasicDataStructures/questionsOnBasicDataStructures.md)
* 

* ![Adjacency Lists vs Forward-Star Graph Storage-1 - 01.webp](../../../../../../assets/images/03graph/courses/uc/module06advancedShortestPathProject/part04Assignment/01socialNetworkDistance/010Adjacency%20Lists%20vs%20Forward-Star%20Graph%20Storage-1%20-%2001.webp)

* ![Parallel Arrays vs. Adjacency Lists Infographic-2.webp](../../../../../../assets/images/03graph/courses/uc/module06advancedShortestPathProject/part04Assignment/01socialNetworkDistance/020Parallel%20Arrays%20vs.%20Adjacency%20Lists%20Infographic-2.webp)


* How do we build these arrays?
  * Based on the input and input order.
* Input gives:
  * from, to, weight
  * Based on this order and value, each vertex and edge gets an index.
* The insertion logic follows:

```kotlin

fun addEdge(from: Int, to: Int, weight: Long) {
  require(from in 0 until vertexCount)
  require(to in 0 until vertexCount)
  require(weight >= 0)
  require(edgeIndex < edgeCapacity)

  // Link this edge to the previous first edge.
  nextF[edgeIndex] = headF[from]

  // Make this edge the new first edge.
  headF[from] = edgeIndex

  // Store this edge's information.
  toF[edgeIndex] = to
  weightF[edgeIndex] = weight  
    
  // Reserve the next edge index.
  edgeIndex++
}

```

* For example, initially, `headF[0] = -1`.
* Now, we insert the first edge (Edge `0`):

```markdown

Edge index: 0
From: A (The vertex A gets the index `0`)
To: D (The vertex D gets the index `1`)
Weight: 7 (The edge A → D gets the value `7` of this edge index, which is `0`.

```  

* And the code:

```kotlin

nextF[0] = headF[0] // -1
// headF[0] = The outgoing edge of vertex index `0` is edge index `0`.
// Vertex index `0` = A; and edge index `0` = A → D
headF[0] = 0
```

---

* The next edge is:

```markdown

Edge index: 1
From: A (Vertex index)
To: B (Destination vertex index)
Weight: 4 (Weight of the edge at this edge index)

```

* And the code:

```kotlin

// Recall the last value of `headF[0]`. It is `0`.
nextF[1] = headF[0] 
headF[0] = 1

```

---

* How do we use these arrays?