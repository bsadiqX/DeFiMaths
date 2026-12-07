# Chapter 2: Bits, Bitwise Operations and Bitmaps

## 2.1 The Problem Bitmaps Solve

Suppose we want a contract for a signup event. Users have ID numbers: user 0, user 1, user 2, and so on. The only thing the contract must remember about each user is one yes/no fact: **has this user registered?**

The obvious approach is a mapping:

```solidity
mapping(uint256 => bool) registered;
```

A `bool` holds one yes/no fact, but the EVM stores it as a whole **byte**, not a single bit. Contract storage is divided into **slots**, and every slot is **256 bits** wide. The EVM does pack small variables that sit next to each other (for example, several `bool`s declared one after another in a contract or struct share a slot). But a **mapping** does not get this packing: every entry lives at its own location, computed from its key, so each entry gets its own slot. So `mapping(uint256 => bool)` with 1,000 users means 1,000 slots, each holding a single yes/no.

That is wasteful, because a yes/no fact needs only **one bit**, and a slot has **256 bits**. Writing to a fresh slot costs roughly 20,000 gas, so wasting slots is expensive.

**The idea of a bitmap:** instead of one slot per user, use one *bit* per user. One slot then holds 256 users' yes/no facts.

To make this work we need to learn five things, in this order:

1. How individual bits are numbered and what they are worth (2.2 and 2.3).
2. How to read a group of bits as a set of yes/no flags (2.4).
3. How to test and change one bit without disturbing the others (2.5 and 2.6).
4. How to put it all together in Solidity (2.7).
5. How to go beyond 256 users, and how OpenZeppelin does it (2.8 and 2.9).

Our running example is **eight users, numbered 0 to 7**, stored in a single byte. Once it works for eight, it works for 256 and beyond.

---

## 2.2 Bits and Bit Positions

A **bit** is a single binary digit: `0` or `1`. A **byte** is eight bits written side by side:

```text
00000101
```

To talk about *one specific bit* inside this byte, we need a way to point at it. So bits are given **position numbers**.

**The rule: positions are counted from the right, starting at 0.**

```text
Bit position:  7 6 5 4 3 2 1 0
Bit value:     0 0 0 0 0 1 0 1
```

- The rightmost bit is **position 0**.
- The next one to its left is **position 1**.
- Keep going left until position 7 (for an 8-bit byte).

So in `00000101`:

- position 0 holds `1`
- position 1 holds `0`
- position 2 holds `1`
- positions 3 to 7 hold `0`

**Why from the right, and why from zero?** It is the same as how you read normal numbers. In `325`, the rightmost digit is the "ones" digit. It is the *first* digit, but we call its power "zero" (because 10 to the power 0 is 1). Binary follows the same convention (check NumberSystems.md if unfamiliar), and the next section shows why.

**Our running example.** Each position stands for one user:

```text
Bit position:  7 6 5 4 3 2 1 0
               | | | | | | | |
               user 7 ...  user 0
```

Bit 0 is user 0, bit 1 is user 1, and so on. A `1` means "registered" and a `0` means "not registered." So `00000101` says users 0 and 2 are registered.

---

## 2.3 Place Values: What Each Bit Is Worth

In decimal, a digit's worth depends on its position:

```text
325 = 3 × 100 + 2 × 10 + 5 × 1
```

The position values (1, 10, 100) are **powers of the base**, and the base of decimal is 10. In hexadecimal, the base is 16. In binary, the base is **2**, so the position values are powers of 2:

| Position | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Worth | 1 | 2 | 4 | 8 | 16 | 32 | 64 | 128 |

Each position is worth **double** the one on its right. Position `n` is worth 2^n. This is why we count positions from zero: position 0 is worth 2^0 = 1.

A binary digit is either `0` or `1`, so each position contributes either **nothing** (if 0) or **its full worth** (if 1). That makes converting easy.

### Binary to decimal

Add up the worth of every position that holds a `1`. Ignore the zeros.

**Solved example 1: `00000101`**

```text
position 0 holds 1 → worth 1
position 2 holds 1 → worth 4

1 + 4 = 5
```

**Solved example 2: `10010010`**

