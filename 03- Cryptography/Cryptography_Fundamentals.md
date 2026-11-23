# Cryptography Fundamentals

* **Course:** Cybersecurity Fundamentals
* **Module:** Week 2 — Day 1: Cryptography

---

## 1. Introduction to Cryptography

### 1.1 What Is Cryptography?
**Cryptography** is the practice of protecting information by transforming it into a form that unauthorized people cannot easily understand. It helps protect sensitive information when it is stored, transmitted, or exchanged between systems.

For example, when someone sends confidential information through a secure website, cryptography helps prevent unauthorized people from reading that information.

### 1.2 Why Is Cryptography Important?
Cryptography supports several important security objectives:
1. **Confidentiality:** Ensures information is accessible only to authorized people.
2. **Integrity:** Helps detect whether information has been altered.
3. **Authentication:** Helps verify the identity of a communicating party or the origin of information.
4. **Non-repudiation:** Digital signature systems can provide evidence that a particular key was used to sign information.

Cryptography is an important part of protecting online banking, email communications, websites, digital transactions, and confidential organizational information.

### 1.3 Important Cryptography Terminology

| Term | Meaning |
| :--- | :--- |
| **Plaintext** | Original readable information before encryption. |
| **Ciphertext** | Information after encryption. |
| **Encryption** | The process of converting plaintext into ciphertext. |
| **Decryption** | The process of recovering plaintext from ciphertext. |
| **Cryptographic algorithm** | The mathematical method used to perform a cryptographic operation. |
| **Key** | Information used by a cryptographic algorithm to perform encryption, decryption, signing, or related operations. |

### 1.4 Basic Encryption Process
The general process is:
> `Plaintext → Encryption + Key → Ciphertext`

To recover the original information:
> `Ciphertext → Decryption + Appropriate Key → Plaintext`

* **Example:**
  * **Original message:** `"HELLO"`
  * **Encryption:** A cryptographic algorithm processes the message using a key.
  * **Result:** Encrypted ciphertext.
  * **Decryption:** The appropriate key and algorithm recover `"HELLO"`.

*The actual ciphertext depends on the algorithm, key, and other settings.*

---

## 2. Types of Encryption

Two major categories of encryption are:
1. **Symmetric encryption.**
2. **Asymmetric encryption.**

They both protect information, but they use keys differently.

---

## 3. Symmetric Encryption

### 3.1 What Is Symmetric Encryption?
**Symmetric encryption** is a type of encryption in which the same secret key is used for both encryption and decryption. The sender and recipient must both have access to the correct secret key.

### 3.2 How It Works
Suppose Alice wants to send a confidential message to Bob:
1. Alice has a readable message.
2. Alice encrypts the message using a secret key.
3. The encryption process produces ciphertext.
4. Bob receives the ciphertext.
5. Bob uses the same secret key to decrypt it.
6. Bob recovers the original message.

The basic process is:
> `Plaintext + Secret Key → Encryption → Ciphertext`
> `Ciphertext + Same Secret Key → Decryption → Plaintext`

### 3.3 The Main Challenge: Key Distribution
The major challenge with symmetric encryption is securely sharing the secret key. If an unauthorized person obtains the key, they may be able to decrypt information protected with it.

For example:
* Alice encrypts a message using a secret key.
* Bob needs that same key to decrypt the message.
* Alice must get the key to Bob through a secure process.
* If an unauthorized person obtains the key, confidentiality may be compromised.

This is known as the **key distribution problem**.

### 3.4 Advantages of Symmetric Encryption
* Generally very fast.
* Efficient for encrypting large amounts of information.
* Requires less computational work than many public-key operations.
* Widely used in modern communication systems.

### 3.5 Disadvantages of Symmetric Encryption
* The secret key must be protected.
* Sharing the key securely can be challenging.
* Multiple users may require careful key management.
* Anyone who obtains the secret key may be able to decrypt protected information.

### 3.6 Common Symmetric Encryption Algorithms

#### AES — Advanced Encryption Standard
AES is a widely used symmetric encryption algorithm. It supports three key sizes:

| AES Version | Key Size |
| :--- | :--- |
| **AES-128** | 128 bits |
| **AES-192** | 192 bits |
| **AES-256** | 256 bits |

AES is commonly used to protect information in applications, storage systems, and communication technologies.

#### DES — Data Encryption Standard
* Uses an effective key length of 56 bits.
* Considered insecure for modern security requirements.
* Should not be used to protect sensitive information.

#### 3DES — Triple DES
* Applies the DES process multiple times.
* Was introduced to improve security over ordinary DES.
* Is now deprecated for modern applications.

### 3.7 Understanding AES Modes
AES is a block cipher. A mode of operation determines how AES processes data beyond a single block. Two examples are:

#### AES-CBC — Cipher Block Chaining
* Uses an Initialization Vector (IV).
* Requires padding when plaintext does not fit the block size.
* Provides confidentiality but does not independently authenticate the ciphertext.
* Should be combined with a suitable authentication mechanism when used in applications.

#### AES-GCM — Galois/Counter Mode
* Provides encryption and authentication together.
* Helps detect unauthorized changes to encrypted information.
* Is commonly preferred for new application designs when implemented correctly.

### 3.8 Understanding the Initialization Vector (IV)
An **Initialization Vector** is an additional value used by certain encryption modes.

For **AES-CBC**:
* The IV must be 16 bytes.
* It is not the secret encryption key.
* It generally does not need to be secret.
* It should be unpredictable and fresh for each encryption under the same key.

For **AES-GCM**, a unique **nonce** is required for each encryption under the same key. Reusing a nonce with the same key can seriously compromise security.

> **Important Distinction:**
> * **Key:** Secret information used for encryption and decryption.
> * **IV/Nonce:** Additional value required by a particular encryption mode.
> * *They are not interchangeable.*

---

## 4. Asymmetric Encryption

### 4.1 What Is Asymmetric Encryption?
**Asymmetric encryption** is based on a pair of mathematically related keys:
1. **Public key.**
2. **Private key.**

The public key can be shared with other people. The private key must remain protected by its owner. Unlike symmetric encryption, asymmetric cryptography does not use the same key for both operations.

### 4.2 How Public-Key Encryption Works
Suppose Alice wants to send confidential information to Bob:
1. Bob generates a public and private key pair.
2. Bob shares his public key with Alice.
3. Alice encrypts the message using Bob's public key.
4. Alice sends the ciphertext to Bob.
5. Bob uses his private key to decrypt the ciphertext.
6. Bob recovers the original message.

The process is:
> `Plaintext + Bob's Public Key → Encryption → Ciphertext`
> `Ciphertext + Bob's Private Key → Decryption → Plaintext`

The important principle is that the recipient's private key is required to decrypt information encrypted for that recipient using the corresponding public key.

### 4.3 Digital Signatures
Asymmetric cryptography can also support **digital signatures**, which help verify:
* The authenticity of the signer.
* Whether signed information has been altered.
* Whether the signature corresponds to the signer's private key.

Suppose Alice wants Bob to verify that a message genuinely came from her:
1. Alice uses her private key to create a digital signature.
2. Alice sends the message and signature to Bob.
3. Bob uses Alice's public key to verify the signature.
4. Successful verification provides evidence that the signature corresponds to Alice's key and that the signed data has not changed.

> **Important Distinction:** Digital signatures are not simply ordinary encryption performed with a private key. They use dedicated signing and verification algorithms.

### 4.4 Advantages of Asymmetric Cryptography
* Public keys can be shared openly.
* Private keys do not need to be shared with communication partners.
* Supports digital signatures.
* Helps establish secure communication between parties who have not previously shared a secret key.

### 4.5 Disadvantages of Asymmetric Cryptography
* Generally slower than symmetric encryption for large amounts of data.
* Requires careful protection of private keys.
* Public keys must be reliably associated with their owners.
* Certificate and key-management systems can add complexity.

### 4.6 Common Asymmetric Cryptographic Technologies
* **RSA:** A public-key cryptographic algorithm used in certain encryption and digital-signature schemes.
* **ECC — Elliptic Curve Cryptography:** A family of cryptographic techniques that can support digital signatures and key agreement.
* **Diffie-Hellman:** A key-agreement method that allows two parties to establish shared secret material over a communication channel. It is not itself a method for directly encrypting ordinary messages.

