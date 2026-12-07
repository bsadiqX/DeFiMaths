# ** ECDSA and Digital Signatures: **

## **Table of Contents**

1. The Problem That Started Everything
2. Building Blocks of a Digital Signature
3. Modular Arithmetic: The Mathematics Behind ECDSA
4. Elliptic Curves: A Number System With a One-Way Door
5. Keys on the Curve: From Private Key to Ethereum Address
6. Signing: How ECDSA Produces (r, s)
7. Verifying: Why the Signature Check Works
8. The v Value and ecrecover
9. How ECDSA Breaks: Bugs an Auditor Hunts
10. Audit Checklist

---

## **1. The Problem That Started Everything**

In 1347, a merchant in Florence wrote a letter to his trading partner in Venice: *"Deliver one hundred bolts of silk to the bearer of this letter. I will pay on receipt."* The letter travelled by horse, by foot, by boat, passing through the hands of strangers. When it finally arrived in Venice, the trading partner looked at it and asked a question that would take six hundred more years to fully solve:

**How do I know this is real?**

Anyone with ink and parchment could have written those words. Anyone who intercepted the letter could have changed *one hundred* to *one thousand*. And if the Florence merchant later decided he did not want to pay, he could simply say: "I never wrote that."

Three problems in one envelope: proof of origin (**Authentication**), proof that nothing was changed (**Integrity**), and proof that the sender cannot later deny it (**Non-repudiation**). Humanity's answer, for centuries, was the handwritten signature and the wax seal. They worked well enough in a world of paper and ink.

Then came the internet, and everything broke. On a computer, information is just patterns of 0s and 1s. A digital file can be copied perfectly. A scanned signature can be pasted onto any document by anyone. A message can be intercepted, one character changed, and it arrives looking perfectly intact. Physical tricks prove nothing in a world where everything is just numbers.

A digital signature is designed to address all three problems simultaneously. Every concept that follows helps explain how it works. When something in a signature system breaks, we can examine whether it compromises one or more of these properties.

## **2. Building Blocks of a Digital Signature**

A digital signature relies on two fundamental building blocks:
1. Cryptographic Hashing
2. Public-Key Cryptography (Key Pair)

### **2.1 Cryptographic Hashing**
A digital signature does not normally sign the original message directly. It signs a *fingerprint* of the message. That fingerprint is called a **hash**, and the process of creating it is called **hashing**.

A hash function accepts input data of any length and processes it to produce a fixed-size output. This means that whether we provide a short word, a long message, or an entire document, the output always has the same predetermined length. For example, Ethereum's **Keccak-256** produces a 256-bit (32-byte) hash regardless of the size of the input.

**Properties of a cryptographic hash function**

- **Deterministic:** The same input always produces the same hash.
- **Fixed-length output:** Regardless of input size, Keccak-256 produces exactly 32 bytes.
- **Preimage resistance:** Given a hash, finding an input that produces it should be computationally infeasible.
- **Second-preimage resistance:** Given an input, finding a different input with the same hash should be computationally infeasible.
- **Collision resistance:** Finding any two different inputs that produce the same hash should be computationally infeasible.
- **Avalanche effect:** A small change in the input produces a drastically different-looking hash.

**Example: Changing one character** Using Foundry's `cast`, let's hash the word `Hello`, then change its first letter to lowercase and hash `hello`.
```
cast keccak "Hello"
cast keccak "hello"
```
Notice that changing just one letter produces a completely different looking hash. This demonstrates the avalanche effect: a small change in the input causes a significant, unpredictable change in the output.

### **2.2 Public-Key Cryptography (Key Pair)**

Hashing gives us a way to identify the contents of a message, but it has one limitation: anyone can hash a message. For example, if Alice sends Bob a message, Bob can calculate its hash. But that hash alone cannot prove that Alice created or approved the message.

We need a way to create something that:
- Only Alice, who possesses a secret value, can generate.
- Bob can independently check without knowing Alice's secret value.
This is what **public-key cryptography** provides.

It uses two mathematically related keys:
- **Private key:** A secret number that its owner keeps private. In a digital signature system, it is used to generate signatures.
- **Public key:** A value mathematically derived from the private key. It can be shared publicly and is used to verify signatures created with the corresponding private key.

**How are the two keys related?**
The public key is generated from the private key through a mathematical operation. The important property is that calculating the public key from the private key is computationally easy, but reversing that calculation to recover the private key is computationally infeasible when the system is secure.

In other words:
```
Private key
     |
     | Mathematical operation
     v
Public key
```

You can calculate the public key if you know the private key. However, knowing the public key does not give you a practical way to recover the private key. This one way mathematical relationship allows us to share the public key without exposing the private key.

**How does this enable digital signatures?**
let's say Alice wants to send Bob a digitally signed message.
1. Alice uses her private key to generate a signature for the message digest.
2. Alice sends Bob the original message and its signature.
3. Bob uses Alice's public key to verify the signature.
4. If verification succeeds, Bob knows that the signature is valid for that message and corresponds to Alice's public key.

Bob does not need Alice's private key to perform verification. This is the fundamental idea behind digital signatures: **the private key creates the signature, while the corresponding public key verifies it.**

#### **Exercise: Generate a key pair using Foundry**

Foundry's `cast wallet new` command generates a new Ethereum wallet.

Run:
```
cast wallet new
```

You will receive output similar to:

```
Successfully created new keypair.

Address:      0x...
Private key:  0x...
```