```text
position 7 holds 1 → worth 128
position 4 holds 1 → worth 16
position 1 holds 1 → worth 2

128 + 16 + 2 = 146
```

### Decimal to binary

Go through the worths from largest to smallest. If the worth fits into what is left, put a `1` there and subtract it. Otherwise put a `0`.

**Solved example: 37 to binary**

```text
128 fits in 37?  No   → 0
 64 fits in 37?  No   → 0
 32 fits in 37?  Yes  → 1,  37 − 32 = 5 left
 16 fits in 5?   No   → 0
  8 fits in 5?   No   → 0
  4 fits in 5?   Yes  → 1,  5 − 4 = 1 left
  2 fits in 1?   No   → 0
  1 fits in 1?   Yes  → 1,  1 − 1 = 0 left
```

Reading the answers in order: `00100101`. Check: 32 + 4 + 1 = 37 ✓.

### How hex fits in

Each hex digit covers exactly 4 bit positions. In `0xA5`:

- the right digit `5` covers positions 0 to 3 (`0101`)
- the left digit `A` covers positions 4 to 7 (`1010`)

So `0xA5` is `10100101`. In Solidity, a number that starts with `0x` is written in hex, not decimal. We will meet `0xff` in 2.8.

**Your turn.**
1. Convert `00101100` to decimal. Which position holds the highest `1`?
2. Convert 100 to an 8-bit binary number.

---

## 2.4 What Is a Bitmap?

Normally we read all eight bits together as **one number**: `00000101` is 5.

But there is a second way to read the same bits: each bit is its **own separate yes/no flag**, and the byte is simply a convenient container for eight flags.

A **bitmap** is a group of bits used this second way: the bit at position `i` answers a yes/no question about item number `i`.

Here is our running example, read as flags. A `1` means registered:

| User (= bit position) | Bit | Meaning |
|---|---|---|
| 0 | 1 | Registered |
| 1 | 0 | Not registered |
| 2 | 1 | Registered |
| 3 | 0 | Not registered |
| 4 | 0 | Not registered |
| 5 | 0 | Not registered |
| 6 | 0 | Not registered |
| 7 | 0 | Not registered |

All eight answers sit in one byte: `00000101`.

Two words we will use from here on:

- A bit is **set** (or **ON**) when it is `1`.
- A bit is **clear** (or **OFF**) when it is `0`.

It is the same byte either way: *one number* (5) and also *eight flags*. The bits don't change, only how we read them. A bitmap uses the flag reading.

Now the real question: how do we look at one flag, or change one flag, without disturbing the other seven? We cannot just write "set bit 1" in Solidity, because the language gives us operations on whole numbers. So we need operations that work on **individual bit positions**. That is next.

---

## 2.5 Bitwise Operations

At the end of 2.4, our byte looked like this:

```text
00000101
```

It says users 0 and 2 are registered. Now suppose user 3 registers. We want the byte to become `00001101`: bit 3 switches on, and bits 0 and 2 stay exactly as they are. Normal arithmetic cannot do this cleanly. We need operations that treat **each position separately**, so that what happens at position 3 can never leak into position 2.

### What "bitwise" means

A **bitwise operation** takes two numbers, lines up their bits, and works out each **position on its own**. Position 0 only deals with position 0, position 1 only deals with position 1, and so on. Nothing carries from one position to the next.

Compare with normal addition:

```text
  0101        (5)
+ 0011        (3)
------
  1000        (8)   ← a carry travelled from position 0 all the way to position 3
```

In addition, positions affect each other through carries. In a bitwise operation, they never do. That separation is what lets us change one bit without disturbing the rest.

### Our two practice values

For every operation below we use the same two numbers, written in 4 bits to keep things small:

```text
a = 1100    (decimal 12)
b = 1010    (decimal 10)
```

Lined up by position:

```text
Position:   3  2  1  0
a:          1  1  0  0
b:          1  0  1  0
```

Each operation answers one question per column.

### AND (`&`)

The result bit is `1` only if **both** input bits are `1`. Otherwise it is `0`.

| First bit | Second bit | Result |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

Applied column by column, from the right:

```text
Position:   3  2  1  0
a:          1  1  0  0
b:          1  0  1  0
a & b:      1  0  0  0
```

