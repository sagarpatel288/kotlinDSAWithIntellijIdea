# `or`: Bitwise OR

* Compares two corresponding bits.
* If either bit is `1`, the resulting bit is `1`.
* Otherwise, the resulting bit is `0`.
* Following is the truth table for `or`:

| A | B | A OR B |
|:-:|:-:|:------:|
| 0 | 0 | 0      |
| 0 | 1 | 1      |
| 1 | 0 | 1      |
| 1 | 1 | 1      |


```markdown

a:                1100 //Decimal 12
b:                1010 //Decimal 10
                  ----
a `or` b result:  1110 //Decimal 14

```


# `and`: Bitwise AND

* Compares two corresponding bits.
* Only if both the bits are `1`, the resulting bit is `1`.
* Otherwise, the resulting bit is `0`.
* Following is the truth table for `or`:

| A | B | A AND B |
|:-:|:-:|:------:|
| 0 | 0 | 0      |
| 0 | 1 | 0      |
| 1 | 0 | 0      |
| 1 | 1 | 1      |


```markdown

a:                 1100 //Decimal 12
b:                 1010 //Decimal 10
                   ----
a `and` b result:  1000 //Decimal 8

```


# shl: Shift Left

* Suppose we have:

```kotlin

val number = 5

```

* It's Binary representation is:

```markdown

101

```

* Now:

```kotlin

val result = number shl 2

```

* We are asking the computer: Move all the bits two positions to the left.
* So, before:

```markdown

101

```

* And after:

```markdown

10100 // Which is 20 in decimal

```

* Why is the result 20? How?
* Because shifting a binary number (bit) left by one position is equivalent to multiplying it by 2, assuming no overflow.
* Therefore:

$5 * 2^{2} = 5 * 4 = 20$

* General formula:

$N \text{ shl k} = N * 2^{k}$

---

**What to remember?**

* `shl k` adds (appends) `k` zeros (suffixes), where we can put another value that fits within `k` bits.

---

**When do we use shl?**

* When we need to reserve space for another value or move a value into a particular bit position.
* For example:
* Suppose that we have two numbers:

```kotlin

val age = 25
val score = 90

```

* And we want to store both numbers inside a single integer.

---

**But how can we store two integers into one? How can one integer hold two different values? How is it possible?**

* Because an integer is already represented using bits.
* And we can divide those bits into separate regions.
* And assign each region to a different value.
* For example, suppose we decide:
* First 8 bits: age
* Next 8 bits: score
* Then, our single integer will contain:

```markdown

A 16-bit packed integer:

00011001    01011010
Age(25)     Score(90)

```

* The important idea:
* We are not combining two numbers mathematically via addition or multiplication.
* We are assigning specific bit positions to specific values.
* **This is possible only when the values that we want to fit in do not overflow the type limit when we combine them.**

---

**But how do we do that? How do we get packed type?**

* We use **shl**.

```kotlin

val age = 25

val shiftedAge = age shl 8

```

* Why did we shift it by 8?
* Because we want to reserve the lower 8 bits for another value.
* For example, suppose we have:

```markdown

|       Age       |      Score      |
|     8 bits      |     8 bits      |
|    bits 8-15    |    bits 0-7     |

```

* We determine the bit's position by counting from the right, starting at zero, moving towards the left.
* When we shift (move) a number left by 8, every bit moves 8 positions to the left (towards the higher positions).
* Then, shifting the age left by 8 moves the bits of age into positions 8 - 15.
* For example, initially, before shifting the age to the left:

```markdown

Original age:

Bit position:  7 6 5 4 3 2 1 0
Bit value:     0 0 0 1 1 0 0 1

```

* Then, we shift the age left by 8 using: `age shl 8`.
* And shifting by 8 means leaving 8 trailing zeros behind.
* So, we get:

