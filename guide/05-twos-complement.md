# Negative numbers: two's complement

Binary as described so far only covers zero and positive numbers. Nearly every CPU stores signed integers in **two's complement**.

## Make a number negative

To write −5 in 8 bits:

1. Write +5: `00000101`
2. Flip every bit: `11111010`
3. Add 1: `11111011`

So −5 is **11111011**.

The same steps turn a negative number back into a positive one: flip `11111011` to `00000100`, add 1, and you get `00000101` = 5.

## Read a negative number

In 8-bit two's complement, the top bit is worth **−128** instead of +128:

`11111011` = −128 + 64 + 32 + 16 + 8 + 2 + 1 = **−5**

## Range

With n bits you can store −2ⁿ⁻¹ to 2ⁿ⁻¹ − 1:

| Bits | Range |
|---|---|
| 8 | −128 to 127 |
| 16 | −32,768 to 32,767 |
| 32 | −2,147,483,648 to 2,147,483,647 |

## Why it's used

* There is only one zero. Sign-magnitude schemes have both +0 and −0.
* Addition works unchanged. 5 + (−5) = `00000101` + `11111011` = `1 00000000`. Throw away the carry out of the top bit and you get 0.
* The sign is simply the top bit.

## Overflow

127 + 1 in 8 bits gives `10000000`, which reads as −128. Languages such as C and Rust treat this as overflow, and it causes many real bugs.

Next: [Factors, GCF and LCM](06-factors-gcf-lcm.md)
