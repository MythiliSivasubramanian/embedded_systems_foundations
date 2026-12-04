## Number Systems and Conversions
This document currently covers hexadecimal (Base-16) and decimal (Base-10). Other number systems and conversions will be added as I learn them.

- 1. Hexadecimal number system
  2. Conversion
      - Hexadecimal to Decimal
      - Decimal to Hexdecimal
  3. Hexadecimal addition
  4. Hexadecimal subtraction
      - Using borrowing
      - Using Two's Complement
  5. Binary number system
      - Binary to Decimal
      - Decimal to Binary
      - Binary to Hexadecimal
      - Binary addition

### 1. Understanding the Hexadecimal Number System:

The hexadecimal number system uses Base-16. It uses 16 symbols: `0–9` and `A–F`. 
`A = 10`, `C = 12`, and `F = 15`. Everything else is just ±1 away from those three.

| Hex | `0–9` | `A` | `B` | `C` | `D` | `E` | `F` | `10` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Dec** | `0–9` | `10` | `11` | `12` | `13` | `14` | `15` | `16` |

After F, the next hexadecimal number is 10, which represents decimal 16. Hexadecimal digits are case-insensitive. Both A and a represent decimal 10.

#### Hexadecimal notation in programming:
In C, hexadecimal numbers are written using the prefix 0x. Examples,

```text
0x10   // Decimal 16
0xFF   // Decimal 255
0x2B5  // Decimal 693
```

The 0x prefix tells the compiler that the number is hexadecimal.


### 2. Conversion
#### Hexadecimal to Decimal Conversion:
To convert hexadecimal to decimal, multiply each digit by its corresponding power of 16, starting from the rightmost digit.

#### Powers of 16 to Keep Handy
* 16⁰ = 1
* 16¹ = 16
* 16² = 256
* 16³ = 4,096
* 16⁴ = 65536

#### Example: Convert `2B5` to Decimal:
1. Break down by position: `(2 × 16²) + (B × 16¹) + (5 × 16⁰)`
2. Swap letters: `(2 × 256) + (11 × 16) + (5 × 1)`
3. Add: `512 + 176 + 5` = **`693`**

**Step 1:** Identify the position of each digit.

```text
    2     B     5
   16²   16¹   16⁰
```
**Step 2:** Replace the hexadecimal letter with its decimal value.

B = 11

**Step 3:** Multiply each digit by its positional value and add the result

```text
2 * 16^2 + 11 * 16^1 + 5 * 16^0
= 2 * 256 + 11 * 16 + 5 * 1
= 512 + 176 + 5
= 693
```

Final Answer is 0x2B5 = 693 (Decimal)

#### Example 2: Convert 3A4 to decimal

```text
3A4:
= 3 * 16^2 + 10 * 16^1 + 4 * 16^0
= 768 + 160 + 4
= 932
```
Therefore 0x3A4 = 932 (Decimal)

### Decimal to Hexadecimal Conversion:

Repeatedly divide the decimal number by `16`. Keep track of the **remainders**, convert any `10–15` to `A–F`, and read them **bottom-to-top**.

#### Example: `419` to Hex
1. `419 ÷ 16` = `26` remainder **`3`**
2. `26 ÷ 16` = `1` remainder **`10`** ➔ **`A`**
3. `1 ÷ 16` = `0` remainder **`1`**

Read bottom-to-top -> **`1A3`**

### Hexadecimal Addition

Hexadecimal addition works similarly to decimal addition, but the base is 16 instead of 10. Add the digits column by column, starting from the rightmost column.

Rule:
- Whenever a column's sum is 16 or greater:
- Subtract 16 from the sum.
- Write the remainder in hexadecimal.
- Carry 1 to the next column on the left.

### Step-by-Step Example: `DEAD + BEEF`
```text
    1 1 1       <-- Carries
    D E A D
  + B E E F
  ---------
  1 9 D 9 C
```
* **Col 1 (`D + F`):** `13 + 15 = 28`. Subtract `16` ➔ `12` (**`C`**), carry **`1`**.
* **Col 2 (`A + E + 1`):** `10 + 14 + 1 = 25`. Subtract `16` ➔ `9` (**`9`**), carry **`1`**.
* **Col 3 (`E + E + 1`):** `14 + 14 + 1 = 29`. Subtract `16` ➔ `13` (**`D`**), carry **`1`**.
* **Col 4 (`D + B + 1`):** `13 + 11 + 1 = 25`. Subtract `16` ➔ `9` (**`9`**), carry **`1`**.
* **Final Carry:** Drop the remaining **`1`** to the front ➔ **`19D9C`**.