The private key is the secret value. The public key is mathematically derived from it, and the Ethereum address is subsequently derived from the public key.

For this exercise, use a disposable wallet. Never expose or use the private key of a wallet holding real funds.

#### **Derive an address from a private key**

You can use `cast wallet address` to derive the Ethereum address associated with a private key.

Your Cast version accepts the private key as a positional argument:

```
cast wallet address 0xYOUR_PRIVATE_KEY
```

Alternatively, assign the private key to a shell variable:

```
PRIVATE_KEY=0xYOUR_PRIVATE_KEY

cast wallet address "$PRIVATE_KEY"
```

The resulting address should match the address returned by `cast wallet new`.

This demonstrates that the Ethereum address is derived from the private key through public-key generation and address derivation. It is not an independently chosen value.

**A note about shell variables:** `$PRIVATE_KEY` is not automatically your private key. It is a reference to a variable whose value you must first assign. If that variable is empty or undefined, the shell passes no private-key value to Cast.

#### **Sign a message**

1. Assign your disposable wallet's private key
```
PRIVATE_KEY=0xYOUR_PRIVATE_KEY
```

2. Derive its Ethereum address
```
ADDRESS=$(cast wallet address "$PRIVATE_KEY")
```

3. Sign a message and capture the signature
```
SIGNATURE=$(cast wallet sign "Transfer 100 USDC to Bob" --private-key "$PRIVATE_KEY")
```

4. Verify the signature
```
cast wallet verify \
  --address "$ADDRESS" \
  "Transfer 100 USDC to Bob" \
  "$SIGNATURE"
```

5. Now try changing the message:
```
cast wallet verify \
  --address "$ADDRESS" \
  "Transfer 900 USDC to Bob" \
  "$SIGNATURE"
```


## **3. Modular Arithmetic: The Mathematics Behind ECDSA**

### **3.1 The problem**

In Section 2.2 we said the public key is made from the private key by an operation that is easy forward and infeasible to reverse. Why can't normal arithmetic do this? Suppose the rule is "public key = private key × 7":

```
private key = 12
public key  = 12 × 7 = 84
```

An attacker sees 84 and divides: 84 ÷ 7 = 12. The private key is recovered. Normal arithmetic is too friendly, because every operation has an obvious undo.

We need a number system where going forward is easy but undoing it is a nightmare. ECDSA is built on one. Its foundation is numbers that **wrap around**. This is called **modular arithmetic**.

### **3.2 The clock**

It is 10 o'clock and you wait 5 hours. Normal arithmetic says 10 + 5 = 15, but no clock shows 15. The clock runs out of numbers and starts over, so the answer is 3 o'clock.

For our running example we use **days of the week**, a clock with 7 positions:

```
0 = Sun, 1 = Mon, 2 = Tue, 3 = Wed, 4 = Thu, 5 = Fri, 6 = Sat
```

Adding means "move forward that many days". After Saturday (6) you continue from Sunday (0).

### **3.3 The "mod" operation**

- **Modulus:** the size of the clock, meaning how many positions it has. Our weekday clock has modulus **7**.
- **mod:** the operation "wrap this number onto the clock and tell me where it lands." The result is the **remainder after division by the modulus**.

**Solved example 1.** It is Friday (5). What day is it 4 days later?

```
5 + 4 = 9
```

There is no day 9. 7 goes into 9 once (one full lap), and 7 × 1 = 7. Leftover: 9 − 7 = 2.

```
9 mod 7 = 2     (Tuesday)
```

**Solved example 2.** What is 20 mod 7?

7 goes into 20 two times, and 7 × 2 = 14. Leftover: 20 − 14 = 6.

```
20 mod 7 = 6
```

**Solved example 3.** What is 14 mod 7?

7 goes into 14 exactly two times. Leftover: 0.

```
14 mod 7 = 0
```

Any exact multiple of the modulus lands on 0.

**Rule:** the answer is always between 0 and (modulus − 1). On a clock of 7 you can only land on 0, 1, 2, 3, 4, 5, or 6.

### **3.4 Addition and multiplication wrap**

Do the normal arithmetic, then wrap the result.

**Solved example 4.** What is 3 × 4 mod 7?

```
3 × 4 = 12
12 mod 7 = 5      (7 goes in once, 12 − 7 = 5)
```

Multiplication on the clock can also be pictured as repeated jumps. `2 × 4` means "jump 2 days, four times", starting from Sunday:

```
Sun (0) -> Tue (2) -> Thu (4) -> Sat (6) -> Mon (1)     (6 + 2 = 8, wraps to 1)
```

So `2 × 4 mod 7 = 1`.

### **3.5 Subtraction: The Additive Inverse**

So far, addition and multiplication wrap around the clock without trouble. Subtraction is different, because ordinary subtraction can produce **negative numbers**, and our clock has no negative positions. It only has the positions 0 to 6.

Remember the weekday clock: Sunday is 0, Monday is 1, and so on until Saturday, which is 6. We are working **modulo 7**.

Today is Tuesday (2). What day was it five days ago? On paper we can count backwards:

```
Tuesday (2)
  1 day back  -> Monday (1)
  2 days back -> Sunday (0)
  3 days back -> Saturday (6)
  4 days back -> Friday (5)
  5 days back -> Thursday (4)
```

We land on Thursday (4).

Ordinary subtraction gives a different-looking answer:

```
2 - 5 = -3
```