### 4.7 Symmetric vs Asymmetric Encryption

| Feature | Symmetric | Asymmetric |
| :--- | :--- | :--- |
| **Keys used** | One shared secret key | Public/private key pair |
| **Encryption key** | Secret key | Recipient's public key in public-key encryption |
| **Decryption key** | Same secret key | Recipient's private key |
| **Speed** | Generally faster | Generally slower |
| **Key sharing** | Secret key must be shared securely | Public key can be shared openly |
| **Common examples** | AES | RSA, ECC-based systems |
| **Typical uses** | Encrypting large amounts of data | Key establishment, digital signatures, certain encryption tasks |

### 4.8 How HTTPS Uses Both
HTTPS does not rely exclusively on symmetric or asymmetric cryptography—modern HTTPS connections commonly combine them:
1. A browser connects to a secure website.
2. The website presents a digital certificate that helps authenticate its identity.
3. The browser validates the certificate.
4. The browser and server establish shared secret material through a secure key-agreement process.
5. They derive symmetric session keys.
6. Symmetric encryption protects the application data exchanged during the connection.

This combination allows HTTPS to benefit from public-key cryptography for authentication and key establishment, while using efficient symmetric encryption for the actual communication.

---

## 5. CyberChef Introduction

### 5.1 What Is CyberChef?
**CyberChef** is a browser-based data transformation tool developed by the UK's Government Communications Headquarters (GCHQ). It allows users to perform many operations on text and data, such as:
* Encoding and decoding.
* Encryption and decryption.
* Hashing.
* Data formatting.
* Text transformations.

* **Official website:** `https://gchq.github.io/CyberChef/`

### 5.2 Main Areas of CyberChef
CyberChef has four important working areas:
1. **Operations:** Contains the available operations, such as `From Base64`, `To Base64`, `AES Encrypt`, `AES Decrypt`, and `SHA2`.
2. **Recipe:** The area where selected operations are placed and configured.
3. **Input:** The area where you enter or paste the information you want to process.
4. **Output:** Displays the result produced by the selected operations.

### 5.3 Understanding Encoding, Encryption and Hashing
These three concepts are different:

| Concept | Purpose | Reversible? |
| :--- | :--- | :--- |
| **Encoding** | Changes data representation | Yes, with the appropriate decoding method |
| **Encryption** | Protects confidentiality | Yes, with the appropriate key |
| **Hashing** | Produces a fixed-length digest | Designed to be one-way |

* **Base64** is encoding, not encryption. It does not require a secret key and should not be used to protect confidential information.
* **SHA-256** is a hashing algorithm, not an encryption algorithm.

---

## 6. CyberChef Practical: AES Encryption and Decryption

### 6.1 Practical Objective
The objective was to understand how symmetric encryption works by using AES to encrypt a message and then decrypt the resulting ciphertext.

> **Warning:** The practical used training values only. Do not use these example values to protect real confidential information.

### 6.2 Training Configuration
* **Algorithm:** `AES-256-CBC`
* **Key:** `000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f`
* **IV:** `000102030405060708090a0b0c0d0e0f`
* **Plaintext:** `CYBERSECURITY TRAINING`

### 6.3 Understanding the Key Length
AES-256 uses a **256-bit** key. Since one byte contains 8 bits:
* `256 ÷ 8 = 32 bytes`

Each byte is represented by two hexadecimal characters:
* `32 bytes × 2 = 64 hexadecimal characters`

The AES-256 key must therefore contain **64 hexadecimal characters**.

### 6.4 Understanding the IV Length
AES has a block size of **128 bits**:
* `128 ÷ 8 = 16 bytes`

Each byte is represented by two hexadecimal characters:
* `16 bytes × 2 = 32 hexadecimal characters`

The AES-CBC IV must contain **32 hexadecimal characters**.