```markdown

Original positions:

                         4 3 2 1 0
                         1 1 0 0 1

After shifting left by 8:

Bit positions:  12 11 10 9 8 7 6 5 4 3 2 1 0
                 1  1  0 0 1 0 0 0 0 0 0 0 0
                 └─────────┘ └─────────────┘
                   Age          Empty space
                 (8–12)          (0–7)

```

* Notice that the original rightmost bit was at position 0, but then it moves to position 8.
* The next original bit (as we move towards left) was at position 1, but then it moves to position 9.
* And so on...
* So now, the original bits of the age occupy the positions 8-12, but we reserve an entire 8-bit field for the age.
* So, the reserved bit positions of the age becomes: 8-15, making it a total of 8-bit field for the age.
* The actual bit positions 8-12, because the decimal value, `25` needs only 5 bits.

---

**How to remember?**

> New position = Original position + Shift amount

**Also remember:**

* When we shift (move) the bits by `x`, it leaves exactly `x` zeros for another value.

---

* For example, in a hotel, a room number 1204 means floor 12, room 04.
* One number carries two facts, two information.
* How do we decode these two facts? 
* Floor: 1204 / 100 = 12
* So, dividing the key by 100 gives us the floor 12.
* Similarly, key mod 100 gives us the room number on that floor.
* Room on that floor: 1204 mod 100 = 04
* This structure also sorts the information.
* For example, if we sort room numbers, every room on the floor 3 comes before any room on the floor 4. 
* Because the floor sits in the "more important" digits (place).
* However, this works only because each floor has fewer than 100 rooms.
* If rooms are numbered 00-99, a floor can have up to 100 rooms, and the scheme works.
* If rooms are numbered 01-100, there are still 100 rooms, but room 100 breaks it.
* Because floor 12, room number 99, → 1200 + 99 = 1299 (Decodes back to floor 12, room 99).
* But floor 12, room number 100, → 1200 + 100 = 1300 overflows and breaks the decoding (decryption).
* It means that we design the packing (encryption) and unpacking (decryption) formulas based on the maximum value.
* 
---

* We treat (consider) the vertices as indices.
* For 1m vertices, the range of these vertices (indices) are from 0 to 999,999.
* We want to reserve the positions (bits) to fit these vertices.
* We consider the maximum value: 999,999
* How many bits do we need to reserve for the vertex indices?

---

* The total number of vertices are: 

$$
1 &le; n &le; 1 000 000
$$

* Vertices are numbered 1 to n.
* The code subtracts 1 to make it 0-based indexed.
* So, the indices (vertices) we actually store are:

$$
0,1,2,...,n - 1 ⇒ \text{ The largest possible index = } 999,999 
$$

* Now, we will learn how many bits we need to fit the vertex ID that ranges from 0 to 999,999.
* So that we can reserve those bits accordingly and perform the packing (two values into one box).
* Now, a suitcase lock has 3 dials, each showing a digit 0-9.
* The first dial has 10 choices.
* And the second dial has also 10 choices.
* If we consider the first and the second dial, it makes 10 * 10 = 100 possible combinations (00 to 99).
* And the third dial has also 10 choices.
* That makes 100 * 10 = 1000 possible combinations (000 to 999).
* So, 10 choices for each dial and 3 dials, together they make $10^3 = 1000$ combinations. 
* Similarly, bits are dials and each dial has only two possible values: 0 or 1.
* When we have 2 bits, we get $2^2 = 4$ possible combinations.
* When we have 3 bits, we get $2^3 = 8$ possible combinations.
* Each extra bit doubles the count.
* Now, we think about this the other way around.
* We need $2^2 = 4$ bits when we have 2 dials where each dial has 2 different possible values: 0 or 1.
* We need $2^3 = 8$ bits when we have 3 dials where each dial has 2 different possible values: 0 or 1.
* We need $2^10 = 1024$ bits when we have 10 dials where each dial has 2 different possible values: 0 or 1.
* We can consider the dial as an index or ID that ranges from 0 to 999,999.
* Now, $2^19 = 524,288$.
* And $2^20 = 1,048,576$.
* It means that if we use $2^19$, we can't fit 1m indices (decimal numbers).
* So, to fit 1m indices (decimal numbers), we need to $2^20$ different values (combinations).
* And to fit $2^20$ different combinations (values), we need 20 bits.
* Another way to think about it is that when we convert the decimal number 999,999 into binary, we get a total of 20 bits.
* It means that we need $2^20$ bits when we have 1m unique indices.
* It means that we need to shift the original value by `20` bits to fit in, to make the room (space) for the vertex ID.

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