But −3 is not a position on our clock. Counting backwards works for a person with fingers, but the formulas of ECDSA are full of minus signs (point addition has `s² - x1 - x2`, and the mirror of a point (x, y) is (x, −y)). Those formulas work on a clock with no negative positions. We need a way to subtract that **only ever adds**, so we never leave the clock.

That way is called the **additive inverse**.

#### **What is an additive inverse?**

With ordinary numbers, every number has a partner that cancels it:

```
3 + (-3) = 0
```

Zero is special: adding it changes nothing (3 + 0 = 3). The partner brings you **back to zero**.

On a clock, the **additive inverse** of a number is the number you add to it to land on 0.

Let's find the additive inverse of 3 on the clock of 7 by testing every position:

```
3 + 0 = 3     lands on 3
3 + 1 = 4     lands on 4
3 + 2 = 5     lands on 5
3 + 3 = 6     lands on 6
3 + 4 = 7     7 mod 7 = 0    <-- lands on 0
```

So the additive inverse of 3 is **4**. Check on the weekday clock: Wednesday (3), move 4 days forward: Thu, Fri, Sat, Sun. You land on Sunday (0).

#### **The shortcut**

Every number and its inverse add up to exactly one full cycle (7). So we do not have to test every position:

```
additive inverse of a = 7 - a
```

Solved examples:

```
Inverse of 5:  7 - 5 = 2     check: 5 + 2 = 7,  7 mod 7 = 0
Inverse of 6:  7 - 6 = 1     check: 6 + 1 = 7,  7 mod 7 = 0
Inverse of 1:  7 - 1 = 6     check: 1 + 6 = 7,  7 mod 7 = 0
```

Zero is its own inverse (0 + 0 = 0).

The full table for the clock of 7:

| Number | Additive inverse | Check |
|---:|---:|---:|
| 0 | 0 | 0 + 0 = 0 |
| 1 | 6 | 1 + 6 = 7 |
| 2 | 5 | 2 + 5 = 7 |
| 3 | 4 | 3 + 4 = 7 |
| 4 | 3 | 4 + 3 = 7 |
| 5 | 2 | 5 + 2 = 7 |
| 6 | 1 | 6 + 1 = 7 |

The relationship works in both directions: the inverse of 3 is 4, and the inverse of 4 is 3.

For a general modulus `n`, the additive inverse of `a` is written `-a mod n`, and for `a` between 1 and `n - 1` it equals:

```
-a mod n = n - a
```

So the line `-3 mod 7 = 4` just means "the additive inverse of 3 is 4".

#### **Subtraction = adding the inverse**

With ordinary numbers, subtracting is adding the negative: `a - b = a + (-b)`. The same rule works on the clock.

Back to our opening question: Tuesday (2), go back 5 days.

```
additive inverse of 5 = 7 - 5 = 2
2 + 2 = 4      -> Thursday (4)
```

This matches the answer we got by counting backwards, but we used only addition. No negative number appeared at any step.

Another example: Thursday (4), go back 2 days.

```
additive inverse of 2 = 7 - 2 = 5
4 + 5 = 9
9 mod 7 = 2    -> Tuesday (2)
```

Subtraction is not a new operation on the clock. It is addition using the inverse of the number being subtracted.

#### **Why this matters for ECDSA**

ECDSA uses two clocks (explained in Section 4): the clock **p** for point coordinates, and the clock **n** for scalars such as the signature numbers `r` and `s`. The additive inverse shows up on both:

- **On the p-clock:** the mirror of a point (x, y) is (x, −y mod p), which is `(x, p - y)`. That "minus" means the additive inverse of y on the clock, not a negative number.
- **On the n-clock:** the additive inverse of a signature value `s` is `n - s`. In Section 9.2 we will see that `(r, n - s)` is also a valid signature for the same message. That is the **signature malleability bug**.

> **Remember.** The additive inverse of a is the number that brings a back to 0 on the clock: `n - a`. Modular subtraction means adding the inverse instead of subtracting.

### **3.6 Division: The Multiplicative Inverse**

Addition, subtraction, and multiplication all work on the clock. Division is the last operation, and it has the same problem as subtraction: it does not translate directly.

Remember the weekday clock, modulo 7. Start with a multiplication:

```
3 × 4 = 12
12 mod 7 = 5
```

We are now standing on 5. How do we get back to 3? With ordinary numbers we would divide: 12 ÷ 4 = 3. But the clock has no fractions, only the positions 0 to 6, so there is no "÷" button. The ECDSA formulas need division in many places (the slope in point addition, `k⁻¹` in signing, `s⁻¹` in verifying), so we need a way to divide that **only ever multiplies**.

That way is called the **multiplicative inverse**.

#### **Why ordinary division works**

Dividing by 4 is the same as multiplying by 1/4. Why does that undo "× 4"?

```
× 4, then × 1/4   =   × (4 × 1/4)   =   × 1
```

Multiplying by 1 changes nothing. That is why 1 is called the **multiplicative identity**, the same way 0 is the additive identity for addition (3.5).

So the undo of "× 4" is a number that, multiplied by 4, gives **1**.

#### **What is a multiplicative inverse?**

On a clock, the **multiplicative inverse** of a number a is the number you multiply it by to land on **1**. It is written **a⁻¹**.

Here `⁻¹` does not mean "minus one". It means "the number that undoes × a".

Let's find the multiplicative inverse of 4 on the clock of 7 by testing:

```
4 × 1 = 4     lands on 4
4 × 2 = 8     8 mod 7 = 1    <-- lands on 1
```

