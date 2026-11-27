# Place value and base 2

Every number system you'll meet in computing works the same way: each digit is multiplied by a power of the base, and the results are added.

In decimal (base 10), `472` means:

| Digit | 4 | 7 | 2 |
|---|---|---|---|
| Place value | 10² = 100 | 10¹ = 10 | 10⁰ = 1 |
| Contribution | 400 | 70 | 2 |

400 + 70 + 2 = 472.

## Base 2

Binary uses the same idea with base 2. There are only two digits, 0 and 1, and each place is worth twice the place to its right:

| Place | 2⁷ | 2⁶ | 2⁵ | 2⁴ | 2³ | 2² | 2¹ | 2⁰ |
|---|---|---|---|---|---|---|---|---|
| Value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

So `1011` in binary is 8 + 0 + 2 + 1 = **11**.

## Why computers use base 2

A transistor is easiest to build and read reliably when it only has two states, on and off. Two states map cleanly to two digits. Everything else, from text to images, is built by agreeing on what a pattern of those digits means.

## Words you'll see

* **Bit**: one binary digit.
* **Nibble**: 4 bits. One nibble is exactly one hex digit (chapter 3).
* **Byte**: 8 bits, values 0 to 255.
* **MSB / LSB**: most and least significant bit, the leftmost and rightmost digits.

## Writing the base

When a number could be read in more than one base, mark it:

* Subscript: 1011₂, 11₁₀, B₁₆
* Prefix, as in most programming languages: `0b1011`, `0xB`, `0o13`

Next: [Binary and decimal](02-binary-and-decimal.md)
