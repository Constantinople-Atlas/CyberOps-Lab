# Hashing Fundamentals and Applications

* **Course:** Cybersecurity Fundamentals
* **Module:** Week 2 — Day 2: Hashing

---

## 1. Introduction to Hashing

### 1.1 What Is Hashing?
**Hashing** is the process of taking input data and processing it using a mathematical algorithm to produce a fixed-length output called a **hash value** or **hash digest**.

The input can be almost any type of digital information, including:
* Passwords.
* Documents.
* Images.
* Software files.
* Text.
* Other digital data.

Regardless of the input size, a particular hashing algorithm produces an output of a defined length. For example, **SHA-256** always produces a 256-bit digest.

### 1.2 What Is a Hash Value?
A **hash value** is the output produced by a hashing algorithm.

Consider this example:
* **Input:** `"CYBERSECURITY"`
* **Algorithm:** `SHA-256`
* **Output:** A 256-bit hash digest, commonly displayed as 64 hexadecimal characters.

*The exact digest depends on the input and algorithm.*

### 1.3 Important Characteristics of Hashing

1. **One-way property:** Cryptographic hashing is designed to be computationally infeasible to reverse. You cannot normally take a SHA-256 hash and simply decrypt it to recover the original input.
2. **Fixed-length output:** A particular algorithm produces a defined digest length regardless of input size. For example, SHA-256 produces 256 bits whether the input is a short word or a large document.
3. **Deterministic:** The same input processed with the same algorithm and settings produces the same hash (e.g., `"CYBERSECURITY"` + `SHA-256` will consistently produce the same digest).
4. **Avalanche effect:** A very small change in the input should cause a substantial change in the resulting hash. For example, changing the capitalization of the final character between `"CYBERSECURITY"` and `"CYBERSECURITy"` produces a substantially different SHA-256 digest.
5. **Collision resistance:** A **collision** occurs when two different inputs produce the same hash value. Because hash outputs have a finite number of possible values, collisions are mathematically possible. Secure hashing algorithms are designed to make finding collisions computationally infeasible.

### 1.4 Applications of Hashing
Hashing is used in:
* File integrity verification.
* Password storage.
* Digital forensics.
* Malware investigation.
* Threat intelligence.
* Digital signature processes.
* Data verification.

---

## 2. How Hashing Works

### 2.1 The Basic Process
Hashing can be understood through four general stages:
1. Input data is provided.
2. The hashing algorithm processes the input.
3. Mathematical operations transform the data.
4. A fixed-length digest is produced.

The general process is:
> `Input → Hashing Algorithm → Hash Digest`

*Unlike encryption, hashing is not designed to provide a decryption process.*

### 2.2 Example
Suppose a SOC analyst receives a suspicious file:
1. The analyst calculates its `SHA-256` hash.
2. The resulting digest can be compared with a trusted database of known file hashes.
3. If the digest matches a known malicious file record, it provides an important investigative indicator.
4. The analyst can then investigate the file further.

### 2.3 Understanding the Avalanche Effect
The **avalanche effect** means that a small input change produces a substantially different hash.

* **Example:**
  * **Input 1:** `"SOC ANALYST"`
  * **Input 2:** `"SOC ANALYSTS"`

Although the inputs are very similar, their SHA-256 digests should look completely different. This characteristic is useful when checking whether files or other data have changed.

### 2.4 Understanding Hash Collisions
A **collision** occurs when two different inputs produce the same hash value:
* Input A produces digest X.
* Input B produces digest X.
* Input A and Input B are different.

That is a collision. A secure hashing algorithm should make deliberately finding such a collision extremely difficult. This is one reason older algorithms such as **MD5** and **SHA-1** are no longer recommended for security-sensitive collision-resistance applications.

---

## 3. Common Hashing Algorithms

Different hashing algorithms have different digest lengths and security properties.

### 3.1 MD5
**MD5** stands for **Message Digest Algorithm 5**.
* Produces a 128-bit digest.
* Commonly represented by 32 hexadecimal characters.
* Historically used for checksums and file identification.
* Has known practical collision weaknesses.

> **Security Note:** MD5 should not be used for security-sensitive applications that require collision resistance.

### 3.2 SHA-1
**SHA** stands for **Secure Hash Algorithm**.
* Produces a 160-bit digest.
* Commonly represented by 40 hexadecimal characters.
* Was widely used historically.
* Has practical collision weaknesses.

> **Security Note:** SHA-1 is deprecated for security-sensitive applications requiring collision resistance.

