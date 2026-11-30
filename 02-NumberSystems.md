# Chapter 1: Number Systems and Numerical Representation

## 1.1 Number Systems: What They Are and Why They Exist

A number system is an agreed-upon method for writing down quantities using a fixed set of symbols. Different number systems use different numbers of symbols, and the number of distinct symbols available is called the **base** (or radix).

The decimal system has a base of 10. It uses ten symbols: 0, 1, 2, 3, 4, 5, 6, 7, 8, and 9. When you run out of single digit symbols, you move to two digit numbers, such as 10, 11, and 12. When you run out of two digit combinations, you move to three digit numbers, such as 100, 101, and 102. The base determines when you run out of available digits at each position.

The binary system has a base of 2. It uses only two symbols: 0 and 1. Binary is particularly suitable for digital electronic systems, which commonly represent information using two distinguishable states, such as a voltage interpreted as low or high, or a switch being off or on. Digital computers use combinations of these two symbols to represent and process information. Each binary digit is called a bit. By arranging bits into sequences, computers can represent different kinds of information.

The hexadecimal system has a base of 16. It uses sixteen symbols: 0 through 9 (borrowed from decimal) and A through F (six letters added to represent the values ten through fifteen). The reason hexadecimal exists is purely practical, and we will come to it shortly.

### The Bit: The Smallest Unit of Information

A single binary digit, a single 0 or 1 is called a bit. As stated above, bit can represent exactly two possible values, Think of a light switch, It is either off (0) or on (1). This means one switch has two states.

Two bits together can represent four possible values:

```text
00  01  10  11
```

That is:

\[
2^2 = 4
\]

Three bits together can represent eight possible values:

```text
000  001  010  011
100  101  110  111
```

That is:

\[
2^3 = 8
\]

Four bits together can represent sixteen possible values — from `0000` through `1111`. That is:

\[
2^4 = 16
\]

The pattern is always the same: \(n\) bits can represent \(2^n\) different combinations.

### The Byte: Eight Bits Grouped Together

Working with individual bits is inconvenient. A single bit can only represent one of two possible states. To represent anything more complex like a letter, a number, or a colour, you need more bits working together. Computers therefore commonly group bits into units of eight. A group of eight bits is called a byte.

One byte can represent:

\[
2^8 = 256
\]

different values, from 0 (which is `00000000` in binary) to 255 (which is `11111111` in binary). Digital information is commonly measured in bytes and larger units derived from bytes.

For example:

- A text character may occupy one or more bytes, depending on its encoding.
- A typical photograph may occupy several million bytes.
- An Ethereum address is 20 bytes.
- An Ethereum private key is 32 bytes.

### Why Binary Numbers Are Hard to Read

Consider the number 255 written in binary:

```text
11111111
```

Eight 1s. That is manageable. Now consider the number 4,294,967,295 written in binary:

```text
11111111111111111111111111111111
```

Thirty-two 1s.

Now imagine a 256-bit private key written in binary — two hundred and fifty-six digits of 0s and 1s. No human being can read that comfortably. The eye cannot easily group the digits or spot patterns.

This is the practical problem that hexadecimal helps solve.

### Hexadecimal: Compact Notation for Binary Data

Here is the key observation that makes hexadecimal so useful.

Four bits have exactly 16 possible combinations:

\[
2^4 = 16
\]

The hexadecimal system has exactly 16 symbols (0 through F). This means one hexadecimal digit maps perfectly and completely onto four bits.

The mapping is:

| Binary | Hex | Decimal |
|:---:|:---:|---:|
| 0000 | 0 | 0 |
| 0001 | 1 | 1 |
| 0010 | 2 | 2 |
| 0011 | 3 | 3 |
| 0100 | 4 | 4 |
| 0101 | 5 | 5 |
| 0110 | 6 | 6 |
| 0111 | 7 | 7 |
| 1000 | 8 | 8 |
| 1001 | 9 | 9 |
| 1010 | A | 10 |
| 1011 | B | 11 |
| 1100 | C | 12 |
| 1101 | D | 13 |
| 1110 | E | 14 |
| 1111 | F | 15 |

Because four bits become one hexadecimal digit, eight bits (one byte) become exactly two hexadecimal digits. This is the main reason programmers use hexadecimal: it is a compact, human-readable shorthand for binary data that can be converted back to binary without any arithmetic.

The number 255, which in binary is `11111111`, becomes `FF` in hexadecimal, two characters instead of eight. A 256-bit private key that would require 256 binary digits can be written in 64 hexadecimal characters instead. Still long, but much more readable.

### The `0x` Prefix

When you see a number written as `0xFF` or `0x1A3F` in Solidity, JavaScript, or other programming languages, the `0x` at the front is a prefix indicating that the number that follows is written in hexadecimal. It is not part of the numerical value itself. The prefix tells the reader and, where applicable, the compiler or parser which number system is being used.

So `0xFF` means the hexadecimal number `FF`. And `0x00` means the hexadecimal number `00`, which is zero. In Ethereum, you will encounter this prefix constantly. Addresses, hash outputs, private keys, function selectors, and many other values are commonly displayed in hexadecimal with a `0x` prefix. Now you know exactly what that means.