So **4⁻¹ = 2**.

Now go back to our opening problem. We were standing on 5 after multiplying 3 by 4. Multiply by the inverse of 4, which is 2:

```
5 × 2 = 10
10 mod 7 = 3     <-- back to 3
```

The inverse undid the multiplication. Reason: "× 4, then × 2" is "× 8", and 8 mod 7 = 1, which changes nothing.

#### **Finding another inverse**

Inverse of 3 on the clock of 7:

```
3 × 1 = 3
3 × 2 = 6
3 × 3 = 9     -> 2
3 × 4 = 12    -> 5
3 × 5 = 15    -> 1     <-- found it
```

So **3⁻¹ = 5**.

Unlike the additive inverse, there is no "7 − a" shortcut for small clocks. You find it by testing, and the full table for the clock of 7 is:

| Number | Multiplicative inverse | Check |
|---:|---:|---:|
| 1 | 1 | 1 × 1 = 1 |
| 2 | 4 | 2 × 4 = 8 → 1 |
| 3 | 5 | 3 × 5 = 15 → 1 |
| 4 | 2 | 4 × 2 = 8 → 1 |
| 5 | 3 | 5 × 3 = 15 → 1 |
| 6 | 6 | 6 × 6 = 36 → 1 |

The relationship works in both directions: the inverse of 3 is 5, and the inverse of 5 is 3. The number 6 is its own inverse.

Zero is missing from the table. Zero times anything is 0, so it can never land on 1. **Zero has no multiplicative inverse**, just as on ordinary numbers you cannot divide by zero.

On the huge clocks of ECDSA, nobody tests every position. Computers find the inverse with a fast method, so a table is never needed. All you need to understand is what the inverse is.

#### **Division = multiplying by the inverse**

With ordinary numbers, `a ÷ b = a × (1/b)`. The same rule works on the clock:

```
a ÷ b = a × (inverse of b)
```

Solved example: **6 ÷ 2**.

```
inverse of 2 = 4
6 × 4 = 24
24 mod 7 = 3
```

Check: multiply the answer by 2 and see if we get the starting number back. `3 × 2 = 6` ✔

Solved example: **3 ÷ 4**.

```
inverse of 4 = 2
3 × 2 = 6
```

Check: `6 × 4 = 24`, and `24 mod 7 = 3` ✔

Division is not a new operation on the clock. It is multiplication using the inverse of the number we divide by.

#### **Two inverses side by side**

Do not mix these up:

```
Additive inverse of 3:        4    (3 + 4 lands on 0, undoes +)
Multiplicative inverse of 3:  5    (3 × 5 lands on 1, undoes ×)
```

| | Additive inverse | Multiplicative inverse |
|---|---|---|
| Undoes | addition | multiplication |
| Lands on | 0 | 1 |
| Used for | subtraction | division |
| Written | −a | a⁻¹ |
| Exists for | every number | every number except 0 |

#### **Why this matters for ECDSA**

Division appears on both clocks (explained in Section 4):

- **On the p-clock:** the slope in point addition is `(y2 - y1) / (x2 - x1)`. Example from our toy curve (p = 13): to double a point we divide by 10, and the inverse of 10 on the clock of 13 is 4, because `10 × 4 = 40` and `40 mod 13 = 1`.
- **On the n-clock:** signing uses `k⁻¹` (`s = k⁻¹ × (z + r × d)`), and verifying uses `s⁻¹`. These are exactly the inverses we just found, only on a different clock.

> **Remember.** The multiplicative inverse of a is the number that brings a to **1**. Modular division means multiplying by the inverse instead of dividing. Zero has no inverse, and inverses are only guaranteed to exist when the clock size is **prime** (Section 3.7).


### **3.7 Why the Clock Must Be Prime**

In 3.6 we said inverses are "only guaranteed" on certain clocks. Let's see what goes wrong on a bad clock.

Take a clock of **6** (positions 0 to 5) and look for the multiplicative inverse of 2, the number that lands 2 on 1:

```
2 × 1 = 2
2 × 2 = 4
2 × 3 = 6     6 mod 6 = 0
2 × 4 = 8     8 mod 6 = 2
2 × 5 = 10    10 mod 6 = 4
```

Nothing lands on 1. So **2 has no inverse on the clock of 6**, and dividing by 2 is impossible.

**Why it fails.** Look at the results: only 2, 4, 0, 2, 4. Multiplying by 2 can only reach the even positions, and 1 is odd. The number 2 and the clock size 6 share a factor (both are divisible by 2), which traps the results.

There is a second problem. On this clock `2 × 3 = 0`, even though neither 2 nor 3 is zero. With ordinary numbers a product is zero only if one of the factors is zero. Here that rule breaks, and division stops making sense.

**Which numbers have an inverse on the clock of 6?**

```
1 × 1 = 1   ->  inverse of 1 is 1
5 × 5 = 25  ->  25 mod 6 = 1  ->  inverse of 5 is 5
```

Only 1 and 5 work. The numbers 2, 3, and 4 share a factor with 6, so they have none.

**The fix: use a prime clock.** A **prime** number is divisible only by 1 and itself (7, 13, 101, and so on). A prime clock shares no factor with any position from 1 to (size − 1), so **every non-zero number has an inverse**. That is why the clock of 7 had a full table in 3.6.

Test it on a clock of 5 (also prime), finding the inverse of 2:

```
2 × 3 = 6    6 mod 5 = 1    <-- found it, inverse of 2 is 3
```

