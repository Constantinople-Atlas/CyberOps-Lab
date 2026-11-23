# Classical Encryption: Caesar Cipher

* **Course:** Cybersecurity Fundamentals
* **Module:** Supplementary Cryptography Lesson

---

## 1. Introduction to Classical Encryption

### 1.1 What Is Classical Encryption?
**Classical encryption** refers to older methods developed to protect messages before modern computer-based cryptography. These methods often used simple techniques to change letters or symbols in a message. One well-known example is the **Caesar Cipher**.

Although these methods are not suitable for protecting modern sensitive information, studying them helps explain the basic principles behind encryption.

### 1.2 What Is the Caesar Cipher?
The **Caesar Cipher** is a historical **substitution cipher**. It works by shifting each letter of the alphabet a fixed number of positions. The number of positions shifted is called the **shift value** or **key**.

For example, with a shift value of `3`:
* `A` becomes `D`
* `B` becomes `E`
* `C` becomes `F`
* `D` becomes `G`

The same process is applied throughout the message.

---

## 2. How Caesar Cipher Encryption Works

### 2.1 Understanding the Shift
The English alphabet contains 26 letters. The Caesar Cipher moves each letter forward by a chosen number of positions.

For a shift of `3`:

| Original Letter | Encrypted Letter | Original Letter | Encrypted Letter |
| :---: | :---: | :---: | :---: |
| A | D | N | Q |
| B | E | O | R |
| C | F | P | S |
| D | G | Q | T |
| E | H | R | U |
| F | I | S | V |
| G | J | T | W |
| H | K | U | X |
| I | L | V | Y |
| J | M | W | Z |
| K | N | X | A |
| L | O | Y | B |
| M | P | Z | C |

Notice that after reaching `Z`, the alphabet starts again at `A`. This is called **wrap-around**.

### 2.2 Encryption Example
* **Original message:** `"HELLO"`
* **Shift value:** `3`

Encrypting each letter:
* `H` becomes `K`
* `E` becomes `H`
* `L` becomes `O`
* `L` becomes `O`
* `O` becomes `R`

* **Encrypted message:** `"KHOOR"`

> `HELLO` → `KHOOR` *(The shift value of `3` is the key used in this example.)*

### 2.3 Another Example
* **Original message:** `"CAT"`
* **Shift value:** `2`

Letter changes:
* `C` becomes `E`
* `A` becomes `C`
* `T` becomes `V`

* **Encrypted message:** `"ECV"`

> `CAT` → `ECV`

---

## 3. How Caesar Cipher Decryption Works

Decryption reverses the encryption process. Instead of shifting letters forward, the receiver shifts them backward by the same number of positions.

### 3.1 Decryption Example
* **Encrypted message:** `"KHOOR"`
* **Shift value:** `3`

Reverse the shifts:
* `K` becomes `H`
* `H` becomes `E`
* `O` becomes `L`
* `O` becomes `L`
* `R` becomes `O`

* **Recovered message:** `"HELLO"`

> `KHOOR` → `HELLO`

### 3.2 Encryption Versus Decryption

| Feature | Encryption | Decryption |
| :--- | :--- | :--- |
| **Direction** | Forward shift | Backward shift |
| **Purpose** | Hide the original message | Recover the original message |
| **Key** | Shift value | Same shift value |
| **Example** | `HELLO` → `KHOOR` | `KHOOR` → `HELLO` |

*The same key is used for both operations, but the direction of the shift changes.*

---

## 4. Understanding Wrap-Around

The alphabet has a limited number of letters, so the Caesar Cipher must account for what happens when a shift goes beyond `Z`.

For a shift of `3`:
* `X` becomes `A`
* `Y` becomes `B`
* `Z` becomes `C`

The process starts again from the beginning of the alphabet. This is known as **wrap-around**, and it is an important part of how the cipher works.

---

## 5. Why the Caesar Cipher Is Insecure

The Caesar Cipher is useful for learning basic encryption concepts, but it is not secure enough for modern communication.

### 5.1 Very Few Possible Keys
There are only **25 meaningful non-zero shifts** for the English alphabet. An attacker can test each possible shift until a readable message appears—a method called **brute-force analysis**.

### 5.2 Frequency Analysis
Natural languages have patterns; for example, certain letters appear more frequently than others in English. An attacker can examine the frequency of letters in an encrypted message and use those patterns to make educated guesses about the original message. This is called **frequency analysis**.

### 5.3 Predictable Substitution
The Caesar Cipher always replaces a particular letter with the same shifted letter when the same key is used (e.g., with a shift of `3`, every `A` becomes `D`). This predictable relationship makes the cipher vulnerable to analysis.

### 5.4 No Modern Security Protection
The Caesar Cipher does not provide the level of security required to protect:
* Banking information.
* Passwords.
* Business communications.
* Personal information.
* Confidential organizational data.