### 3.3 SHA-256
**SHA-256** belongs to the **SHA-2** family.
* Produces a 256-bit digest.
* Commonly represented by 64 hexadecimal characters.
* Widely used for file integrity verification and security applications.
* Designed to provide strong cryptographic hash security.

*SHA-256 is commonly used by SOC analysts when identifying files and verifying integrity.*

### 3.4 SHA-512
**SHA-512** also belongs to the **SHA-2** family.
* Produces a 512-bit digest.
* Commonly represented by 128 hexadecimal characters.
* Produces a longer digest than SHA-256.

### 3.5 SHA-3
**SHA-3** is another family of cryptographic hashing algorithms that uses a different internal construction from SHA-2. Available digest sizes include:
* `SHA3-224`
* `SHA3-256`
* `SHA3-384`
* `SHA3-512`

### 3.6 Password Hashing Algorithms
Ordinary general-purpose hashing algorithms are not ideal for password storage. Specialized password-hashing algorithms are designed to make password guessing more expensive using configurable computational or memory costs. Examples include:
* **Argon2id**
* **bcrypt**
* **scrypt**
* **PBKDF2**

### 3.7 Hashing Algorithm Comparison

| Algorithm | Digest Length | Common Representation | Security Status |
| :--- | :--- | :--- | :--- |
| **MD5** | 128 bits | 32 hex characters | Insecure for collision-resistant security use |
| **SHA-1** | 160 bits | 40 hex characters | Deprecated for collision-resistant security use |
| **SHA-256** | 256 bits | 64 hex characters | Suitable for general cryptographic hashing |
| **SHA-512** | 512 bits | 128 hex characters | Suitable for general cryptographic hashing |
| **SHA3-256** | 256 bits | 64 hex characters | Suitable for general cryptographic hashing |
| **Argon2id** | Configurable | Depends on encoding and parameters | Designed for password hashing |
| **bcrypt** | Configurable | Commonly encoded string | Designed for password hashing |
| **scrypt** | Configurable | Depends on implementation | Designed for password hashing |
| **PBKDF2** | Configurable | Depends on implementation | Designed for password hashing |

> **Important:** SHA-256 and SHA-512 are general-purpose cryptographic hash functions. Argon2id, bcrypt, scrypt, and PBKDF2 are designed specifically for password verification.

---

## 4. Hashing Versus Encryption

Hashing and encryption are both important cryptographic techniques, but they serve different purposes.

### 4.1 What Is Encryption?
**Encryption** transforms readable information into ciphertext using a cryptographic algorithm and a key. Its primary purpose is **confidentiality**. With the appropriate key, the original information can be recovered through decryption.

### 4.2 What Is Hashing?
**Hashing** processes input data and produces a digest. Its common uses include:
* Integrity verification.
* Password verification.
* File identification.
* Digital forensics.

Hashing is designed to be **one-way** rather than reversible.

### 4.3 Main Differences

| Feature | Hashing | Encryption |
| :--- | :--- | :--- |
| **Main purpose** | Digest generation and verification | Confidentiality |
| **Output** | Hash digest | Ciphertext |
| **Reversible?** | Designed to be one-way | Yes, with the appropriate key |
| **Uses a secret key?** | Ordinary cryptographic hashing does not | Yes |
| **Common applications** | File integrity and password verification | Protecting confidential information |

### 4.4 Can Hashing and Encryption Work Together?
Yes. A system may use encryption to protect confidential information and hashing to support integrity verification or other security functions. Digital signature systems also use hashing as part of the signing and verification process.

### 4.5 SOC Investigation Example
A SOC analyst receives a suspicious executable file. The analyst:
1. Calculates its `SHA-256` hash.
2. Compares the digest with trusted threat-intelligence records.
3. Checks whether the digest matches a known malicious file.
4. Investigates other evidence, such as endpoint alerts and system activity.
5. Documents the findings.

*The analyst is not decrypting the file—the analyst is using hashing to identify and compare it.*

---

## 5. Password Hashing and Secure Storage

### 5.1 Why Should Passwords Not Be Stored in Plaintext?
Imagine an organization stores employee passwords directly in a database. If an unauthorized person obtains access to that database, the passwords could be exposed immediately, creating serious security risks. Instead, organizations should use appropriate password-hashing algorithms.

### 5.2 How Password Hashing Works

#### Password Creation & Storage
1. A user creates a password.
2. The application generates a unique random **salt**.
3. The password and salt are processed using a suitable password-hashing algorithm.
4. The application stores the resulting password verifier and the information needed to verify it later.