> **Remember.** ECDSA needs division everywhere, so it only uses prime clocks. Both of its real clocks, **p** (for coordinates) and **n** (for scalars), are huge primes. This is also why the toy curve uses p = 13 and n = 7, both prime.

#### **Your turn**

1. Does 4 have an inverse on the clock of 8? Test 4 × 1, 4 × 2, and so on.
2. Find the inverse of 3 on the clock of 5.

**Answers**

1. `4 × 1 = 4`, `4 × 2 = 8 → 0`, `4 × 3 = 12 → 4`, `4 × 4 = 16 → 0`... it never lands on 1. **No inverse**, because 4 and 8 share a factor.
2. `3 × 2 = 6 → 1`. The inverse of 3 on the clock of 5 is **2**.

---

### **3.8 The One-Way Door: Powers on a Clock**

In 3.1 we wanted an operation that is easy forward and impossible to undo. We now have the tools to see one.

A **power** means repeated multiplication: `3^4 = 3 × 3 × 3 × 3`. On the clock of 7, wrap after every result.

**Powers of 3 on the clock of 7:**

```
3^1 = 3
3^2 = 9      -> 2
3^3 = 27     -> 6
3^4 = 81     -> 4
3^5 = 243    -> 5
3^6 = 729    -> 1
```

**Forward (easy).** Give me the exponent and I give you the position. "What is 3^5?" Answer: 5.

**Backward (hard).** Give me the position and I must find the exponent. "3 to which power lands on 4?" The results jump around with no visible pattern (3, 2, 6, 4, 5, 1), so the only method is to scan the list until we hit 4. Answer: the power is 4.

On a clock of 7 that scan takes seconds. On a clock of about 2^256 positions, the scan would take longer than the age of the universe, even though computing forward stays fast. This problem is called the **discrete logarithm problem**.

This is the one-way door we wanted. ECDSA uses a stronger version of the same idea, where the "numbers" are points on a curve (Section 4).

#### **Your turn**

Powers of 5 on the clock of 7: `5^1 = 5`, `5^2 = 25 → 4`, `5^3 = 125 → 6`. Find 5^4, 5^5, 5^6. Then: 5 to which power lands on 2?

**Answer**

```
5^4 = 625  -> 2     (7 × 89 = 623, leftover 2)
5^5 = 3125 -> 3
5^6 = 15625 -> 1
```

5 to the power **4** lands on 2.

---

### **3.9 Clock Math in Solidity**

This section is an audit note, not part of the math. ECDSA itself is not tied to any language. But when contracts do clock math by hand (custom verifiers, libraries, scaling code), these are the traps.

```solidity
uint256 a = 9 % 7;               // 2     (mod)
uint256 b = addmod(5, 4, 7);     // 2     ((5 + 4) mod 7)
uint256 c = mulmod(3, 4, 7);     // 5     ((3 × 4) mod 7)
```

- **`addmod` and `mulmod` do not overflow in the middle.** They compute the full result before wrapping. Writing `(a * b) % n` with huge values reverts on overflow in Solidity 0.8+ (and silently wraps in older versions).
- **Plain subtraction reverts below 0.** `a - b` reverts in 0.8+ when `b > a`. The clock way is to add the additive inverse: `addmod(a, n - b, n)` (requires `b <= n`).
- **Do not write `(a + n - b) % n`.** It looks right, but `a + n` can overflow when `n` is near 2^256, which is exactly the case for secp256k1.
- **Inverses on huge clocks** are not found by testing. Contracts usually use the `modexp` precompile or a library, so review that code carefully.

---

## **4. Elliptic Curves: A Number System With a One-Way Door**

### **4.1 The problem**

In 3.8 we found a one-way door: powers on a clock. Going forward is easy (`3^5 = 5`), but going backward ("3 to which power lands on 4?") needs a scan.

That door works, but there is a catch. To make it safe, the clock must be huge, with numbers thousands of bits long. Big numbers mean slow math, big keys, and more bytes to store and send. On a blockchain every byte costs money.

Elliptic curves give the same one-way door with only **256-bit** numbers. To see how, compare the two:

```
Powers on a clock:   3^4  =  3 × 3 × 3 × 3        repeat MULTIPLICATION
Curve version:       4G   =  G + G + G + G        repeat POINT ADDITION
```

We keep the idea ("repeat an operation, easy forward, hard backward") but replace the numbers with **points on a curve** and the multiplication with a new operation called **point addition**. This chapter builds those pieces one at a time.

### **4.2 The curve equation**

Bitcoin and Ethereum use a curve called **secp256k1**. (The name is a code: **sec** = Standards for Efficient Cryptography, **p** = built on a prime clock, **256** = size in bits, **k** = a special family called Koblitz, **1** = the first of that kind.) Its equation is:

```
y² = x³ + 7
```

A **point** is a pair (x, y) that makes this equation true. With ordinary numbers this draws a smooth curve. In ECDSA, however, x and y are not ordinary numbers. They live on a clock with a huge prime modulus **p**, so the equation becomes:

```
y² mod p = (x³ + 7) mod p
```

On a clock the "curve" is not a smooth line anymore. It is a scattered set of dots. We never need the picture. We only need the equation and the formulas.

### **4.3 Our toy curve (the running example for the whole guide)**

Real secp256k1 has a 256-bit p, which we cannot do by hand. We use the same equation on a tiny clock: **p = 13**.

Our job: find every point (x, y) with `y² mod 13 = (x³ + 7) mod 13`.