Modern cryptographic systems use much stronger mathematical techniques and key-management practices.

---

## 6. Caesar Cipher and Modern Cryptography

Studying the Caesar Cipher helps introduce several important concepts:

| Caesar Cipher Concept | Modern Cryptography Connection |
| :--- | :--- |
| **Original message** | Plaintext |
| **Shifted message** | Ciphertext |
| **Shift value** | Key |
| **Forward shifting** | Encryption |
| **Backward shifting** | Decryption |
| **Reversing the shift** | Recovering plaintext with the appropriate key |

The Caesar Cipher demonstrates the basic relationship between plaintext, ciphertext, encryption, decryption, and keys. However, modern cryptography is considerably more sophisticated—for example, **AES** uses a complex mathematical design and much larger key spaces than the Caesar Cipher.

---

## 7. Key Learning Points

1. The Caesar Cipher is a historical substitution cipher.
2. It encrypts messages by shifting letters through the alphabet.
3. The shift value is the key.
4. Encryption shifts letters forward.
5. Decryption shifts letters backward.
6. Wrap-around occurs when a shift moves beyond `Z`.
7. With a shift of `3`, `HELLO` becomes `KHOOR`.
8. With a shift of `2`, `CAT` becomes `ECV`.
9. The Caesar Cipher has only 25 meaningful non-zero shifts.
10. Brute-force analysis can test all possible shifts.
11. Frequency analysis can exploit predictable letter patterns.
12. The Caesar Cipher is not suitable for modern security applications.

---

## 8. Glossary

| Term | Definition |
| :--- | :--- |
| **Classical encryption** | Older methods of transforming messages to conceal their meaning. |
| **Caesar Cipher** | A substitution cipher that shifts letters by a fixed number of positions. |
| **Substitution cipher** | A cipher that replaces one symbol or character with another. |
| **Plaintext** | The original readable message. |
| **Ciphertext** | The encrypted message. |
| **Key** | The value controlling the encryption or decryption process. |
| **Shift value** | The number of alphabet positions by which letters are moved. |
| **Encryption** | Converting plaintext into ciphertext. |
| **Decryption** | Recovering plaintext from ciphertext. |
| **Wrap-around** | Returning to the beginning of the alphabet after reaching Z. |
| **Brute-force analysis** | Testing possible keys until a useful result is found. |
| **Frequency analysis** | Studying the frequency of symbols to identify patterns in encrypted information. |

---

## 9. Review Exercises

### Exercise 1: Explain the Caesar Cipher
Explain:
* What the Caesar Cipher is.
* What the shift value represents.
* How encryption differs from decryption.

### Exercise 2: Perform Encryption
Encrypt the following message using a shift value of `3`:
> `"DOG"`

Show how each letter changes.

### Exercise 3: Perform Decryption
Decrypt the following message using a shift value of `2`:
> `"ECV"`

Show how each letter changes.

### Exercise 4: Understand Security Weaknesses
Explain two reasons why the Caesar Cipher is insecure.

### Exercise 5: Compare Classical and Modern Encryption
Explain one important difference between the Caesar Cipher and AES.

---

## 10. Knowledge Check

*Choose the correct answer for each question:*

1. **What type of cipher is the Caesar Cipher?**
   * A. Hashing algorithm.
   * B. Substitution cipher.
   * C. Asymmetric encryption algorithm.
   * D. Password-hashing algorithm.

2. **With a shift value of 3, what does A become?**
   * A. B.
   * B. C.
   * C. D.
   * D. E.

3. **What is the result of encrypting CAT using a shift value of 2?**
   * A. DBU.
   * B. ECV.
   * C. FCW.
   * D. BZS.

4. **How is a Caesar Cipher message decrypted?**
   * A. Shift the letters forward using a different key.
   * B. Apply SHA-256 to the ciphertext.
   * C. Convert the message to Base64.
   * D. Shift the letters backward using the same shift value.

5. **Why is the Caesar Cipher insecure?**
   * A. It requires too many keys.
   * B. It cannot encrypt letters.
   * C. It has very few possible shifts and predictable patterns.
   * D. It uses a public and private key pair.

---

## 11. Completion Checklist

* [ ] Understand classical encryption.
* [ ] Understand the Caesar Cipher.
* [ ] Understand substitution ciphers.
* [ ] Understand the shift value as a key.
* [ ] Understand how encryption works.
* [ ] Understand how decryption works.
* [ ] Understand wrap-around.
* [ ] Perform a Caesar Cipher encryption example.
* [ ] Perform a Caesar Cipher decryption example.
* [ ] Understand brute-force analysis.
* [ ] Understand frequency analysis.
* [ ] Understand why the Caesar Cipher is insecure.
* [ ] Compare classical encryption with modern encryption.
* [ ] Complete the review exercises.
* [ ] Complete the knowledge check.