#### Login Verification
1. The user enters a password.
2. The application retrieves the stored salt and hashing parameters.
3. The password-hashing process is performed again.
4. The newly calculated verifier is compared with the stored verifier.
5. If the values match, the password is accepted.

*The application does not need to decrypt the stored password because password hashing is designed to be one-way.*

### 5.3 What Is a Salt?
A **salt** is a unique random value used during password hashing. Its purpose includes:
* Making identical passwords produce different stored verifiers when different salts are used.
* Preventing attackers from relying on precomputed hash tables in the same way they could against unsalted passwords.
* Making large-scale password attacks more difficult.

*A salt does not need to be secret—it is normally stored alongside the password verifier.*

### 5.4 Why Use Different Salts?
Suppose two users choose the same password. Without unique salts, their stored password hashes may be identical when processed with the same algorithm and settings. With different salts, their stored verifiers will be different, making it harder for an attacker to identify users who share the same password simply by comparing stored values.

### 5.5 Password Hashing Algorithms
* **Argon2id:** Modern password-hashing algorithm that uses memory and computational resources to make password guessing more expensive. A strong choice for many new password-storage systems.
* **bcrypt:** Designed for password hashing with a configurable work factor that makes password verification computationally more expensive.
* **scrypt:** Designed to be memory-intensive to make large-scale password guessing more expensive.
* **PBKDF2:** Uses repeated cryptographic processing with a configurable iteration count. Remains useful in systems that require compatibility with existing standards.

### 5.6 Why Ordinary SHA-256 Is Not Enough for Password Storage
`SHA-256` is a secure general-purpose cryptographic hash function, but it is designed to be **fast**. That speed is useful for file integrity checks, but undesirable for password storage because attackers can attempt many password guesses quickly. Password-hashing algorithms intentionally introduce computational or memory costs to slow down guessing attempts.

> **Remember:**
> * **SHA-256** is useful for general-purpose cryptographic hashing.
> * **Argon2id, bcrypt, scrypt, and PBKDF2** are designed for password hashing.

---

## 6. How SOC Analysts Use Hashing

Hashing is particularly useful in security operations because analysts regularly investigate files, compare evidence, and identify suspicious software.

### 6.1 Malware Identification
A SOC analyst may calculate the `SHA-256` hash of a suspicious file and compare it against trusted threat-intelligence databases. If the digest matches a known malicious sample, it provides an important indicator for further investigation.

*However, a matching hash alone does not prove that an entire computer or organization has been compromised—additional evidence is required.*

### 6.2 File Integrity Verification
Organizations may calculate hashes of important files and store the expected values as trusted baselines. Later, analysts can calculate the hashes again and compare them:
* **Matching hashes** provide strong evidence that the file contents are unchanged.
* **Different hashes** indicate that the file contents differ from the baseline.

*Note: A different hash does not automatically mean malicious activity; the change could result from a legitimate software update or authorized modification.*

### 6.3 Digital Forensics
**Digital forensics** involves collecting, examining, and preserving digital evidence, and hashing supports forensic integrity:
1. An investigator obtains a digital evidence file.
2. The investigator calculates its `SHA-256` hash.
3. A forensic copy is created.
4. The investigator calculates the hash of the copy.
5. The two digests are compared.

*Matching hashes provide strong evidence that the contents of the original and copy are identical, supporting the integrity of the forensic process.*

### 6.4 Threat Intelligence
**Threat intelligence** contains information that helps organizations understand and identify cyber threats. Examples of **Indicators of Compromise (IoCs)** include:
* Malicious file hashes.
* Suspicious IP addresses.
* Suspicious domain names.
* Known malicious URLs.
* Other identifiable indicators of malicious activity.

*File hashes are useful IoCs, but they have limitations: if malware is modified, its hash may change. Therefore, analysts should not rely exclusively on file hashes when investigating malware.*

### 6.5 Limitations of Hashing in SOC Operations
Hashing is useful, but a hash alone cannot establish:
* Why a file exists on a device.
* Whether a user executed the file.
* What the file did.
* Whether an entire system was compromised.
* Whether a file is malicious simply because its hash is unfamiliar.

Analysts should correlate hash information with other evidence, including:
* Endpoint detection alerts.
* Security logs.
* Network activity.
* User account activity.
* File metadata.
* Threat-intelligence reports.