left compartment (higher positions) = distance
right compartment (lower positions) = vertex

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

## Why is it possible?

* The vertex fits in 20 bits (positions 0-19) **fixed width**.
  * Vertices are 0..999,999 and $2^{20} = 1,048,576 > 999,999$.
  * But if we had `n = 2,000,000`, we would have used `21` bits.
* The distance fits in the remaining bits.
  * A `Long` has 63 usable bits for non-negative values, leaving 63-20 = 43 bits for distance.
  * Distance starts at bit `20` and can use everything up to bit `62`.
  * But our largest pushed distance is about $10^9 < 2^{30}$.
  * So, the distance uses at most 30 of them.
* So, the `Long` uses at most 30 + 20 = 50 bits.
* The key stays non-negative.
  * Because it never reaches bit 63 (the sign bit).

---

## How does it work?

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

# Mask

* A bit is the smallest unit in the binary.
* We represent it either as `0` or as `1`.
* A mask is a filter we apply to get the specific information.
* A mask is a value that we often use with bitwise operators.

## How do we use it?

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
and Mask:  00001111
           --------
Result:    00000110

```

* The result is:

```markdown

00000110

```

* This is possible because the mask with "and" has the following property (characteristic):

> Only if both the bits are `1`, it gives `1`.
> Otherwise, it gives `0`.
> In other words: `1` gives the original bit, whereas `0` always gives `0`.
> It means that the information that we want to avoid, we use `0`.
> Otherwise, we use `1`.
> Because `0` will give `0`, whereas `1` will give the original value!

## When and why do we use it?

* When we want to apply a filter on bits.
* We use it to apply a filter on bits to keep, remove, check, or modify them.
* We apply it on the bits that we are interested in, and to ignore other bits.

---

* Take the 8-bit value x = 1011 0110 and the mask m = 0000 1111 (the low 4 bits):

|   Expression  |   Result  |                          What it does to the masked positions                         |
|:-------------:|:---------:|:-------------------------------------------------------------------------------------:|
| x and m       | 0000 0110 | Keep the low 4 bits, clear the rest. (This is what we did for the vertex.)            |
| x or m        | 1011 1111 | Set the low 4 bits to 1, keep the rest.                                               |
| x xor m       | 1011 1001 | Flip the low 4 bits, keep the rest.                                                   |
| x and m.inv() | 1011 0000 | Clear the low 4 bits, keep the rest. (inv() turns every 1 into 0 and every 0 into 1.) |

---

## The mask: 0xFFFFF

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

# Two's complement

* We can use 8-bits to represent numbers.
* But how do we represent and distinguish positive and negative numbers for the same bits?
* We use convention.
* There are different conventions, but mostly we use "two's complement".
* For example:

```markdown

00000101 = +5
11111011 = -5

```

* When the left most bit is `0`, it indicates the positive value.
* When the left most bit is `1`, it indicates the negative value.

---

**How do we convert the positive value into a negative value?**

* Normal (positive) representation of the decimal `5` in binary is:

```markdown

+5 = 00000101

```

* Now, we invert all the bits.
* We change every `0` into `1`, and every `1` into `0`.
* We call this operation: bitwise NOT

```markdown

Original:  00000101
Inverted:  11111010

```

* Then we add `1`:

```markdown

  11111010
+ 00000001
----------
  11111011

```

* Therefore:

```markdown

+5 = 00000101
-5 = 11111011