- Position 0: `0` and `0` → `0`
- Position 1: `0` and `1` → `0`
- Position 2: `1` and `0` → `0`
- Position 3: `1` and `1` → `1`

Result: `1000`, which is 8. So `12 & 10 = 8`.

**The useful property: AND can block or let through.** Look at the table again. If the second bit is `0`, the result is always `0` no matter what the first bit is, so the bit is blocked. If the second bit is `1`, the result is a copy of the first bit, so the bit passes through.

Take `1011` and AND it with `0010`:

```text
  1011
& 0010
------
  0010
```

The `0`s in the second number blocked positions 0, 2 and 3. The single `1` let position 1 through. The result tells us what was sitting at position 1 and nothing else. This "block everything except one position" is exactly how we will *check* a single bit.

### OR (`|`)

The result bit is `1` if **at least one** input bit is `1`. It is `0` only when both are `0`.

| First bit | Second bit | Result |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

```text
Position:   3  2  1  0
a:          1  1  0  0
b:          1  0  1  0
a | b:      1  1  1  0
```

- Position 0: `0` or `0` → `0`
- Position 1: `0` or `1` → `1`
- Position 2: `1` or `0` → `1`
- Position 3: `1` or `1` → `1`

Result: `1110`, which is 14. So `12 | 10 = 14`.

**The useful property: OR can force a bit ON.** OR with a `1` always gives `1`, and OR with a `0` copies the first bit. OR can never turn a `1` into a `0`, which is why it is safe for *setting* bits.

### XOR (`^`)

XOR stands for "exclusive or." The result bit is `1` if the two input bits are **different**, and `0` if they are the same.

| First bit | Second bit | Result |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

```text
Position:   3  2  1  0
a:          1  1  0  0
b:          1  0  1  0
a ^ b:      0  1  1  0
```

Result: `0110`, which is 6. So `12 ^ 10 = 6`.

**The useful property: XOR can flip.** XOR with a `1` gives the *opposite* of the first bit, and XOR with a `0` leaves it unchanged. Doing it twice returns you to the start, which is how toggling works.

### NOT (`~`)

NOT is different from the three above because it takes **one** number. It flips **every** bit: each `0` becomes `1` and each `1` becomes `0`.

The result depends on **how many bits the type has**, because every bit in the type is flipped, including the leading zeros we don't normally write. With `uint8` (8 bits):

```text
5      =  00000101
~5     =  11111010   = 250
```

A plain-arithmetic check: the biggest `uint8` is 255 (all eight bits are `1`), and flipping bits is the same as subtracting from it:

```text
255 − 5 = 250
```

The same holds at any width: `~x` equals "all ones" minus `x`. For a `uint256`, `~5` is 2^256 − 1 − 5, a gigantic number: positions 3 to 255 become `1` (253 ones), and the lowest three positions become `010`.

**Why we need NOT:** to turn off exactly one bit, we AND with a pattern of all `1`s except one `0`. Writing that pattern by hand is painful, so we take the one-bit mask and flip it. 2.7 uses this.

### Left shift (`<<`) and right shift (`>>`)

A **shift** slides every bit sideways by some number of positions. The gap that opens up is filled with `0`s, and bits that slide past the edge disappear.

**Left shift by 1:**

```text
  0011   (3)
  0110   (6)   ← each bit moved one place left, a 0 entered on the right
```

**Left shift by 2:**

```text
0011 << 2 = 1100     (3 becomes 12)
```

3 became 6 after one shift and 12 after two. Each position is worth **double** the one on its right, so moving every bit one place left doubles the whole number:

```text
3 << 1 = 3 × 2 = 6
3 << 2 = 3 × 4 = 12
3 << 3 = 3 × 8 = 24
```

So **shifting left by `n` multiplies by 2^n.**

**Right shift** is the reverse: bits move right, the number is halved each time, and what falls off the right edge is dropped:

```text
1100 >> 2 = 0011     (12 becomes 3)
1101 >> 1 = 0110     (13 becomes 6)
```

In the second example, 13 ÷ 2 = 6 with remainder 1, and the remainder is the `1` that fell off the edge. So **shifting right by `n` divides by 2^n and drops the remainder.**

