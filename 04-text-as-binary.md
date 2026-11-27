# Text as binary: ASCII and UTF-8

A computer stores text as numbers. A character encoding is the agreed table that says which number means which character.

## ASCII

ASCII uses 7 bits, giving codes 0 to 127. They are usually stored in a full byte with a leading 0.

| Character | Decimal | Binary |
|---|---|---|
| `A` | 65 | 01000001 |
| `a` | 97 | 01100001 |
| `0` | 48 | 00110000 |
| space | 32 | 00100000 |

Two patterns are worth remembering:

* Upper and lower case differ by one bit, 32 (`0100 0001` vs `0110 0001`). Flipping that bit changes the case.
* The digits `0`–`9` are 48–57, so the low 4 bits of a digit's code are its value.

## Encoding a word by hand

"Hi":

* `H` = 72 = **01001000**
* `i` = 105 = **01101001**

So "Hi" is `01001000 01101001`.

The [text to binary converter](https://www.binarycalc.com/text-to-binary/) does this for whole sentences, and the [binary to text converter](https://www.binarycalc.com/binary-to-text/) decodes them back.

## Decoding by hand

Split the bits into bytes, convert each byte to decimal (chapter 2), then look up the character.

`01000011 01100001 01110100` → 67, 97, 116 → **Cat**

To look up single codes or switch between 7-bit and 8-bit output, use [ASCII to binary](https://www.binarycalc.com/ascii-to-binary/) and [binary to ASCII](https://www.binarycalc.com/binary-to-ascii/).

## Beyond ASCII: UTF-8

ASCII has no `é`, `₹` or emoji. UTF-8 keeps every ASCII character as one byte, so plain English text is identical in both, and it uses 2 to 4 bytes for everything else.

`é` is code point U+00E9. In UTF-8 it becomes two bytes:

`11000011 10101001` (hex `C3 A9`)

The leading `110` says "this character takes 2 bytes", and the `10` at the start of the next byte marks it as a continuation byte.

This is why the same text can be "one character" but "two bytes" long, and why decoding a file with the wrong encoding shows garbage like `Ã©`.

Next: [Two's complement](05-twos-complement.md)