**Step 1. List the squares on the clock of 13.**

A number is a **square** on the clock if some y has `y²` equal to it. We need this because for each x the right side gives a number, and a point exists only if that number is a square.

```
0²=0    1²=1    2²=4    3²=9    4²=16 → 3    5²=25 → 12    6²=36 → 10
7²=49 → 10    8²=64 → 12    9²=81 → 3    10²=100 → 9    11²=121 → 4    12²=144 → 1
```

The squares are: **0, 1, 3, 4, 9, 10, 12**.

**Step 2. For each x from 0 to 12, compute (x³ + 7) mod 13.**

Example, x = 7: `7³ + 7 = 343 + 7 = 350`, and `350 mod 13 = 12`.

The full table:

| x | x³ + 7 | mod 13 | Is it a square? |
|---:|---:|---:|:---|
| 0 | 7 | 7 | no |
| 1 | 8 | 8 | no |
| 2 | 15 | 2 | no |
| 3 | 34 | 8 | no |
| 4 | 71 | 6 | no |
| 5 | 132 | 2 | no |
| 6 | 223 | 2 | no |
| 7 | 350 | 12 | **yes** |
| 8 | 519 | 12 | **yes** |
| 9 | 736 | 8 | no |
| 10 | 1007 | 6 | no |
| 11 | 1338 | 12 | **yes** |
| 12 | 1735 | 6 | no |

**Step 3. Find y for each good x.**

For x = 7, 8, and 11 the value is 12. From the squares list, `5² = 12` and `8² = 12`, so y = 5 or y = 8:

```
(7, 5)    (7, 8)
(8, 5)    (8, 8)
(11, 5)   (11, 8)
```

**Notice the pairs.** For every x, the two y values add up to 13 (5 + 8). This is not luck. If y works, then −y works too, because `(−y)² = y²`. And "−y" on the clock is the additive inverse of y (3.5), which is `13 − y`. So points come in **mirror pairs**: (x, y) and (x, 13 − y). Remember this, because it returns in 4.5 and in Section 9.2.

**Check a point.** Is (8, 5) on the curve?

```
y² = 5² = 25 → 12
x³ + 7 = 519 → 12     ✔ both sides are 12
```

Besides these six points, we add one special point **O** (explained in 4.5). The toy curve has **7 points** in total.

#### **Your turn**

1. Is (11, 8) on the curve? Check both sides.
2. Is (9, 3) on the curve? Check both sides.
3. What are the two points with x = 8?

**Answers**

1. Left: `8² = 64 → 12`. Right: `11³ + 7 = 1338 → 12`. Equal, so **yes** ✔
2. Left: `3² = 9`. Right: `9³ + 7 = 736 → 8`. 9 is not 8, so **no**. (This matches the table: x = 9 is not a good x.)
3. (8, 5) and (8, 8)

---

### **4.4 Point addition**

**The problem.** We want an operation that takes two points and gives a third point **on the same curve**. This is our replacement for multiplication.

**The geometric idea.** Draw a straight line through the two points. It hits the curve at exactly one more spot. Reflect that spot across the x-axis (flip it upside down). The flipped spot is the answer. On a clock the picture is scattered dots, but the same recipe works as a formula, and the formula is what we use. You do not need to derive it, only use it correctly.

**Recipe A. Adding two different points P1 = (x1, y1) and P2 = (x2, y2):**

```
slope   s  = (y2 - y1) / (x2 - x1)
new x   x3 = s² - x1 - x2
new y   y3 = s × (x1 - x3) - y1
```

The **slope** is just the steepness of the line through the two points. Here it is a number computed by the formula.

**Recipe B. Adding a point to itself (doubling), P1 = (x1, y1):**

```
slope   s  = (3 × x1²) / (2 × y1)
new x   x3 = s² - 2 × x1
new y   y3 = s × (x1 - x3) - y1
```

Why a different slope? With one point there is no second point to draw a line through, so we use the line that just touches the curve at that point (the **tangent**). For this curve, the tangent's slope is `3x² / 2y`. The rest of the recipe is the same.

**All the arithmetic is on the p-clock.** Every minus is an additive inverse (3.5). Every division is multiplication by a multiplicative inverse (3.6). This is exactly why we needed chapter 3.

**Solved example.** Add (7, 5) + (8, 5) on the clock of 13.

```
slope:  s  = (5 - 5) / (8 - 7) = 0 / 1 = 0
x3 = 0² - 7 - 8 = -15        -> -15 + 26 = 11
y3 = 0 × (7 - 11) - 5 = -5   -> -5 + 13 = 8

(7, 5) + (8, 5) = (11, 8)
```

Check it is on the curve: `8² = 64 → 12`, and `11³ + 7 = 1338 → 12` ✔.

(When a result is negative, add 13 until it lands between 0 and 12. Here −15 needed two laps.)

#### **Your turn**

Add (8, 5) + (11, 8). Show the slope, x3, and y3. Then check the result is on the curve.

**Answer**

```
s  = (8 - 5) / (11 - 8) = 3 / 3 = 1
x3 = 1² - 8 - 11 = -18        -> -18 + 26 = 8
y3 = 1 × (8 - 8) - 5 = -5     -> 8

(8, 5) + (11, 8) = (8, 8)
```

Check: `8² = 64 → 12`, and `8³ + 7 = 519 → 12` ✔.

---

### **4.5 The point at infinity**