```

---

**Why do we call this process: Two's complement?**

* The name comes from the mathematical relationship.
* For an n-bit number, the negative representation of a positive value `x` is:

$$2^{n} - x$$

* For our 8-bit example:

$$2^{8} - 5 = 256 - 5 = 251$$

* And the decimal `251` in binary is:

```markdown

11111011

```

The same bit pattern represents:

* Unsigned interpretation: 251
* Signed two's-complement interpretation: -5
* The bit themselves do not tell us whether the value is signed or unsigned.
* It is the interpretation that determines the value.

---

**What is the range of an 8-bit signed integer?**

* With 8-bits, we have 256 possible bit patterns.
* Two's complement divides them into:

|    Range   | Number of values |
|:----------:|:----------------:|
| -128 to -1 | 128              |
| 0 to 127   | 128              |
| Total      | 256              |

* The general formula for an n-bit signed two's complement integer is:

$$-2^{n - 1} \text{ to } 2^{n - 1} - 1$$

* For 8-bits:

$$-2^{7} \text{ to } 2^{7} - 1$$

$$-128 \text{ to } 127 $$

---

**How does two's complement apply to real-world computation?**

| Kotlin type | Bits |           Minimum          |          Maximum          |
|:-----------:|:----:|:--------------------------:|:-------------------------:|
| Byte        | 8    | -128                       | 127                       |
| Short       | 16   | -32,768                    | 32,767                    |
| Int         | 32   | -2,147,483,648             | 2,147,483,647             |
| Long        | 64   | -9,223,372,036,854,775,808 | 9,223,372,036,854,775,807 |

---

# Shift right

* Suppose that we have an 8-bit binary number: 0001 1000

| Positions | 4  | 3 | 2 | 1 | 0 |
|-----------|----|---|---|---|---|
| Decimal   | 16 | 8 | 4 | 2 | 1 |
| Binary    | 1  | 1 | 0 | 0 | 0 |

* In decimal, it is 16 + 8 = 24.
* Now, we shift it right by 2 positions:

Before: 0001 1000
After:  0000 0110

* The two rightmost bits are discarded, and two zeros enter from the left.
* The result is:

$$24 \div 2^2 = 6$$

* This is the basic idea of a right shift.

## shr: Arithmetic (Signed) right shift

Original: 1111 0000

* The leftmost bit is `1`.
* It indicates a negative number in signed two's complement representation.

```markdown

11110000
  shr 2
--------
11111100

```

* The leftmost bit is copied to preserve the negative sign.
* Result:

```markdown

11111100 = -4

```

## ushr: Unsigned (Logical) shift right

```markdown

11110000
 ushr 2
--------
00111100

```

* Zeros enter from the left.
* Result:

```markdown

00111100 = 60

```

| Operator | Resulting bits | Signed interpretation |
|:--------:|:--------------:|:---------------------:|
| shr 2    | 11111100       | -4                    |
| ushr 2   | 00111100       | 60                    |

* `shr` fills with 1.
* `ushr` fills with 0.

---

**Social network distance: Vertices and Distance**


```markdown

Bit 63                              Bit 0
+---+--------------------------------+--------------------+
| 0 |          Distance              |   Vertex index     |
+---+--------------------------------+--------------------+

```

* We deliberately keep the bit 63 equal to zero.
* Because it is a signed bit.
* If the bit 63 becomes `1`, the packed value becomes negative.
* A negative packed value could interfere with the ordinary numerical ordering of our priority queue.
* Therefore, we ensure that:
* Distance fits in the available 43 bits.
* Vertex fits in the available 20 bits.
* Bit 63 remains zero.

---

| Operator |            Full name            | What happens to leftmost positions? |
|:--------:|:-------------------------------:|:-----------------------------------:|
| shr      | Signed (arithmetic) right shift | Copies the original sign bit        |
| ushr     | Unsigned (logical) right shift  | Always fills with zeros             |

* The difference matters because we may want to keep the positive number positive, and the negative number negative.

---

# shl and or

* `shl` opens empty slots and `or` fills them.
* For example:
* Suppose that the decimal distance is `3` and decimal vertex is `5`.
* Now, we want to reserve the lower 4 bits for a vertex, and put the distance above them at higher bit positions.


```markdown

