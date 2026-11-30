# ** ECDSA and Digital Signatures: **

## **Table of Contents**

**Part I — Foundations**

1. The Problem That Started Everything
2. Building Blocks of a Digital Signature
   - 2.1 Cryptographic Hashing
   - 2.2 Public-Key Cryptography (Key Pair)
3. How a Digital Signature Actually Works
4. Number Systems: What They Are and Why They Exist
5. How to Read a Hexadecimal Number
6. Modular Arithmetic: The Clock That Makes Everything Work
7. Why the Modulus Must Be Prime
8. A Better Approach: Elliptic Curve Cryptography
9. The secp256k1 Curve: Every Number Explained
10. Points on the Curve: The Geometry and the Algebra
11. Scalar Multiplication and the Double-and-Add Algorithm
12. Why You Cannot Reverse the Calculation

**Part II — ECDSA**

13. ECDSA: Signing Step by Step
14. What `r`, `s`, and `v` Actually Are
15. ECDSA: Verification Step by Step
16. Why the Verification Algebra Closes
17. The Nonce Reuse Catastrophe

**Part III — Ethereum Signature Mechanics**

18. Ethereum Signature Conventions
19. `ecrecover` and OpenZeppelin ECDSA
20. Signature Encoding and Malleability
21. EIP-191 and EIP-712
22. Replay Protection and Authorization
23. EIP-7702: Account Delegation and Its Signature Risks

**Part IV — Solidity Implementation and Security**

24. Signature Verification in Solidity
25. Foundry Tests, Fuzzing, and Boundary Cases
26. Signature Vulnerabilities Every Auditor Must Know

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

#### **How this connects to Ethereum**
Ethereum uses the **ECDSA algorithm with the secp256k1 elliptic curve** to generate and verify its account signatures.

In this system:
- The private key is a large number.
- The public key is a point on the elliptic curve, mathematically derived from the private key.
- The Ethereum address is derived from the public key.
- The signature is generated using the private key and the message digest.

We'll derive the mathematical relationship between the private key and public key when we study elliptic curve cryptography.




## **5. How a Digital Signature Actually Works**

With hashing and key pairs understood, the full signing process is straightforward.

Say Alice wants to send Bob the message: *"Transfer $500 to Bob."* She wants Bob to be able to prove she wrote it and that nothing was changed in transit.

**Alice signs the message.**

She runs the message through a hash function. The result is a short fingerprint — call it `a3f9c2...`

She then processes that fingerprint using her private key. The output is the digital signature — a blob of data only Alice could have produced, because only Alice has her private key. She attaches this signature to the message and sends both to Bob.

**Bob verifies the signature.**

Bob hashes the message himself using the same hash function. He gets `a3f9c2...`

He then processes Alice's signature using Alice's *public* key. If the signature was genuinely produced by Alice's private key, this step reveals the same fingerprint: `a3f9c2...`

Bob compares the two fingerprints. They match. This tells him two things simultaneously: Alice produced this signature (only her private key could have made something her public key successfully verifies), and the message was not changed (a changed message would produce a different hash that would not match).

If the fingerprints do not match, either Alice did not write this or the message was altered. Bob rejects it.

That is the complete mechanism. Everything that follows is an explanation of how the mathematics makes it work.

## **6. The Math Underneath: RSA**

The first widely adopted algorithm for this was **RSA**, named after its inventors Rivest, Shamir, and Adleman, who published it in 1977.

RSA is built on one observation: multiplying two large prime numbers together is trivially easy, but starting from the product and working backwards to find the original two primes is practically impossible.

A **prime number** is any number that cannot be divided evenly by anything other than 1 and itself: 2, 3, 5, 7, 11, 13, 17...

Multiply 104,729 by 15,485,863 and a computer answers in a fraction of a millisecond. Hand a computer the number 1,621,329,361,927 and ask it to find the two prime factors — it can do this for small numbers, but RSA uses primes with hundreds of digits. The product of two such primes could not be factored by every computer on Earth working together for longer than the universe has existed.