### 4. Hexadecimal Subtraction
There are two methods to perform hexadecimal subtraction:
- Standard subtraction using borrowing.
- Subtraction using Two's Complement.(How CPUs Subtract)

### Method A: Standard Subtraction (Borrowing): 
Hexadecimal subtraction follows the same borrowing principle as decimal subtraction. However, there is one important difference-
When borrowing 1 from the next column, we add 16 to the current column instead of 10.

* **Example: `3A4 - 1C8`**
  ```text
      2  (10+16=26) (4+16=20)
      3      A          4
    - 1      C          8
    ---------------------
      1      D          C
  ```
  1. **Right (`4 - 8`):** Too small. Borrow `1` from `A` (leaving `9`). Add `16` to `4` ➔ `20 - 8 = 12` (**`C`**).
  2. **Middle (`9 - C`):** `9` is smaller than `12` (`C`). Borrow `1` from `3` (leaving `2`). Add `16` to `9` ➔ `25 - 12 = 13` (**`D`**).
  3. **Left (`2 - 1`):** `2 - 1` = **`1`**.
  * **Result:** **`1DC`**

#### Example 2: Borrowing across zeros
Subtract 400 - 001. When borrowing across zeroes, each zero that passes the borrow becomes F.
Example:

```text
      4 0 0
    - 0 0 1
    --------
      3 F F
```
Starting from right most, need to calculate 0 - 1, which is not possible without borrowing. But look at the number 400, 
- The rightmost digit is 0.
- The middle digit is also 0.
- The leftmost digit is 4.
So need tto borrow from the 4, passing through the middle zero.

In hexadecimal, borrowing 1 from the next column gives us 16 in the current column.

```text
Original:       4   0   0

After borrowing:
                3   15  16
```
1. The 4 becomes 3.
2. The middle 0 receives 1, which is 16 in the right column, but it must pass one unit onward. It becomes 15 (hexadecimal F).
3. The rightmost 0 receives 16 

```text
   3   F   16
 - 0   0    1
 ------------
   3   F    F
```
- Right: 16 - 1 = 15 decimal, which is F in hexadecimal.
- Middle: F - 0 = F.
- Left: 3 - 0 = 3.
Hence, 400 - 1 = 3FF. Borrowing 1 in hexadecimal means adding 16 to the current column, not 10.

#### Example 3: 700 -2 
```text
   700
 - 002
 -----
```
We need 0 - 2 not possible without borrowing. The middle digit is also zero, so we have to pass the borrow through it. 7 becomes 6. So Middle 0 becomes 16 but it needs to pass to the right column. So now middle becomes 15 (F) and rightmost 0 becomes 16 (10 in hexadecimal)
```text
   6 F 10
 - 0  0  2
 ----------
```
- Right: 10 - 2 = E (because hexadecimal 16 − 2 = 14, which is E).
- Middle: F - 0 = F.
- Left: 6 - 0 = 6.

### Method B: Two's Complement (How CPUs Subtract)
Computers commonly perform subtraction using addition and Two's Complement representation. Instead of directly subtracting one number from another, we take the Two's Complement of the number being subtracted and add it to the original number. ie, Instead of borrowing, flip the number and add. Used in fixed bit-widths (8-bit, 16-bit, 32-bit).

**Steps to calculate Two's Complement in hexadecimal:**
1. Choose the fixed bit width.
2. Subtract each hexadecimal digit from F to get the one's complement.
3. Add 1 to get the Two's Complement.
4. Add this result to the original number.
5. Discard the carry beyond the selected bit width.

#### Example: Calculate 50 - 1A using 8-bit Two's Complement

1. Write the number being subtracted. 1A
Since we are using 8 bits, represent it using two hexadecimal digits.

2. Find the one's complement.
Subtract each digit from F:
```text
F - 1 = E
F - A = 5
```
Therefore, One's Complement = E5

3. Add 1 to get Two's Complement.
```text
  E5
+ 01
----
  E6
```
Therefore, the 8-bit Two's Complement of 1A is E6.

4. Add it to the original number.
```text
   50
 + E6
 ----
  136
```
5. Discard the overflow carry.
Since working with 8 bits, so retain only the last two hexadecimal digits. 136 -> 36. So Final answer is 50 - 1A = 36