**The shift we will use constantly: `1 << n`.** Start with `1` (`00000001`), a single `1` at position 0. Shift it left by `n` and that single `1` lands at position `n`:

```text
1 << 0 = 00000001
1 << 1 = 00000010
1 << 2 = 00000100
1 << 3 = 00001000
```

This is how we make a value with a `1` at exactly the position we want, and it is the heart of 2.6.

**Audit note: bits that fall off the edge are lost silently.** Take a `uint8`:

```solidity
uint8 x = 192;     // 11000000
x << 1;            // 10000000 = 128
```

The mathematically correct answer is 192 × 2 = 384, which does not fit in 8 bits. The leftmost `1` slid off the edge and the result is 128. In Solidity 0.8+, `+` and `*` revert on overflow, but **shifts do not revert**. They quietly drop bits. Whenever you see a left shift on a narrow type, ask what happens to the bits that fall off.

**Order of evaluation.** In Solidity, `<<` and `>>` are evaluated first, then `&`, then `^`, then `|`, and the comparisons `==` and `!=` come after all of them. So `bitmap & (1 << i) != 0` means `(bitmap & (1 << i)) != 0`. Many developers add extra parentheses anyway, for readability.

### Reference

```solidity
uint8 a = 12;   // 00001100
uint8 b = 10;   // 00001010

a & b    // 8     (00001000)
a | b    // 14    (00001110)
a ^ b    // 6     (00000110)
~a       // 243   (11110011)  = 255 − 12
a << 1   // 24    (00011000)
a >> 2   // 3     (00000011)
```

| Operation | Symbol | Rule in one line | What we use it for |
|---|:---:|---|---|
| AND | `&` | 1 only if both are 1 | check a bit, turn bits off |
| OR | `\|` | 1 if at least one is 1 | set a bit |
| XOR | `^` | 1 if they differ | toggle a bit |
| NOT | `~` | flip every bit | build "all except one" patterns |
| Left shift | `<<` | slide left (multiply by 2^n) | place a `1` at position n |
| Right shift | `>>` | slide right (divide by 2^n) | pick a bucket (2.8) |

**Your turn.** With `a = 1100`, work out `a & 0100` and `a | 0001` by hand.

---

## 2.6 Bit Masks

We have AND, OR and XOR, and each needs a **second number** to work with. To touch only user 2's bit, that second number must have a `1` at position 2 and `0` everywhere else:

```text
00000100
```

This helper number is called a **mask**.

### Building a mask

A binary number's value is the worth of every position holding a `1`, added together. With a single `1`, the value is just the worth of that one position. Position `n` is worth 2^n, so the mask for position `n` is the number 2^n.

In a contract, `n` is a variable (a user ID that arrives at run time), so we let Solidity build the number. From 2.5, `1 << n` starts with a lone `1` at position 0 and doubles it `n` times, which gives exactly 2^n:

```solidity
uint256 mask = 1 << n;
```

Here is the mask for every user in our 8-user byte:

| User (bit position) | Shift used | Mask in binary | Mask in decimal |
|:---:|:---:|:---:|:---:|
| 0 | `1 << 0` | `00000001` | 1 |
| 1 | `1 << 1` | `00000010` | 2 |
| 2 | `1 << 2` | `00000100` | 4 |
| 3 | `1 << 3` | `00001000` | 8 |
| 4 | `1 << 4` | `00010000` | 16 |
| 5 | `1 << 5` | `00100000` | 32 |
| 6 | `1 << 6` | `01000000` | 64 |
| 7 | `1 << 7` | `10000000` | 128 |

### The flipped mask

Sometimes we need the opposite pattern: `0` at our position and `1` everywhere else. Apply NOT to the mask:

```text
mask for user 2:      00000100
~mask (flipped):      11111011
```

### One mask, four jobs

Because the mask has a `1` at the target position and `0` everywhere else, each operation touches the target and nothing more:

| Job | Operation | At the target position | At every other position |
|---|---|---|---|
| Check | AND with mask | the bit survives | forced to 0, blocked |
| Set | OR with mask | forced to 1 | unchanged |
| Clear | AND with flipped mask | forced to 0 | unchanged |
| Toggle | XOR with mask | flipped | unchanged |