### 6.6 Example SOC Scenario
A fictional organization, **BluePeak Technologies**, receives an endpoint alert involving a suspicious executable. The SOC analyst:
1. Identifies the affected computer.
2. Reviews the alert information.
3. Calculates the executable's `SHA-256` hash.
4. Compares it against trusted threat-intelligence records.
5. Reviews other available endpoint and security logs.
6. Documents the findings.
7. Escalates the investigation when further analysis is required.

*The hash helps identify the file, but the analyst uses additional evidence to understand the incident.*

---

## 7. CyberChef Practical: Hashing

### 7.1 Practical Objective
The objective was to learn how to generate SHA-256 hashes and observe important hashing characteristics using **CyberChef**, demonstrating:
* Generating a hash.
* Observing the avalanche effect.
* Comparing hashes.
* Understanding deterministic output.
* Applying hashing to file integrity verification.

### 7.2 Accessing CyberChef
* **Official website:** `https://gchq.github.io/CyberChef/`

CyberChef is a browser-based tool that allows users to perform hashing and other data transformations.

### 7.3 Part One: Generate a SHA-256 Hash
* **Input:** `"CYBERSECURITY"`

#### Steps
1. Open CyberChef.
2. Search for the `SHA2` operation and add it to the **Recipe** area.
3. Set **Size** to `256` and **Rounds** to `64`.
4. Enter `"CYBERSECURITY"` into the **Input** area.
5. Review the **Output** area.

* **Expected observation:** A SHA-256 digest is generated (256 bits long, commonly represented by 64 hexadecimal characters).

### 7.4 Understanding the SHA-256 Settings

| Setting | Value |
| :--- | :--- |
| **Size** | `256` |
| **Rounds** | `64` |

SHA-256 uses 64 rounds in its compression function. These settings should not be confused with the configurable iteration counts used by password-hashing algorithms.

### 7.5 Part Two: Observe the Avalanche Effect
* **Original input:** `"CYBERSECURITY"`
* **Modified input:** `"CYBERSECURITy"` *(only the capitalization of the final character was changed)*

#### Steps
1. Generate the SHA-256 hash of the original input.
2. Change the final character to lowercase.
3. Observe the new hash and compare both outputs.

* **Expected observation:** The two hash values should look substantially different, demonstrating the **avalanche effect**.

### 7.6 Part Three: Compare Two Different Inputs
* **Input 1:** `"SOC Investigation Report - Version 1"`
* **Input 2:** `"SOC Investigation Report - Version 2"`

#### Steps
1. Generate the SHA-256 hash of Version 1 and record the digest.
2. Replace the input with Version 2, generate the second digest, and compare the results.

* **Expected observation:** The two digests should be different because the inputs are different. In a real investigation, this could indicate that a file has been modified or that a different file is being compared (though it does not automatically mean the change was malicious).

### 7.7 Part Four: Test Deterministic Output
#### Steps
1. Enter `"CYBERSECURITY"` again and generate its SHA-256 hash.
2. Compare the result with the first hash generated for the same input.

* **Expected observation:** The hash should match the original digest, demonstrating that hashing is **deterministic** (the same input, algorithm, and settings produce the same output).

### 7.8 Practical Lessons
The practical demonstrated:
* How to generate a SHA-256 hash.
* Why small changes produce different digests.
* How to compare data using hashes.
* Why identical inputs produce identical hashes.
* How SOC analysts can use hashes to support file integrity checks.

*A matching SHA-256 digest provides strong evidence that two files have identical contents, although hash collisions are theoretically possible.*

---

## 8. Key Learning Points

1. Hashing converts input data into a fixed-length digest.
2. A cryptographic hash function is designed to be one-way.
3. SHA-256 produces a 256-bit digest.
4. SHA-256 is commonly represented using 64 hexadecimal characters.
5. Hashing is deterministic.
6. The avalanche effect means a small input change produces a substantially different digest.
7. A collision occurs when two different inputs produce the same digest.
8. MD5 and SHA-1 have known collision weaknesses.
9. SHA-256, SHA-512, and SHA-3 are modern general-purpose hashing options.
10. Password storage should use a dedicated password-hashing algorithm.
11. A salt is a unique random value used during password hashing.
12. Salts do not need to be secret.
13. Ordinary SHA-256 is generally unsuitable for password storage.
14. SOC analysts use hashes to identify files and verify integrity.
15. Hash matches are useful investigative indicators, not automatic proof of compromise.
16. Hashing supports digital forensic evidence integrity.
17. CyberChef can generate SHA-256 hashes.
18. Hashing is different from encryption.

