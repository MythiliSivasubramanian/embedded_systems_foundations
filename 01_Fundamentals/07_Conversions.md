### Quick reference for Conversions
- Hex to Decimal
- Decimal to Hex
- Hex additions
- Hex Subtraction (Borrowing & Two's Complement)

# Hexadecimal (Base-16): 

Quick reference for converting between **Hex (Base-16)** and **Decimal (Base-10)**

## 1. The Hex Alphabet
Hex uses 16 symbols: `0–9` and `A–F`. 
`A = 10`, `C = 12`, and `F = 15`. Everything else is just ±1 away from those three.

| Hex | `0–9` | `A` | `B` | `C` | `D` | `E` | `F` | `10` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Dec** | `0–9` | `10` | `11` | `12` | `13` | `14` | `15` | `16` |


## 2. Hex -> Decimal Conversion

**Rule:** Multiply each digit by powers of `16` from right to left (16^0, 16^1, 16^2,..) and sum them up.

### Powers of 16 to Keep Handy
* 16⁰ = 1
* 16¹ = 16
* 16² = 256
* 16³ = 4,096

### Example: `2B5` to Decimal
1. Break down by position: `(2 × 16²) + (B × 16¹) + (5 × 16⁰)`
2. Swap letters: `(2 × 256) + (11 × 16) + (5 × 1)`
3. Add: `512 + 176 + 5` = **`693`**


## 3. Decimal ➔ Hex Conversion

**Rule:** Repeatedly divide the decimal number by `16`. Keep track of the **remainders**, convert any `10–15` to `A–F`, and read them **bottom-to-top**.

### Example: `419` to Hex
1. `419 ÷ 16` = `26` remainder **`3`**
2. `26 ÷ 16` = `1` remainder **`10`** ➔ **`A`**
3. `1 ÷ 16` = `0` remainder **`1`**

Read bottom-to-top -> **`1A3`**

## 4. Hex Addition

**Rule:** Add column by column from right to left. Whenever a column hits **16 or more**, subtract `16`, write down the remainder in hex, and **carry `1`** to the left.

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


## 5. Hex Subtraction (Borrowing & Two's Complement)

### Method A: Standard Borrowing
Works just like decimal subtraction, except **borrowing 1 from the left gives +16** (not +10).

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

### Method B: Two's Complement (How CPUs Subtract)
Instead of borrowing, flip the number and add. Used in fixed bit-widths (8-bit, 16-bit, 32-bit).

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

### Subtraction Traps to Watch Out For
* **Adding 10 instead of 16 on a borrow:** When you borrow `1` across a column, always add **16** (`+16`), never `10`.
* **Borrowing across zeros (`400 - 1`):** Just like `100 - 1 = 99` in decimal, borrowing across `0`s turns them into `F`s: `400 - 1` = **`3FF`**.

---

## 6. Hex ⇄ Binary Instant Conversion (The 4-Bit Nibble Trick)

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