2.7 applies each row to our running byte.

**Your turn.** (a) What is the mask for position 4, written as 8 bits? (b) What decimal value does it have?

---

## 2.7 Bitmaps in Solidity

We use the four moves on our running byte:

```text
00000101      (users 0 and 2 are registered)
```

### Check whether a bit is set

Is user 2 registered? Build the mask `1 << 2` = `00000100` and AND it with the bitmap:

```text
  00000101    (bitmap)
& 00000100    (mask for position 2)
----------
  00000100    → not zero → registered
```

Is user 1 registered?

```text
  00000101
& 00000010    (mask for position 1)
----------
  00000000    → zero → not registered
```

The test is always "not zero," never "equal to 1." For user 2 the result was 4.

```solidity
function isSet(uint256 bitmap, uint256 i) internal pure returns (bool) {
    return bitmap & (1 << i) != 0;
}
```

### Set a bit

Register user 1 by OR-ing its mask `00000010`:

```text
  00000101
| 00000010
----------
  00000111    → bit 1 is ON, bits 0 and 2 untouched
```

If the bit was already ON, OR changes nothing. Doing it twice has the same effect as doing it once, which is called being **idempotent**.

Two tempting mistakes both break the bitmap:

- **Using `+`.** Adding the mask for user 2 (4) to `00000101` (5) gives `00001001` (9). The carry turned bit 2 off and bit 3 on.
- **Using `=`.** `bitmap = 1 << 1` replaces the whole byte with `00000010` and wipes users 0 and 2.

```solidity
bitmap |= (1 << i);     // shorthand for bitmap = bitmap | (1 << i)
```

### Clear a bit

Unregister user 2, starting from `00000111`. The flipped mask is `11111011`:

```text
  00000111
& 11111011
----------
  00000011    → bit 2 is OFF, bits 0 and 1 untouched
```

Clearing a bit that is already OFF changes nothing, so clearing is idempotent too.

```solidity
bitmap &= ~(1 << i);    // inside out: shift, flip, apply
```

### Toggle a bit

XOR with the mask flips the bit. Toggling user 2 twice returns to the start:

```text
  00000101
^ 00000100
----------
  00000001    → was ON, now OFF

  00000001
^ 00000100
----------
  00000101    → back to the start
```

```solidity
bitmap ^= (1 << i);
```

### The four moves together

| Goal | Solidity |
|---|---|
| Check | `bitmap & (1 << i) != 0` |
| Set | `bitmap \|= (1 << i)` |
| Clear | `bitmap &= ~(1 << i)` |
| Toggle | `bitmap ^= (1 << i)` |

Here they are chained on the running byte:

| Step | Action | Result | Decimal |
|:---:|---|:---:|:---:|
| 0 | Start | `00000101` | 5 |
| 1 | Register user 3 | `00001101` | 13 |
| 2 | Register user 5 | `00101101` | 45 |
| 3 | Is user 3 registered? | nonzero → **yes** | |
| 4 | Is user 4 registered? | zero → **no** | |
| 5 | Unregister user 0 | `00101100` | 44 |
| 6 | Toggle user 2 | `00101000` | 40 |

The final state has bits 3 and 5 ON, so users 3 and 5 are registered.

### A small contract

```solidity
contract Registration {
    uint256 private bitmap;

    function register(uint256 userId) external {
        bitmap |= (1 << userId);
    }

    function unregister(uint256 userId) external {
        bitmap &= ~(1 << userId);
    }

    function isRegistered(uint256 userId) external view returns (bool) {
        return bitmap & (1 << userId) != 0;
    }
}
```

### From 8 flags to 256 flags

Nothing in the logic changes when the container grows from a byte to a `uint256`. Only the number of positions changes: a `uint8` has positions 0 to 7, and a `uint256` has positions 0 to 255. One storage slot now holds 256 flags, which is the saving promised in 2.1.

If users 0 and 2 are registered, the whole `uint256` is just the number 5, because positions 3 to 255 hold `0` and add nothing.