### 6.5 Part One: AES Encryption
1. Open CyberChef.
2. Search for the `AES Encrypt` operation and add it to the **Recipe** area.
3. Enter the training key in the **Key Hex** field.
4. Select `CBC` as the mode.
5. Enter the plaintext: `"CYBERSECURITY TRAINING"`.
6. Enter the training IV in the **IV Hex** field.
7. Select an appropriate output representation, such as `Hex`.
8. Review the **Output** area.

* **Expected observation:** CyberChef produces ciphertext rather than displaying the original readable message, demonstrating how symmetric encryption transforms plaintext into ciphertext using a secret key.

### 6.6 Part Two: AES Decryption
1. Add `AES Decrypt` to the **Recipe** area.
2. Use the same training key.
3. Select `CBC` mode.
4. Enter the ciphertext generated during encryption.
5. Enter the same IV used during encryption.
6. Select a suitable text output format.
7. Review the **Output** area.

* **Expected result:** `"CYBERSECURITY TRAINING"` — The original plaintext should be recovered when the correct algorithm, key, IV, and compatible settings are used.

### 6.7 What the Practical Demonstrated
The exercise demonstrated:
* How symmetric encryption works.
* How AES encrypts readable information.
* How ciphertext differs from plaintext.
* Why the same secret key is required for decryption.
* Why the IV must also match when decrypting AES-CBC ciphertext.
* How encryption and decryption can be performed using CyberChef.

### 6.8 Important Security Lessons
The training key and IV were examples for learning. In real applications:
* Generate cryptographic keys using a secure random-number generator.
* Never choose predictable keys.
* Protect secret keys from unauthorized access.
* Use appropriate key-management practices.
* Generate a fresh, suitable IV for AES-CBC.
* Prefer authenticated encryption, such as AES-GCM, when designing new systems.
* Do not assume that encryption alone guarantees integrity or authenticity.

---

## 7. Generating Cryptographic Keys Securely