**The problem.** What happens when we add a point to its **mirror image**, for example (7, 5) and (7, 8)? Both points have the same x, so the line through them goes straight up. It never hits the curve a third time. The slope formula would divide by `x2 - x1 = 0`, and zero has no inverse (3.6).

**The fix.** We define the answer as a special extra point, **O**, called the **point at infinity**. It is not on the picture. It is a name for "the line escaped upward".

O behaves like **zero**:

```
P + O = P            (adding O changes nothing)
P + (mirror of P) = O     (a point and its mirror cancel out)
```

Compare with 3.5: the mirror of P = (x, y) is `-P = (x, -y)`, the **additive inverse** of the point. Just as `3 + 4 = 0` on the weekday clock, `P + (-P) = O` on the curve. Same idea, different objects.

Example: the mirror of (7, 5) is (7, 13 − 5) = (7, 8), so (7, 5) + (7, 8) = O.

#### **Your turn**

1. What is (11, 8) + (11, 5)?
2. What is the mirror of (8, 5)?

**Answers**

1. They share x = 11 and their y values add to 13, so they are mirrors: the answer is **O**.
2. (8, 13 − 5) = **(8, 8)**

---

### **4.6 Scalar multiplication: the operation that matters**

**The problem.** Now that we can add points, we can do the repeated operation we wanted in 4.1. **Scalar multiplication** means adding a point to itself many times:

```
3 × G = G + G + G
```

"Scalar" just means "an ordinary number" (here 3), to tell it apart from a point.

Pick the starting point **G = (7, 5)**. It is called the **generator** because all other points we reach are built from it. Let's compute its multiples.

**1G** = (7, 5).

**2G** (double G = (7, 5), Recipe B):

```
slope top:     3 × 7² = 147       147 mod 13 = 4
slope bottom:  2 × 5  = 10
inverse of 10 on clock 13: 4      (10 × 4 = 40, 40 mod 13 = 1)
s  = 4 × 4 = 16 -> 3

x3 = 3² - 2×7 = 9 - 14 = -5     -> 8
y3 = 3 × (7 - 8) - 5 = -8       -> 5

2G = (8, 5)
```

**3G** = 2G + G = (8, 5) + (7, 5). We already computed this (order does not matter): **(11, 8)**.

**4G** (double 2G = (8, 5)):

```
slope top:     3 × 8² = 192       192 mod 13 = 10
slope bottom:  2 × 5  = 10
s  = 10 / 10 = 1

x3 = 1² - 2×8 = -15             -> 11
y3 = 1 × (8 - 11) - 5 = -8      -> 5

4G = (11, 5)
```

**Now a surprise: 4G + 3G.** 4G = (11, 5) and 3G = (11, 8) have the same x and are mirrors. By 4.5:

```
4G + 3G = O     so     7G = O
```

We have reached "zero". What comes next? `8G = 7G + G = O + G = G`. We are back at the start, so the table repeats every 7 steps.

**The mirror rule.** Since `kG + (7 − k)G = 7G = O`, the point (7 − k)G is the mirror of kG. That gives the rest of the table for free:

```
5G = mirror of 2G = (8, 8)
6G = mirror of 1G = (7, 8)
```

**Check 5G with the formula**, 5G = 4G + G = (11, 5) + (7, 5):

```
s  = (5 - 5) / (7 - 11) = 0
x3 = 0 - 11 - 7 = -18   -> 8
y3 = 0 × (11 - 8) - 5 = -5   -> 8

5G = (8, 8) ✔
```

**The complete table for the toy curve:**

```
1G = (7, 5)
2G = (8, 5)
3G = (11, 8)
4G = (11, 5)     <- mirror of 3G
5G = (8, 8)      <- mirror of 2G
6G = (7, 8)      <- mirror of 1G
7G = O           <- "zero", the table repeats from here
8G = 1G,  9G = 2G,  10G = 3G, ...
```

#### **Your turn**

Use the formula to compute 6G = 5G + G = (8, 8) + (7, 5). Check that it matches the table.

**Answer**

```
s  = (5 - 8) / (7 - 8) = (-3) / (-1) = 3
x3 = 3² - 8 - 7 = -6    -> 7
y3 = 3 × (8 - 7) - 8 = -5   -> 8

6G = (7, 8) ✔
```

---

### **4.7 The order n and the two clocks**

The table repeats after 7 steps. The number of steps before we return to O is called the **order** of G, written **n**. On our toy curve **n = 7**. On secp256k1, n is a huge prime close to 2^256.

So the multiples of G wrap around at n, just like a clock:

```
9G = 2G          because 9 mod 7 = 2
12G = 5G         because 12 mod 7 = 5
14G = O          because 14 mod 7 = 0
```

Any scalar can be reduced **mod n** before multiplying.

> **Two clocks. Never mix them up.**
>
> | Clock | Used for | Toy | secp256k1 |
> |---|---|---|---|
> | **p** | the **coordinates** x and y | 13 | a huge prime |
> | **n** | the **scalars**: private key d, nonce k, signature numbers r and s | 7 | a different huge prime |
>
> Point math (x, y) uses p. Signature math (r, s) uses n.

**Why n must be prime.** The same reason as 3.7. Signing and verifying use `k⁻¹` and `s⁻¹`, inverses on the n-clock, and inverses are guaranteed for every non-zero number only when the clock size is prime.

**Why this matters to an auditor.** The signature numbers r and s must be between 1 and n − 1. A value of 0 or anything ≥ n is not a valid signature, and a custom verifier that forgets this check can accept bad inputs. The built-in `ecrecover` rejects them, so it returns `address(0)` (9.3).