Bit positions:

       Distance       Vertex
    7  6  5  4 | 3  2  1  0
   -------------------------
    ?  ?  ?  ? | ?  ?  ?  ?

```

* Now, the binary representation of the decimal distance `3` and decimal vertex `5` are:

```markdown

Distance = 3 = 0011

Vertex   = 5 = 0101

```

* We want distance to occupy the lower bits 4-7, not bits 0-3.
* So first, we need to move the distance to the left.

```kotlin

val shiftedDistance = 3 shl 4

```

```markdown

Before shifting
0000 0011
Decimal 3

After shifting left by 4
0011 0000
Decimal 48

The original bits moved four positions to the left. Four zero positions appeared on the right.

```

* In Kotlin:

```kotlin

val shiftedDistance = 3 shl 4

```

* The rule is:

> If the lower N bits belong to one value, shift the other value left by N positions to place it above them.
> In other words, we shift the value to the left by the positions the other value will require.
> For example, if the value at the lower bit positions require 20 bits, we shift the value left by 20 bits.

* Once we shift the value to the left, we get space to fit (allocate) another value.
* How do we fit the other value at these lower bit positions?
* We use the `or` operator.

```markdown

Shifted distance = 00110000
Vertex           = 00000101

```

* We want to combine them into one number.
* So, we use bitwise `or`.
* In Kotlin:

```kotlin

val packed = shiftedDistance or vertex

```

* So, it becomes:

```markdown

Shifted distance: 00110000
or Vertex:        00000101
                  ---------
Result:           00110101

```

* Distance occupies the upper section (bit positions).
* Vertex occupies the lower section (bit positions).
* And there is no conflicts (overlapping) between their 1-bits.
* And, the packed value becomes:

```markdown

Distance = 3
Vertex   = 5

Packed   = 53

```

---

**How do we unpack the value?**

* The packed value is:

```markdown

Packed = 00110101

```

* We want to recover:

```markdown

Distance = 3
Vertex   = 5

```

* We use two different extraction operations.
* We know the partition.
* We know that the upper (first) 4 bits represent the distance.
* And we know that the lower (last) 4 bits represent the vertex.
* Hence, we create a mask accordingly.
* For example, to extract the lower 4 bits (vertex), we use the mask:

```markdown

Mask = 00001111

```

* And then we use the bitwise `and` operator:

```kotlin

val vertex = packed and vertexMask

```

* It gives:

```markdown

Packed:     00110101
and Mask:   00001111
            --------
Result:     00000101 = Which is decimal 5, the vertex  value! We extracted the vertex from the packed value! 

```

**How do we extract the distance?**

* To extract the distance (upper bits), we use `ushr`.
* The original packed value is:

```markdown

00110101

```

* Earlier, we shifted the distance by 4.
* Now, to recover (extract) the distance, we shift it to the right side by 4.
* But, we use `ushr` instead of `shr`.

```kotlin

val distance = packed ushr 4

```

```markdown

Before (The packed value is):

00110101

Shift right by 4:

00000011 = Which is 3, that is the distance value! We extracted (recovered) the distance!

```

---

So, the process becomes:

* Shift left by the bit positions we need the other value to fit in: (shifted = distance shl 20).
* Fit in the other value: (packed = shifted or vertex)
* We create a mask to extract the vertex (1-bits).
* The mask will have as many `1`s as the total bits of the vertex (the entity that we want to extract).
* For example, if the total bits of the vertex is `4`, then the mask size will be `4`, and each bit will be `1` only.
* If the total bits of the vertex is `20`, then the mask size will be `20`, and each bit will be `1` only.
* Extract the vertex: (vertex = packed and mask)
* Extract the distance: (distance = packed ushr 20) // Assumes that the vertex occupies lower 20 bit positions.

---