* **The `F`-Flip Trick:** Subtract every hex digit from `F` (`15`), then **add `1`** to the whole result.
* **Example (8-bit): `50 - 1A`**
  1. **Flip `1A` from `FF`:** 
     * `F - 1` = `E`
     * `F - A` (`15 - 10`) = `5` ➔ `E5`
  2. **Add `1`:** `E5 + 1` = **`E6`** (this is `-1A` in 8-bit Two's Complement).
  3. **Add to original (`50 + E6`):**
     * `0 + 6` = `6`
     * `5 + E` (`5 + 14 = 19`) ➔ `3`, carry `1` ➔ `136`
  4. **Drop the overflow carry:** Ignore the extra `1` on the left ➔ **`36`**.

Quick Summary of 2's Compliment:
- It is based on a fixed bit width.
- For an 8-bit value, the range of unsigned bit patterns is 00 to FF.
- The complement is calculated across the full selected width.
- When the result produces a carry beyond that width, discard the extra carry.
- The same principle applies to 16-bit and 32-bit arithmetic, using the corresponding number of hexadecimal digits.

### Subtraction Traps to Watch Out For
* **Adding 10 instead of 16 on a borrow:** When you borrow `1` across a column, always add **16** (`+16`), never `10`.
* **Borrowing across zeros (`400 - 1`):** Just like `100 - 1 = 99` in decimal, borrowing across `0`s turns them into `F`s: `400 - 1` = **`3FF`**.

---

## Hex ⇄ Binary Instant Conversion (The 4-Bit Nibble Trick)

Because `16 = 2⁴`, **every single hex digit maps cleanly to 4 binary bits (a nibble)**. You never need to convert through decimal!

### 4-Bit Lookup Table (`8 - 4 - 2 - 1` Weights)

| Hex | Binary | Hex | Binary | Hex | Binary | Hex | Binary |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`0`** | `0000` | **`4`** | `0100` | **`8`** | `1000` | **`C`** | `1100` |
| **`1`** | `0001` | **`5`** | `0101` | **`9`** | `1001` | **`D`** | `1101` |
| **`2`** | `0010` | **`6`** | `0110` | **`A`** | `1010` | **`E`** | `1110` |
| **`3`** | `0011` | **`7`** | `0111` | **`B`** | `1011` | **`F`** | `1111` |

> Remember **`A = 1010`**, **`C = 1100`**, and **`F = 1111`**. Fill in the rest by adding `1` or subtracting `1`.

### Hex ➔ Binary (Expand Each Digit)
Convert each hex digit independently into 4 bits and glue them together.
* **Example: `9C3`**
  * `9` ➔ `1001`
  * `C` ➔ `1100`
  * `3` ➔ `0011`
  * **Result:** **`1001 1100 0011`**

### Binary ➔ Hex (Group by 4 from the Right)
Split the binary string into groups of 4 **starting from the right**. Pad the far-left group with leading `0`s if it has fewer than 4 bits.
* **Example: `1101101010`**
  1. Group from right: `11` | `0110` | `1010`
  2. Pad left with zeros: `0011` | `0110` | `1010`
  3. Convert each group: `3` | `6` | `A`
  * **Result:** **`36A`**

### Binary/Hex Traps to Watch Out For
* **Grouping from the left instead of the right:** Always count groups of 4 from the **rightmost** bit (LSB). Grouping `110110` from the left gives `1101` `1000` (`D8` — wrong!), whereas from the right it's `0011` `0110` (`36` — right!).
* **Dropping middle zeros:** Every hex digit *must* expand to 4 full bits. `10` in hex is `0001 0000`, never `1 0`.

### 5. Binary number system

Binary is a number system with base 2. It uses only two digits 0 and 1. 

**Binary place values:**
Just as decimal uses powers of 10, binary uses powers of 2.

|Position|	7|	6|	5|	4	|3	|2	|1	|0|
|--------|---|---|---|----|---|---|---|-|
|Power	|2⁷	|2⁶	|2⁵	|2⁴	|2³	|2²	|2¹	|2⁰|
|Value	|128	|64	|32	|16	|8	|4	|2	|1|

**Example:** Binary 1011 to Decimal:

```text
Expand it using place values:
1011
= (1 * 2³) + (0 * 2²)+ (1 * 2¹)	+ (1 * 2⁰)
=1(8)+0(4)+1(2)+1(1)
=8+0+2+1
=11

```
Therefore 1011<sub>2</sub> is equal to 11<sub>10</sub>

**Decimal to Binary:**
Repeated division by 2
To convert a decimal number into binary:
1. Divide the decimal number by 2.
2. Write down the remainder (0 or 1).
3. Divide the quotient by 2 again.
4. Continue until the quotient becomes 0.
5. Read the remainders from bottom to top

**Example:** Convert 13<sub>10</sub> to binary.

Let's convert 13<sub>10</sub> into binary:

|Division	|Quotient	|Remainder|
|---------|---------|---------|
|13 ÷ 2 |	6 |	1 |
|6 ÷ 2  |	3	|0  |
|3 ÷ 2  |	1	|1  |
|1 ÷ 2  | 0	|1  |

Now read the remainders from bottom to top, 1101 <sub>2</sub>. Therefore 13<sub>10</sub>  = 1101<sub>2</sub>.

### Binary <-> Hexadecimal conversion:
#### Binary to Hexadecimal:
**Every 4 binary bits (one nibble) represent exactly one hexadecimal digit.** Why four bits? because 2<sup>4</sup> = 16.  A group of four bits can represent 16 different values, from 0 to 15. Hexadecimal also has 16 digits (0–9, A–F).

|Binary	|Decimal	|Hex|
|-------|---------|---|
|0000	|0	|0|
|0001	|1	|1|
|0010	|2	|2|
|0011	|3	|3|
|0100	|4	|4|
|0101	|5	|5|
|0110	|6	|6|
|0111	|7	|7|
|1000	|8	|8|
|1001	|9	|9|
|1010	|10	|A|
|1011	|11	|B|
|1100	|12	|C|
|1101	|13	|D|
|1110	|14	|E|
|1111	|15	|F|

**Example:** Convert 11010110<sub>2</sub> to Hexadecimal.
1. Divide into groups of four bits, starting from the right:  1101 0110
2. Convert each group using the table : 
    -   1101 : D
    -   0110 : 6
    
Therefore  11010110<sub>2</sub> = D6<sub>16</sub>

But what if we don't have groups of four? For example, 101101<sub>2</sub>.
Here add leading zeros on the left until we have groups of four, ie, 0010 1101<sub>2</sub> and convert each group using the above table.
  - 0010 : 2
  - 1101 : D
  
Therefore, 0010 1101<sub>2</sub> = 2D<sub>16</sub>
  
### Hexadecimal -> Binary:
Replace each hexadecimal digit with its 4-bit binary equivalent.
**Example:** Convert A5<sub>16</sub> to Binary:
Using the above table,
- A : 1010
- 5 : 0101

Therefore, A5<sub>16</sub> = 10100101<sub>2</sub>.

#### Binary addition:
There are only four basic rules:
|Addition	|Result|
|---------|------|
|0 + 0  |	0 |
|0 + 1	| 1  |
|1 + 0	| 1  |
|1 + 1	|10 (write 0, carry 1)|

**Example:**
```text
    101
  + 011
  -----
   1000
```
#### Binary subtraction:
There are four basic rules:
|Subtraction	|Result|
|-------------|------|
|0 − 0|	0|
|1 − 0|	1|
|1 − 1|	0|
|0 − 1|	Borrow -> 10 − 1 = 1|

Here, 10 is binary for decimal 2.

**Example:** 1010<sub>2</sub> - 0011<sub>2</sub>

```text
  Column:       4   3   2   1
                1   0   1   0
            -   0   0   1   1
                -------------
                0   1   1   1
```

Start from the right: 
1.  Column 1: 0 - 1 is not possible. So borrow from column 2.
    - Column 2: 1 becomes 0.
    - Column 1: 0 becomes 10.
    So now, in column 1, 10 - 1 = 1
2.  Column 2: 0 - 1 is not possible without borrowing, but column 3 is also 0. So, Borrow from column 4 (the leftmost 1).
    - Column 4 becomes 0.
    - Column 3 receives the borrow and becomes 10.
    - Column 3 now lends to column 2, so it becomes 1 (not 0).
    - Column 2 becomes 10.. Now 10 - 1 = 1
3.  Remaining columns
    - Column 3: 1 - 0 = 1
    - Column 4: 0 - 0 = 0
4. Final Result is     0 1 1 1