#### **Your turn**

1. What is 16G on the toy curve?
2. If Q = (8, 8), what is d (where Q = dG)?

**Answers**

1. 16 mod 7 = 2, so **2G = (8, 5)**
2. From the table, 5G = (8, 8), so **d = 5**. (Also d = 12, 19, ... since they wrap, but we use the smallest, between 1 and n − 1.)

---

### **4.8 The one-way door**

**Forward (easy).** Given a number d, compute `d × G`. Adding G to itself d times would take forever for a 256-bit d, but there is a fast method called **double and add**.

The idea: build big multiples by doubling, then combine them. To get 13G, write 13 as `8 + 4 + 1`:

```
G -> 2G -> 4G -> 8G        (3 doublings)
13G = 8G + 4G + G          (2 additions)
```

That is 5 operations instead of 12. For a 256-bit number it takes at most about 256 doublings and 256 additions, **a few hundred operations**, which a computer does instantly.

(On our toy the answer would wrap around at n = 7, but the method is the same. Example: `6G = 4G + 2G`. We have 2G and 4G from 4.6, so one addition gives 6G.)

**Backward (infeasible).** Given the point Q = d × G, find d. This is the **Elliptic Curve Discrete Logarithm Problem (ECDLP)**.

Why is it hard? Look at the x-coordinates of the toy table: 7, 8, 11, 11, 8, 7. They jump around with no pattern connecting d to the point. The only known approach is to try values of d until one matches.

```
Toy:        scan 7 rows              instant
secp256k1:  scan about 2^256 rows    longer than the age of the universe
```

This is the one-way door that protects every private key: **d → Q is easy, Q → d is not.**

#### **Your turn**

1. Which method would compute 6G with the fewest additions: adding G five times, or double-and-add? Show the steps for double-and-add.
2. Someone gives you Q = (7, 8). Find d by scanning the table.

**Answers**

1. Double-and-add: 2G (one doubling), 4G (another doubling), then `6G = 4G + 2G` (one addition). That is 3 operations versus 5 additions. Check: (11, 5) + (8, 5): `s = 0`, `x3 = 0 - 11 - 8 = -19 → 7`, `y3 = -5 → 8`, so **(7, 8)** ✔
2. 6G = (7, 8), so **d = 6**.

---

### **4.9 The real curve: secp256k1**

```
curve:   y² = x³ + 7
p      = 2^256 - 2^32 - 977
n      = 0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEBAAEDCE6AF48A03BBFD25E8CD0364141
G      = ( Gx , Gy )
Gx     = 0x79BE667EF9DCBBAC55A06295CE870B07029BFCDB2DCE28D959F2815B16F81798
Gy     = 0x483ADA7726A3C4655DA4FBFC0E1108A8FD17B448A68554199C47D08FFB10D4B8
```

- **p** is the clock for the coordinates (a prime).
- **n** is the clock for the scalars (a different prime, slightly smaller than p).
- **G** is one fixed, publicly known point. Everyone on Ethereum and Bitcoin uses the same curve and the same G. **Only the private key differs between people.**

Just like our toy curve, the number of points on the real curve equals n, so every non-zero point can be reached from G.

---

### **Chapter 4 Summary**

- Elliptic curves give the same one-way door as powers on a clock, but with 256-bit numbers.
- A **point** is an (x, y) pair satisfying `y² = x³ + 7` on the p-clock. Points come in **mirror pairs** (x, y) and (x, −y).
- **Point addition** has two recipes (two different points, or doubling). All arithmetic uses the additive and multiplicative inverses from chapter 3.
- **O** is the "zero" point. A point plus its mirror is O.
- **kG** means adding G to itself k times. The multiples repeat every **n**.
- **p** is the clock for coordinates, **n** is the clock for scalars. Never mix them.
- Forward (d → Q = dG) is fast through double-and-add. Backward (Q → d) is infeasible.

### **Chapter 4 Practice**

1. Is (7, 8) on the toy curve? Check both sides.
2. What is 9G on the toy curve?
3. If Q = (11, 5), what is d?
4. What is the mirror of (11, 8)?
5. What is 8G?
6. Compute (7, 5) + (11, 8) with the formula. Which multiple of G is it?
7. What is 14G?
8. Why does a clock of 7 for the scalars matter more than the coordinates being on a clock of 13? (Think about which clock the signature numbers r and s use.)

**Answers**

1. Left: `8² = 64 → 12`. Right: `7³ + 7 = 350 → 12`. Equal, so **yes** ✔
2. 9 mod 7 = 2, so **2G = (8, 5)**
3. 4G = (11, 5), so **d = 4**
4. (11, 13 − 8) = **(11, 5)**
5. 8 mod 7 = 1, so **1G = (7, 5)**
6. `s = (8 - 5) / (11 - 7) = 3 / 4`. The inverse of 4 on clock 13 is 10, so `s = 30 → 4`. Then `x3 = 16 - 7 - 11 = -2 → 11`, and `y3 = 4 × (7 - 11) - 5 = -21 → 5`. The result is **(11, 5) = 4G**, which is correct since G + 3G = 4G ✔
7. 14 mod 7 = 0, so **O**
8. The signature numbers r and s are **scalars**, so signing and verifying work on the **n-clock**. The p-clock only covers point coordinates. Mixing the two clocks is a common source of confusion and of bugs in hand-written verifiers.