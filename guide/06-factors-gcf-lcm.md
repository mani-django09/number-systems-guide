# Factors, GCF and LCM

These come up in number theory courses, in fraction work, and in programming: reducing ratios, scheduling repeating events, and sizing buffers.

## Factors

A factor of n divides it with no remainder. Test the divisors from 1 up to √n. Each one you find also gives you its pair.

Factors of 36: test 1 to 6.

| Pair | |
|---|---|
| 1 × 36 | |
| 2 × 18 | |
| 3 × 12 | |
| 4 × 9 | |
| 6 × 6 | (perfect square, counted once) |

Result: 1, 2, 3, 4, 6, 9, 12, 18, 36, which is **9 factors**.

**Counting factors without listing them:** write the prime factorisation, add 1 to each exponent, and multiply. 36 = 2² × 3², so there are (2+1)(2+1) = 9 factors.

The [factor calculator](https://www.binarycalc.com/factor-calculator/) lists the factors, the factor pairs and the prime factorisation together.

## GCF (greatest common factor)

### Method 1: prime factorisation

48 = 2⁴ × 3
180 = 2² × 3² × 5

Take each shared prime at its **lowest** power: 2² × 3 = **12**.

### Method 2: the Euclidean algorithm

This is faster for big numbers, and it is how programs do it. Replace the larger number with the remainder until the remainder is 0:

180 mod 48 = 36
48 mod 36 = 12
36 mod 12 = 0 → GCF = **12**

Check your work with the [GCF calculator](https://www.binarycalc.com/gcf-calculator/).

## LCM (least common multiple)

Take every prime at its **highest** power:

2⁴ × 3² × 5 = **720**

Or use the GCF: LCM(a, b) = a × b ÷ GCF(a, b) = 48 × 180 ÷ 12 = 720.

The [LCM calculator](https://www.binarycalc.com/lcm-calculator/) shows both methods.

## Where they show up

* Simplifying 48/180: divide both by the GCF to get 4/15.
* Adding fractions: the LCM of the denominators is the lowest common denominator.
* Two timers firing every 48 ms and 180 ms line up every 720 ms.

Next: [Morse code](07-morse-code.md)
