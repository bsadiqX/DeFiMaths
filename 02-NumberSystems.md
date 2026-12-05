# Chapter 1: Number Systems and Numerical Representation

## 1.1 Number Systems: What They Are and Why They Exist

A number system is an agreed-upon method for writing down quantities using a fixed set of symbols. Different number systems use different numbers of symbols, and the number of available symbols is called the base (or radix) of the number system.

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

A single bit can hold only one of two possible values: `0` or `1`. This is useful, but one bit alone cannot represent much information.

To represent more information, computers group bits together. A common group consists of eight bits, called a **byte**.

Consider what happens when we combine eight bits. Each bit has two possible states, so eight bits can produce:

\[
2^8 = 256
\]

different combinations.

For example, these are the smallest and largest combinations when interpreted as an unsigned binary number:

- `00000000` = 0
- `11111111` = 255

Therefore, one byte can represent **256 different values**, ranging from 0 to 255.

A byte does not inherently mean a number, though. It is simply a group of eight bits. How we interpret those bits depends on what they represent.

For example:

- A byte can represent a number.
- A byte can represent a character, depending on the text encoding.
- A byte can represent part of an image, such as a colour component.

Digital information is commonly measured in bytes and larger units derived from bytes.

In Ethereum:

- An address occupies 20 bytes.
- A private key occupies 32 bytes.
- A `bytes32` value occupies 32 bytes.

### Bitmaps: Using Bits as Individual Flags

So far, we've learned that eight bits make one byte and that eight bits can represent 256 different combinations.

But here's something important: **we don't always have to interpret those eight bits as one number. We can also treat each bit as an independent flag.**

Consider this byte:

```text
00000101
```

We can interpret it in two different ways.

**1. Interpret all eight bits as one number**

```text
00000101 = 5
```

Here, the eight bits work together to represent the number 5.

**2. Interpret each bit as an independent flag**

```text
Bit position:  7 6 5 4 3 2 1 0
Bit value:     0 0 0 0 0 1 0 1
```

Here, each bit represents a separate flag:

- Bit 0 is `1` — ON.
- Bit 1 is `0` — OFF.
- Bit 2 is `1` — ON.
- Bits 3–7 are `0` — OFF.

We are no longer interested in the entire byte as one number. We are interested in the individual state of each bit.

### What Is a Bitmap?

A **bitmap** is a way of using individual bits to store information, usually representing whether something is ON or OFF, true or false, or set or unset.

For example, imagine we want to track whether eight users have completed registration.

| User | Bit value | Registration |
|---|---:|---|
| User 0 | 1 | Registered |
| User 1 | 0 | Not registered |
| User 2 | 1 | Registered |
| User 3 | 0 | Not registered |
| User 4 | 0 | Not registered |
| User 5 | 0 | Not registered |
| User 6 | 0 | Not registered |
| User 7 | 0 | Not registered |

We can store all eight registration states in a single byte:

```text
00000101
```

Instead of storing eight separate boolean values, we store eight flags inside one byte.

Solidity provides `uint256`, an unsigned integer that occupies 256 bits. That means one `uint256` can hold 256 independent flags. OpenZeppelin's `BitMaps` library uses this idea to store many boolean values efficiently. For example, instead of storing whether each user has registered in a separate storage slot, we can use individual bits inside `uint256` words.

**note:**

- A uint256 can represent one large number, ranging from 0 to 2^256 - 1.
- The same `uint256` can also be used as 256 independent flags.
- A bitmap uses the second interpretation.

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

We've seen that binary numbers can become very long, especially when representing large values such as a `uint256` or a private key. We need a shorter way to write these binary values without changing the information they represent. This is where **hexadecimal** becomes useful. Remember that four bits can produce exactly 16 different combinations:

\[
2^4 = 16
\]

The hexadecimal number system also has 16 symbols: `0` through `9` and `A` through `F`.

This gives us a convenient relationship: **every group of four binary bits can be represented by exactly one hexadecimal digit.**

The following table shows how the two representations correspond:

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

**From Binary to Hexadecimal**

Let's use the number 255 as an example.

In binary, it is:

```text
11111111
```

We can divide its eight bits into two groups of four:

```text
1111 1111
```

Using the table above, each group of `1111` corresponds to `F`.

Therefore:

```text
11111111 (binary) = FF (hexadecimal)
```

The same information that required eight binary digits now requires only two hexadecimal digits.

This works for larger values too. Since one byte contains eight bits, it can always be represented using exactly two hexadecimal digits.

For example:

- 1 byte = 8 bits = 2 hexadecimal digits.
- 20 bytes = 160 bits = 40 hexadecimal digits.
- 32 bytes = 256 bits = 64 hexadecimal digits.

This is why Ethereum commonly displays addresses, private keys, hashes, and other large values in hexadecimal.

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