### `bytes32` and the Connection to Solidity

In Solidity, the type `bytes32` represents a fixed-size byte sequence containing exactly 32 bytes. Since one byte equals two hexadecimal digits, a `bytes32` value written in hexadecimal has exactly 64 hexadecimal digits, not counting the `0x` prefix. This is why the output of `keccak256` in Solidity is a `bytes32`: the hash function always produces exactly 32 bytes of output, which can be displayed as 64 hexadecimal characters.

When you see a transaction hash or a storage slot value expressed as a 66-character hexadecimal string starting with `0x`, you are looking at the prefix followed by 64 hexadecimal digits — 32 bytes exactly.

---

## 1.2 How to Read a Hexadecimal Number

The previous section explained what hexadecimal is and why it exists. This section explains how to convert a hexadecimal number into its decimal value because until you can do this, numbers like `FFFFFC2F` remain opaque sequences of characters rather than meaningful quantities. The conversion method is identical to the one you already use for decimal, applied with a different base. To understand it, we need to look at decimal carefully first.

### Position Values in Decimal

When you write the number `325`, you are not just putting three symbols side by side. Each symbol carries a value that depends entirely on which position it occupies.

The rightmost digit occupies the ones position. Its value is the digit itself multiplied by 1.

The next digit to the left occupies the tens position. Its value is the digit multiplied by 10.

The next digit to the left occupies the hundreds position. Its value is the digit multiplied by 100.

So 325 means:

\[
3 x 100 + 2 x 10 + 5 x 1
\]

\[
= 300 + 20 + 5 = 325
\]

Where do 100, 10, and 1 come from? They are powers of the base:

\[
10^0 = 1
\]

\[
10^1 = 10
\]

\[
10^2 = 100
\]

\[
10^3 = 1000
\]

Each position is worth the base raised to a power, where the power starts at zero on the right and increases by one for each step to the left. This is the one rule that governs every positional number system, only the base changes.

### Position Values in Hexadecimal

In hexadecimal, the base is 16. The position values are powers of 16:

\[
16^0 = 1
\]

\[
16^1 = 16
\]

\[
16^2 = 256
\]

\[
16^3 = 4096
\]

\[
16^4 = 65536
\]

The rightmost hexadecimal digit is worth the digit value multiplied by 1, The next digit to the left is worth the digit value multiplied by 16, The next is worth the digit value multiplied by 256, This is the only principle you need to convert any hexadecimal integer to decimal.

### Converting `FF` to Decimal

The hexadecimal number `FF` has two digits. Working from right to left:

**Rightmost digit:** F.

The position value is \(16^0 = 1\). The digit F equals 15.

Contribution:

\[
15 x 1 = 15
\]

**Next digit to the left:** F.

The position value is \(16^1 = 16\). The digit F equals 15.

Contribution:

\[
15 x 16 = 240
\]

Total:

\[
240 + 15 = 255
\]

This is the maximum value of one byte, eight bits all set to 1.

Written in binary, it is `11111111`. Written in hexadecimal, it is `FF`. Written in decimal, it is `255`. Three ways of expressing the exact same quantity.

### Converting `3D1` to Decimal

The hexadecimal number `3D1` has three digits. Working from right to left:

**Rightmost digit:** 1.

Position value: \(16^0 = 1\).

Contribution:

\[
1 x 1 = 1
\]

**Middle digit:** D.

D equals 13. Position value: \(16^1 = 16\).

Contribution:

\[
13 x 16 = 208
\]

**Leftmost digit:** 3.

Position value: \(16^2 = 256\).

Contribution:

\[
3 x 256 = 768
\]

Total:

\[
768 + 208 + 1 = 977
\]

### Why the Position Value for the Third Digit Is 256

This is worth spelling out explicitly because the number 256 will appear constantly in Ethereum and cryptography contexts, and it is easy to think it is a coincidence.

The third position from the right has a position value of:

\[
16^2 = 16 x 16 = 256
\]

It is just the base itself squared.

In decimal, the third position from the right is worth:

\[
10^2 = 100
\]

In hexadecimal, the third position from the right is worth:

\[
16^2 = 256
\]

The base changes and the position values change with it, that is all.

### The Maximum Value of Any Number of Hexadecimal Digits

Because F is the largest single hexadecimal digit, a number made entirely of F digits is the largest value expressible with that many hexadecimal digits.

- One hexadecimal digit: maximum is F = 15.
- Two hexadecimal digits: maximum is FF = 255. This is also the maximum value of one byte.
- Four hexadecimal digits: maximum is FFFF = 65,535.
- Eight hexadecimal digits: maximum is FFFFFFFF = 4,294,967,295. This is also \(2^{32} - 1\).
- Sixty-four hexadecimal digits: maximum is sixty-four F's in a row. This is \(2^{256} - 1\) — the largest unsigned integer expressible in 256 bits.

The pattern is always:

\[
\{Maximum value} = 16^n - 1
\]

Since \(16 = 2^4\), this is equivalent to:

\[
16^n - 1 = 2^{4n} - 1
\]

Therefore, 64 hexadecimal digits represent 256 bits.

---