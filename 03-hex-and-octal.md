# Hexadecimal and octal

Long binary strings are hard to read. Hex and octal are shorthand for them: each hex digit stands for exactly 4 bits, and each octal digit for exactly 3.

## Hex digits

| Hex | 0–9 | A | B | C | D | E | F |
|---|---|---|---|---|---|---|---|
| Decimal | 0–9 | 10 | 11 | 12 | 13 | 14 | 15 |

## Binary to hex: group by 4

Split the bits into groups of 4 **from the right**, pad the leftmost group with zeros, then swap each group for its hex digit.

`11010110` → `1101 0110` → **D6**

`1011110` → `0101 1110` → **5E**

Try it with the [binary to hex converter](https://www.binarycalc.com/binary-to-hex/). The [hex to binary converter](https://www.binarycalc.com/hex-to-binary/) goes the other way, one digit at a time.

## Hex to decimal: powers of 16

`0x3A7` = 3 × 256 + 10 × 16 + 7 × 1 = 768 + 160 + 7 = **935**

## Decimal to hex: divide by 16

935 ÷ 16 = 58 remainder 7
58 ÷ 16 = 3 remainder 10 (A)
3 ÷ 16 = 0 remainder 3

Read bottom to top: **3A7**.

The [hex to decimal](https://www.binarycalc.com/hex-to-decimal/) and [decimal to hex](https://www.binarycalc.com/decimal-to-hex/) converters show both of these calculations.

## Octal: group by 3

`11010110` → `011 010 110` → **326₈**

Check: 3 × 64 + 2 × 8 + 6 = 214, the same value as D6₁₆ and 11010110₂.

Octal shows up mostly in Unix file permissions: `chmod 755` means `111 101 101`, that is rwx for the owner and r-x for the group and others.

## Where you'll see hex

* Colours: `#FF8800` is red 255, green 136, blue 0.
* Memory addresses and debuggers.
* Byte values in network packets and file headers. PNG files start with `89 50 4E 47`.

To convert between all four bases at once, use the [binary converter](https://www.binarycalc.com/binary-converter/).

Next: [Text as binary](04-text-as-binary.md)
