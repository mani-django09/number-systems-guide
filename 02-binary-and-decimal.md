# Binary and decimal

## Binary to decimal: add the place values

Write the place values above the bits and add the ones under a 1.

Example: `11010110`

| Bit | 1 | 1 | 0 | 1 | 0 | 1 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
| Value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

128 + 64 + 16 + 4 + 2 = **214**

**Shortcut, doubling:** read left to right, double the running total and add each bit.
Starting from 0: 1 → 3 → 6 → 13 → 26 → 53 → 107 → 214. This is handy for long numbers because you never need a table of powers.

Check your own numbers with the [binary to decimal converter](https://www.binarycalc.com/binary-to-decimal/), which shows each place value it adds.

## Decimal to binary: divide by 2

Divide by 2 again and again and write down each remainder. Then read the remainders **from bottom to top**.

Example: 156

| Division | Quotient | Remainder |
|---|---|---|
| 156 ÷ 2 | 78 | 0 |
| 78 ÷ 2 | 39 | 0 |
| 39 ÷ 2 | 19 | 1 |
| 19 ÷ 2 | 9 | 1 |
| 9 ÷ 2 | 4 | 1 |
| 4 ÷ 2 | 2 | 0 |
| 2 ÷ 2 | 1 | 0 |
| 1 ÷ 2 | 0 | 1 |

Read bottom to top: 156 = **10011100₂**.

Check: 128 + 16 + 8 + 4 = 156.

**Alternative, subtract powers:** take the largest power of 2 that fits (128), subtract it (28 left), then keep going: 16 fits (12 left), 8 fits (4 left), 4 fits (0 left). Put a 1 in each of those places and a 0 everywhere else.

The [decimal to binary converter](https://www.binarycalc.com/decimal-to-binary/) prints the full division table for any number.

## Common mistakes

* **Reading the remainders top to bottom.** That gives the bits reversed.
* **Dropping leading zeros when the width matters.** 5 is `101`, but as a byte it is `00000101`.
* **Forgetting that the rightmost place is 2⁰ = 1, not 2.**

## Practice

1. 101101₂ = ?
2. 200 = ?₂
3. What is the largest number 10 bits can hold?

Answers: 45, 11001000, 1023 (2¹⁰ − 1).

Next: [Hexadecimal and octal](03-hex-and-octal.md)
