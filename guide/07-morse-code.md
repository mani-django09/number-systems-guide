# Morse code: the original binary-ish code

Morse code encodes letters as short and long signals. It looks binary, but strictly it isn't: it also depends on gaps of different lengths, so timing carries information too.

## Timing rules

Everything is measured in **units**:

| Element | Length |
|---|---|
| Dot | 1 unit |
| Dash | 3 units |
| Gap inside a letter | 1 unit |
| Gap between letters | 3 units |
| Gap between words | 7 units |

The standard word "PARIS" is exactly 50 units long, so at W words per minute one unit lasts 1200 ÷ W milliseconds. At 20 WPM a dot lasts 60 ms.

## Variable-length codes

Common letters get short codes: `E` is `.` and `T` is `-`. Rare letters get long ones: `Q` is `--.-`. This is the same idea as Huffman coding in compression, a century earlier.

## Examples

* SOS: `... --- ...`
* HELLO: `.... . .-.. .-.. ---`

You can type text and hear or see the signal with the [Morse code translator](https://www.binarycalc.com/morse-code-translator/), which also has a full chart.

## Morse vs binary

If you treat "signal on for one unit" as 1 and "off for one unit" as 0, then `E` followed by a letter gap is `1000`, and `T` followed by a letter gap is `111000`. So Morse can be sent over a pure binary channel, which is exactly what a telegraph key does.

Next: [Quick reference tables](08-reference-tables.md)