RSA builds the public key from the product of two primes. The private key contains the two original primes. Breaking RSA means factoring the public key — computationally impossible at 2048 bits or larger.

RSA is still widely used but has a problem: it requires very large keys (2048–4096 bits) to be secure. Everything that follows is about a more efficient approach.

## **7. A Better Approach: Elliptic Curve Cryptography**

RSA is secure but inefficient. In the 1980s, mathematicians discovered a different hard problem that achieves the same security with keys eight times smaller.

It is based on a type of mathematical object called an **elliptic curve** — not a curved shape like an ellipse, but a specific equation of the form:

```
y² = x³ + ax + b
```

The curve used by Bitcoin and Ethereum is called **secp256k1**, which uses a = 0 and b = 7:

```
y² = x³ + 7
```

On this curve, mathematicians defined **point addition**: given two points on the curve, draw a line through them, find where the line hits the curve a third time, reflect that point across the horizontal axis. The result is the sum of the original two points.

From point addition comes **scalar multiplication**: adding a point to itself repeatedly. Adding G to itself twice gives 2G. Three times gives 3G. And so on.

The **private key** is n — a large secret number.

The **public key** is nG — the point reached by adding G to itself n times.

Given G and nG, finding n is the **elliptic curve discrete logarithm problem**. No known algorithm can solve it efficiently at 256 bits. The same security that RSA achieves with a 2048-bit key, ECC achieves with a 256-bit key.

## **8a. Number Systems: What They Are and Why They Exist**

Before going further into the mathematics of ECC, we need to pause and talk about how numbers are written — because cryptography uses a notation that most people have never had to think about carefully.

A **number system** is an agreed-upon method for writing down quantities using a fixed set of symbols. The choice of how many symbols to use is called the **base**.

The decimal system has a base of 10. It uses ten symbols: 0 through 9. When you run out of single symbols, you move to two digits. The base determines when you run out.

The binary system has a base of 2. It uses only two symbols: 0 and 1. This is not a choice made for elegance — it reflects physical reality. An electronic circuit has two states: on or off. Binary maps perfectly onto this. Every piece of data in every computer is ultimately stored and processed as a sequence of 0s and 1s.

The hexadecimal system has a base of 16. It uses sixteen symbols: 0 through 9, then A through F for the values ten through fifteen. The reason it exists is purely practical.

**The bit: the smallest unit of information**

A single binary digit — a single 0 or 1 — is called a **bit**. The word is a contraction of binary digit. One bit represents two possible values: off (0) or on (1).

Two bits together: 4 possible values (00, 01, 10, 11). That is 2² = 4.

Four bits together: 16 possible values (0000 through 1111). That is 2⁴ = 16.

**The byte: eight bits grouped together**

Computers group bits into units of eight. A group of eight bits is called a **byte**. One byte can represent 2⁸ = 256 different values, from 0 (00000000) to 255 (11111111).

**Why hexadecimal solves the readability problem**

The number 4,294,967,295 written in binary:

```
11111111111111111111111111111111
```

Thirty-two 1s. Difficult to read. The same number in hexadecimal:

```
FFFFFFFF
```

Here is the key observation: four bits have exactly 16 possible values. The hexadecimal system has exactly 16 symbols. This means one hexadecimal digit maps perfectly onto four bits — no waste, no ambiguity.

```
Binary    Hex    Decimal
0000       0       0
0001       1       1
...
1010       A      10
1011       B      11
1100       C      12
1101       D      13
1110       E      14
1111       F      15
```

Because four bits become one hex digit, eight bits (one byte) become exactly two hex digits. This is the entire reason programmers use hexadecimal — it is a compact, human-readable shorthand for binary data that converts back to binary without any arithmetic.

**The 0x prefix**

When you see `0xFF` or `0x1A3F` in Solidity or any programming language, the `0x` at the front simply means "the number that follows is written in hexadecimal." Strip the `0x` and you have the hex digits. So `0xFF` is the hexadecimal number FF, and `0x00` is zero.

In Ethereum, every address, every hash, every private key, every function selector is written in hexadecimal with a `0x` prefix.

**Bytes32 in Solidity**