**What about a `userId` of 256 or more?** Position 256 does not exist. In a `uint8`, `1 << 8` slides the `1` off the edge and gives `00000000`. For a `uint256`, `1 << 256` also gives `0`. So `register(256)` runs `bitmap |= 0`, which changes nothing and **does not revert**, and `isRegistered(256)` later returns `false`. This is the silent shift behavior from 2.5.

In a claim system this is dangerous. With `require(!claimed(index))` followed by `markClaimed(index)`, an `index` of 256 or more stores nothing, so the same claim can be repeated. A single-word bitmap needs a bounds check, or the buckets of 2.8.

**The trade-off:** a bitmap needs a **numeric index** as its key. It fits user IDs, token IDs and claim indexes. It cannot take an address directly, because an address is a number of about 160 bits, far too large to use as a position.

**Your turn.**
1. Start from `00001001`. Starting from that value each time, write the result of (a) setting bit 1, (b) clearing bit 0, (c) toggling bit 3.
2. Start from `00000000` and do these in order: register user 4, register user 6, unregister user 4, register user 1. What is the final byte, and its decimal value?
3. In the `Registration` contract, what does `isRegistered(300)` return, and why?

---

## 2.8 Beyond 256: Buckets

User **1000** wants to register, but a single `uint256` stops at position 255. So we use **many** `uint256` words and number them. Each word is a **bucket** holding 256 flags:

```text
bucket 0 holds flags    0 to  255
bucket 1 holds flags  256 to  511
bucket 2 holds flags  512 to  767
bucket 3 holds flags  768 to 1023
```

User 1000 falls in 768 to 1023, so it lives in **bucket 3**. We still need the bit inside that bucket.

### With plain arithmetic

How many full buckets fit before user 1000, and how far into the next one are we?

```text
1000 ÷ 256 = 3, remainder 232
```

The 3 full buckets cover flags 0 to 767 (3 × 256 = 768), and 1000 − 768 = 232 is the leftover. So user 1000 lives in **bucket 3, at bit 232**.

### Why a shortcut exists

Solidity uses shifts and masks instead of `÷`, because they are cheaper. To see why they work, write 1000 in binary using the place values from 2.3:

```text
1000 = 512 + 256 + 128 + 64 + 32 + 8

Position:  9 8 7 6 5 4 3 2 1 0
Bit:       1 1 1 1 1 0 1 0 0 0
```

Cut it after position 7:

```text
upper part (positions 9 and 8):   1 1
lower part (positions 7 to 0):    1 1 1 0 1 0 0 0
```

Every position from 8 upward is worth a multiple of 256 (position 8 is 256, position 9 is 512). So the upper part counts full buckets: `11` is **3**. The lower part adds up to 128 + 64 + 32 + 8 = **232**, always less than 256, so it is the leftover. The cut falls after position 7 because **256 = 2^8**.

### The two tools

**The bucket:** shifting right by 8 slides the lowest 8 bits off the edge and keeps the upper part.

```solidity
uint256 bucket = index >> 8;      // 1000 >> 8 = 3
```

**The bit:** AND with a mask of eight `1`s (`11111111`, which is `0xff` in hex) keeps the lowest 8 bits and blocks the rest.

```solidity
uint256 bit = index & 0xff;       // 1000 & 0xff = 232
```

Same answers as the division: bucket 3, bit 232. The rest of the job (the mask and the OR) is exactly what we did in 2.7.

**Your turn.** Where does user **513** land? Work it out with plain division first, then check it by cutting the binary.

---

## 2.9 OpenZeppelin's `BitMaps`

OpenZeppelin's `BitMaps` library is the bucket idea from 2.8 plus the four moves from 2.7, packaged for reuse.

### The container

```solidity
struct BitMap {
    mapping(uint256 => uint256) _data;   // bucket number => 256 flags
}
```

A **`struct`** bundles data under one type name. A **`mapping`** looks up a bucket's 256-bit word from its bucket number. A mapping is used instead of an array because a bucket never written reads as `0` (all flags OFF), and only the buckets we actually write cost storage. If one user has ID 5,000,000, we pay for one bucket, not for millions of empty ones.

### The functions

The functions are declared inside a `library`, which is a collection of reusable code. `internal` means the code is copied into the calling contract, and `BitMap storage bitmap` means a reference to the real storage, so edits persist. (With a `memory` copy, `set` would change a throwaway version.)