---

## 9. Glossary

| Term | Definition |
| :--- | :--- |
| **Hashing** | Processing data with a mathematical algorithm to produce a digest. |
| **Hash value** | The output produced by a hashing algorithm. |
| **Hash digest** | Another name for a hash value. |
| **SHA-256** | A SHA-2 hashing algorithm that produces a 256-bit digest. |
| **SHA-512** | A SHA-2 hashing algorithm that produces a 512-bit digest. |
| **MD5** | An older hashing algorithm with known collision weaknesses. |
| **SHA-1** | An older hashing algorithm with practical collision weaknesses. |
| **Collision** | When two different inputs produce the same hash value. |
| **Avalanche effect** | A small input change causes a substantial output change. |
| **Salt** | A unique random value used during password hashing. |
| **Argon2id** | A modern password-hashing algorithm. |
| **bcrypt** | A password-hashing algorithm with a configurable work factor. |
| **scrypt** | A memory-intensive password-hashing algorithm. |
| **PBKDF2** | A password-based key derivation function using repeated processing. |
| **Integrity** | Assurance that information has not been improperly altered. |
| **IoC** | Indicator of Compromise; information that may indicate malicious activity. |
| **Digital forensics** | The collection, examination, and preservation of digital evidence. |
| **Deterministic** | Producing the same output for the same input and settings. |

---

## 10. Review Exercises

### Exercise 1: Explain Hashing
Explain:
* What hashing means.
* What a hash digest is.
* Why hashing is described as one-way.

### Exercise 2: Hashing Characteristics
Explain the following:
1. Fixed-length output.
2. Deterministic output.
3. Avalanche effect.
4. Collision resistance.

### Exercise 3: Algorithm Identification
Answer the following:
1. Which algorithm produces a 256-bit digest?
2. Which algorithm has known practical collision weaknesses: MD5 or SHA-256?
3. Name two algorithms designed for password hashing.
4. Why is ordinary SHA-256 generally unsuitable for password storage?

### Exercise 4: Password Security
Explain:
* Why passwords should not be stored in plaintext.
* What a salt is.
* Why different users should have unique salts.
* Why a salt does not need to be secret.

### Exercise 5: SOC Applications
A SOC analyst receives a suspicious executable. Explain how the analyst could use `SHA-256` to investigate the file, and explain why a matching hash alone does not prove that the computer has been compromised.

---

## 11. Knowledge Check

*Choose the correct answer for each question:*

1. **What is the primary output of a hashing algorithm?**
   * A. Plaintext.
   * B. Ciphertext.
   * C. Hash digest.
   * D. Encryption key.

2. **Which characteristic means the same input produces the same hash when the same algorithm and settings are used?**
   * A. Deterministic output.
   * B. Encryption.
   * C. Decryption.
   * D. Key distribution.

3. **Which algorithm is designed specifically for password hashing?**
   * A. MD5.
   * B. SHA-256.
   * C. AES.
   * D. Argon2id.

4. **What is the purpose of a salt in password hashing?**
   * A. To decrypt stored passwords.
   * B. To help prevent identical passwords from producing identical stored verifiers.
   * C. To make a password visible to administrators.
   * D. To replace the password-hashing algorithm.

5. **A SOC analyst calculates the SHA-256 hash of a suspicious file and finds a match in a trusted database of known malicious files. What does this indicate?**
   * A. The file should be investigated as a known malicious sample.
   * B. The entire computer is automatically confirmed compromised.
   * C. The file has been decrypted.
   * D. The computer no longer needs further investigation.

---

## 12. Completion Checklist

* [ ] Understand the meaning of hashing.
* [ ] Understand hash values and digests.
* [ ] Understand the one-way property of cryptographic hashing.
* [ ] Understand fixed-length output.
* [ ] Understand deterministic output.
* [ ] Understand the avalanche effect.
* [ ] Understand hash collisions.
* [ ] Identify common hashing algorithms.
* [ ] Understand the differences between MD5, SHA-1, SHA-256, SHA-512, and SHA-3.
* [ ] Understand password-hashing algorithms.
* [ ] Understand hashing versus encryption.
* [ ] Understand password storage and salts.
* [ ] Understand how SOC analysts use hashing.
* [ ] Understand file integrity verification.
* [ ] Understand hashing in digital forensics.
* [ ] Complete the CyberChef SHA-256 practical.
* [ ] Complete the review exercises.
* [ ] Complete the knowledge check.
