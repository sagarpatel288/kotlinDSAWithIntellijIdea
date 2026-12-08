# Decimal Position and Weight

* The familiar (normal, regular, conventional, daily) digit (number) system is the decimal where we use numbers like 0, 1, 2, 3, 4, 5, 6, 7, 8, and 9.
* They are a total of `10` numbers (symbols).
* It is the decimal representation.
* Decimal means where the base of the number is `10`.
* That is why we call it a decimal (-number-) system or the base-10 system.

**How does it have base-10?**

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

# Binary System

* Another number system uses only two digits: `0` or `1`.
* We call it the Binary (-number-) system or the base-2 system.
* A bit is the smallest unit in binary.
* In other words, a single digit of the binary is called a bit.
* It can be `0` or `1`.
* The binary (or base-2) system represents any number using only two digits: `0` or/and `1`.

---

* One bit, `0` or `1` gives us two possible combinations.
* It can be `0` or `1`.

$2^{1} = 2$

* What if we have two bits?

| Bit 1 | Bit 2 | Combination |
|:-----:|:-----:|:-----------:|
| 0     | 0     | 00          |
| 0     | 1     | 01          |
| 1     | 0     | 10          |
| 1     | 1     | 11          |


* We now have four possible combinations:

$2^{2} = 4$

* If we have 3 bits:

$2^{3} = 8$

* If we have 8 bits:

$2^{8} = 256$

* The general formula is:
* If we have `n` bits, the total number of possible combinations is:

$2^n$

---

* A group of 8 bits is called a byte.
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
> For the binary system, weight increases as we go from the right to the left (or from low to high) in the multiplication of `2`.


| Position | 7   | 6  | 5  | 4  | 3 | 2 | 1 | 0 |
|----------|-----|----|----|----|---|---|---|---|
| Weight   | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

* For example, consider a decimal number, 13.
* It's binary representation is:

```markdown

Decimal: 13

Binary:  1101

```

* Let us see it bitwise:

| Bit position | 3 | 2 | 1 | 0 |
|:------------:|:-:|:-:|:-:|:-:|
| Binary digit | 1 | 1 | 0 | 1 |
| Value        | 8 | 4 | 2 | 1 |

* Therefore:

$13 = 8 + 4 + 0 + 1 = 13$

* And:

$13_{10} = 1101_{2}$

* Every position represents a power of 2.

| Bit position | Value (weight) |
|:------------:|:--------------:|
| 0            | \(2^0 = 1\)    |
| 1            | \(2^1 = 2\)    |
| 2            | \(2^2 = 4\)    |
| 3            | \(2^3 = 8\)    |
| 4            | \(2^4 = 16\)   |
| 5            | \(2^5 = 32\)   |
| 6            | \(2^6 = 64\)   |
| 7            | \(2^7 = 128\)  |

* The further left we go, the greater the power of 2, the higher the decimal value we get.
* That's why we call the **left positions higher bit positions**.
* And the further right we go, the smaller the power of 2, the smaller the decimal value we get.
* That's why we call the **right positions lower bit positions**.

| Bit position | Decimal value |
|:------------:|:-------------:|
| 0            | 1             |
| 1            | 2             |
| 2            | 4             |
| 3            | 8             |
| 4            | 16            |
| 5            | 32            |
| 6            | 64            |
| 7            | 128           |



---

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

# Hexadecimal System

* We saw that Binary uses only two symbols: `0` and `1`.
* Another number system uses sixteen symbols: `0` to `9`, and `A` to `F`.
* We call it the Hexadecimal, or base-16 system.
* These 16 symbols are as following:

* Comparing the Hex symbols with the Decimal symbols: 

| Hexadecimal | Decimal |
|:-----------:|:-------:|
| 0–9         | 0–9     |
| A           | 10      |
| B           | 11      |
| C           | 12      |
| D           | 13      |
| E           | 14      |
| F           | 15      |

* Comparing the Hex symbols with Bits:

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
* Hex symbol `F` means `1111`.
* We have a total of 32 `1`s.
* So, `32/4 = 8F`.
* Hence, we can represent the given binary value in the hex system as:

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

$0xF = 2^{4} - 1 = 15$
$0xFFFF = 2^{16} - 1 = 65535$
$0xFFFFF = 2^{20} - 1 = 1048575$

---