```solidity
function get(BitMap storage bitmap, uint256 index) internal view returns (bool) {
    uint256 bucket = index >> 8;
    uint256 mask = 1 << (index & 0xff);
    return bitmap._data[bucket] & mask != 0;
}

function set(BitMap storage bitmap, uint256 index) internal {
    uint256 bucket = index >> 8;
    uint256 mask = 1 << (index & 0xff);
    bitmap._data[bucket] |= mask;
}

function unset(BitMap storage bitmap, uint256 index) internal {
    uint256 bucket = index >> 8;
    uint256 mask = 1 << (index & 0xff);
    bitmap._data[bucket] &= ~mask;
}

function setTo(BitMap storage bitmap, uint256 index, bool value) internal {
    if (value) {
        set(bitmap, index);
    } else {
        unset(bitmap, index);
    }
}
```

All three main functions start with the same two lines: pick the bucket, then build the mask for the bit inside it. After that, each is one move from 2.7: `get` is the check, `set` is the OR, and `unset` is the AND with the flipped mask. `setTo` only chooses between `set` and `unset`.

**Walkthrough.** Suppose flag 1000 was set earlier. Calling `get(1000)` runs:

```text
bucket = 1000 >> 8        = 3
mask   = 1 << 232         (a lone 1 at position 232)
_data[3] & mask           = nonzero → true
```

If bucket 3 had never been written, `_data[3]` would read `0`, the AND would give `0`, and `get` would return `false`.

### Using it in a contract

```solidity
contract Registration {
    using BitMaps for BitMaps.BitMap;

    BitMaps.BitMap private registered;

    function register(uint256 userId) external {
        require(!registered.get(userId), "already registered");
        registered.set(userId);
    }

    function isRegistered(uint256 userId) external view returns (bool) {
        return registered.get(userId);
    }
}
```

`using BitMaps for BitMaps.BitMap;` lets us write `registered.get(userId)` instead of `BitMaps.get(registered, userId)`. Airdrop contracts use this same pattern to track which claim indexes are already used.

### Audit checklist

- **Index source:** can two different users map to the same index? A collision means one user's flag affects another.
- **Check before set:** is there a `get` check before `set` wherever double use matters (claims, votes)?
- **Clear logic:** can anything call `unset` or `setTo(index, false)` and reset a used flag?
- **Narrow types:** shifts on `uint8` or other small types silently drop bits.

**Your turn.** A contract calls `registered.set(2050)`. Which bucket and bit are written, and what mask is built inside that bucket?

---

## Answers to "Your turn"

**2.3**
1. `00101100`: the 1s sit at positions 5, 3 and 2, so 32 + 8 + 4 = **44**. The highest 1 is at **position 5**.
2. 100: 64 fits (36 left), 32 fits (4 left), 16 no, 8 no, 4 fits (0 left). So **`01100100`**.

**2.5**
- `1100 & 0100 = 0100` (decimal **4**)
- `1100 | 0001 = 1101` (decimal **13**)

**2.6**
- (a) **`00010000`**
- (b) **16**, reached by doubling 1 four times: 1 → 2 → 4 → 8 → 16.

**2.7**
1. Starting from `00001001` (9):
   - (a) `00001001 | 00000010` = **`00001011`**
   - (b) `00001001 & 11111110` = **`00001000`**
   - (c) `00001001 ^ 00001000` = **`00000001`**
2. `00010000`, then `01010000`, then `01000000`, then `01000010`. Decimal: 64 + 2 = **66**.
3. **false.** `1 << 300` overflows a `uint256` and becomes `0`, so `bitmap & 0` is `0`. The flag can never be stored, which is why 2.8 introduces buckets.

**2.8**
- 513 ÷ 256 = 2, remainder 1 (2 × 256 = 512), so **bucket 2, bit 1**. In binary, 513 is `1000000001`: the upper part (positions 9 and 8) is `10` = 2, and the lowest 8 bits are `00000001` = 1 ✓.

**2.9**
- 2050 ÷ 256 = 8, remainder 2 (8 × 256 = 2048), so **bucket 8, bit 2**. The mask is `1 << 2` = `...00000100`, and it is OR'd into `_data[8]`.