### 7.1 Why Secure Key Generation Matters
Encryption depends on the secrecy and unpredictability of its key. If a key is predictable, an unauthorized person may be able to guess it (e.g., using a person's name, a common word, or a simple number sequence is unsafe). Cryptographic keys should be generated using a **Cryptographically Secure Pseudorandom Number Generator (CSPRNG)**.

### 7.2 What Is a CSPRNG?
A **CSPRNG** is a random-number generator designed for security-sensitive applications. It produces values that are difficult for an attacker to predict. Operating systems and programming languages provide secure random-generation facilities.

### 7.3 PHP Example
PHP provides `random_bytes()` for generating cryptographically secure random bytes:

```php
<?php
// Generate 32 random bytes (the required key length for AES-256)
$key = random_bytes(32);

// Generate 16 random bytes (the required IV length for AES-CBC)
$iv = random_bytes(16);
```

### 7.4 Key vs IV

| Feature | Key | IV |
| :--- | :--- | :--- |
| **Purpose** | Controls encryption and decryption | Initializes a particular encryption mode |
| **Must be secret?** | Yes | Generally no |
| **Must be unpredictable?** | Yes | CBC IV must be unpredictable |
| **Must be unique?** | Depends on the algorithm and mode | Must follow the mode's requirements |
| **AES-256-CBC length** | 32 bytes | 16 bytes |

> **Remember:** A key and an IV serve different purposes. Never treat them as interchangeable.

---

## 8. Key Learning Points

1. Cryptography protects information using mathematical techniques.
2. Plaintext is the original readable information.
3. Ciphertext is the result of encryption.
4. Encryption converts plaintext into ciphertext.
5. Decryption recovers plaintext using the appropriate key.
6. Symmetric encryption uses the same secret key for encryption and decryption.
7. Asymmetric cryptography uses a public/private key pair.
8. AES is a widely used symmetric encryption algorithm.
9. RSA is a public-key cryptographic algorithm.
10. Digital signatures support authenticity and integrity verification.
11. HTTPS combines asymmetric cryptographic techniques and symmetric encryption.
12. Base64 is encoding, not encryption.
13. Hashing is different from encryption.
14. AES-256 uses a 32-byte key.
15. AES-CBC uses a 16-byte IV.
16. Secret keys must be generated securely and protected.
17. AES-CBC does not provide authentication by itself.

---

## 9. Glossary

| Term | Definition |
| :--- | :--- |
| **Cryptography** | Techniques used to protect information through mathematical methods. |
| **Plaintext** | Original readable information. |
| **Ciphertext** | Encrypted information. |
| **Encryption** | Conversion of plaintext into ciphertext. |
| **Decryption** | Recovery of plaintext from ciphertext. |
| **Cryptographic key** | Information used by a cryptographic algorithm. |
| **Symmetric encryption** | Encryption that uses the same secret key for encryption and decryption. |
| **Asymmetric cryptography** | Cryptography based on a public/private key pair. |
| **Public key** | A key that can be shared openly. |
| **Private key** | A key that must be protected by its owner. |
| **AES** | Advanced Encryption Standard. |
| **RSA** | A public-key cryptographic algorithm. |
| **ECC** | Elliptic Curve Cryptography. |
| **Diffie-Hellman** | A key-agreement method. |
| **IV** | Initialization Vector. |
| **CSPRNG** | Cryptographically Secure Pseudorandom Number Generator. |
| **HTTPS** | HTTP secured using cryptographic protocols. |
| **Digital signature** | A cryptographic mechanism used to verify a signature's authenticity and integrity. |

---

## 10. Review Exercises

### Exercise 1: Explain Cryptography
In your own words, explain:
* What cryptography means.
* Why organizations use it.
* The difference between plaintext and ciphertext.

### Exercise 2: Compare Encryption Types
Explain three differences between symmetric and asymmetric encryption.

### Exercise 3: Understand AES
Answer the following:
1. What does AES stand for?
2. Is AES symmetric or asymmetric?
3. What key sizes does AES support?
4. What is the purpose of an IV in AES-CBC?
5. Why should encryption keys be generated securely?

### Exercise 4: Understand HTTPS
Explain why HTTPS uses both asymmetric cryptographic techniques and symmetric encryption.

### Exercise 5: Practical Reflection
Describe what happened when you encrypted and decrypted `"CYBERSECURITY TRAINING"` in CyberChef. Explain why the same key and IV were needed to recover the original message.

---

## 11. Knowledge Check

*Choose the correct answer for each question:*

1. **What is the primary purpose of cryptography?**
   * A. To make computers run faster.
   * B. To protect information using mathematical techniques.
   * C. To increase internet speed.
   * D. To remove computer viruses.

2. **Which statement correctly describes symmetric encryption?**
   * A. It uses a public and private key pair.
   * B. It does not require any key.
   * C. It uses the same secret key for encryption and decryption.
   * D. It cannot encrypt large amounts of data.

3. **Which key is used to decrypt information encrypted using the recipient's public key?**
   * A. The sender's public key.
   * B. The recipient's private key.
   * C. The sender's private key.
   * D. Any available public key.

4. **What is the primary purpose of a digital signature?**
   * A. To compress a file.
   * B. To make a password longer.
   * C. To hide information using Base64.
   * D. To help verify authenticity and integrity.

5. **Which statement about Base64 is correct?**
   * A. It is a symmetric encryption algorithm.
   * B. It requires a secret encryption key.
   * C. It is an encoding method, not encryption.
   * D. It is a password-hashing algorithm.

---

## 12. Completion Checklist

* [ ] Understand the meaning and purpose of cryptography.
* [ ] Understand plaintext, ciphertext, encryption, and decryption.
* [ ] Understand confidentiality, integrity, authentication, and non-repudiation.
* [ ] Understand symmetric encryption.
* [ ] Understand the key distribution problem.
* [ ] Understand AES and its supported key sizes.
* [ ] Understand AES-CBC and AES-GCM at a basic level.
* [ ] Understand asymmetric cryptography.
* [ ] Understand public and private keys.
* [ ] Understand the purpose of digital signatures.
* [ ] Understand how HTTPS combines cryptographic techniques.
* [ ] Understand the difference between encoding, encryption, and hashing.
* [ ] Complete the CyberChef AES encryption practical.
* [ ] Complete the CyberChef AES decryption practical.
* [ ] Understand secure key generation.
* [ ] Complete the review exercises.
* [ ] Complete the knowledge check.