In Solidity, `bytes32` means a value occupying exactly 32 bytes. Since one byte equals two hexadecimal digits, a `bytes32` value written in hexadecimal has exactly 64 hex digits (not counting `0x`). This is why `keccak256` output is a `bytes32` — the hash function always produces exactly 32 bytes, expressed as 64 hexadecimal characters.

## **8b. How to Read a Hexadecimal Number**

This section explains how to convert a hexadecimal number into its decimal value.

**Position values in decimal**

When you write 325, each digit's value depends on its position:

```
3 × 100  +  2 × 10  +  5 × 1  =  325
```

Where do 100, 10, and 1 come from? Powers of the base:

```
10⁰ = 1
10¹ = 10
10² = 100
```

Each position is worth the base raised to a power, starting at zero on the right, increasing by one for each step left. This is the one rule that governs every number system. Only the base changes.

**Position values in hexadecimal**

In hexadecimal, the base is 16. The position values are powers of 16:

```
16⁰ = 1
16¹ = 16
16² = 256
16³ = 4096
```

**Converting FF to decimal**

Rightmost digit: F = 15. Position value: 16⁰ = 1. Contribution: 15 × 1 = 15.

Next digit left: F = 15. Position value: 16¹ = 16. Contribution: 15 × 16 = 240.

Total: 240 + 15 = **255**.

This is the maximum value of one byte — eight bits all set to 1.

**Converting 3D1 to decimal**

Rightmost digit: 1. Position value: 1. Contribution: 1 × 1 = 1.

Middle digit: D = 13. Position value: 16. Contribution: 13 × 16 = 208.

Leftmost digit: 3. Position value: 256. Contribution: 3 × 256 = 768.

Total: 768 + 208 + 1 = **977**.

This is the exact number subtracted at the end of the secp256k1 prime — the small constant that makes the whole expression prime.

**The maximum value pattern**

A number made entirely of F digits is the largest value expressible with that many hex digits:

```
FF       = 255    = 2⁸  − 1   (maximum value of one byte)
FFFF     = 65,535 = 2¹⁶ − 1
FFFFFFFF = 4,294,967,295 = 2³² − 1
```

Sixty-four F's in a row is 2²⁵⁶ − 1 — the starting point from which the secp256k1 prime is derived.

**Try it yourself in Foundry:**

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "forge-std/Test.sol";

contract HexTest is Test {
    function test_hexValues() public pure {
        // 0xFF = 255 in decimal
        assertEq(uint8(0xFF), 255);

        // 0x3D1 = 977 in decimal
        assertEq(uint16(0x3D1), 977);

        // maximum uint8 is 0xFF
        assertEq(type(uint8).max, 0xFF);

        // maximum uint32 is 0xFFFFFFFF
        assertEq(type(uint32).max, 0xFFFFFFFF);
    }
}
```

Run with `forge test -vv` and confirm that every assertion passes.

## **9. Modular Arithmetic: The Clock That Makes Everything Work**

All arithmetic in elliptic curve cryptography — every addition, multiplication, and inversion — is done in a system called **modular arithmetic**. Understanding it is non-negotiable for understanding the rest.

Think of a clock. When you count past 11, you do not go to 12 and continue upward. You wrap back to 0 and start again.

The word **modulo** describes this wrapping. "17 mod 12" means: divide 17 by 12, discard the whole part, keep only the remainder.

```
17 ÷ 12 = 1 remainder 5
So: 17 mod 12 = 5
```

More examples:

```
25 mod 12 = 1     (25 = 2 × 12  +  1)
24 mod 12 = 0     (24 = 2 × 12  +  0)
7  mod 12 = 7     (7 is smaller than 12 — no wrapping occurs)
100 mod 12 = 4    (100 = 8 × 12  +  4)
```

The number you wrap around is called the **modulus**. Notice that 7 mod 12 = 7: a number smaller than the modulus sits unchanged. Modular arithmetic never subtracts from numbers — it only wraps numbers that exceed the modulus.

**Why modular arithmetic creates a one-way street**

On a regular number line, if you know the

I have preserved the text up to the exact point where your original message ended.