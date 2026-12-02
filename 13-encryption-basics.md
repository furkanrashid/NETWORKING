1. Introduction to Encryption
Encryption is the process of converting readable information (Plaintext) into an unreadable format (Ciphertext) to protect it from unauthorized access.
- Plaintext: Original readable message.
- Ciphertext: Encrypted, unreadable message.
- Encryption: Converting plaintext into ciphertext.
- Decryption: Converting ciphertext back into plaintext.
- Key: A secret value used to encrypt or decrypt information.
Example:

Plaintext: HELLO

After encryption: KHOOR

After decryption: HELLO
2. Traditional Encryption – Caesar Cipher
The Caesar Cipher is one of the oldest encryption techniques, historically associated with Julius Caesar.

It uses a simple letter-shifting method in which each letter is replaced by another letter a fixed number of positions ahead in the alphabet.

Example:

Using a shift of 3:
Plaintext	Ciphertext
A	D
B	E
C	F
H	K
E	H
Therefore:
- Original message: HELLO
- Encrypted message: KHOOR
Formula:
\[
E(x)=(x+3)\mod 26
\]
Drawbacks:
- Very easy to break.
- Only 25 possible shift keys.
- Vulnerable to brute-force attacks.
- Not suitable for modern security.
3. Modern Encryption Techniques
Modern encryption is mainly divided into two types:
1. Symmetric Encryption
2. Asymmetric Encryption
A. Symmetric Encryption
Symmetric encryption uses the same secret key for both encryption and decryption.
medium.com
Main Points:
- Uses one common secret key.
- Both sender and receiver must possess the same key.
- Very fast and suitable for large amounts of data.
- Key sharing must be secure.
- Examples: AES, DES, 3DES, Blowfish and ChaCha20.
Example: If Alice encrypts a message using a secret key, Bob must use the same key to decrypt it.
B. Asymmetric Encryption
Asymmetric encryption uses two different but mathematically related keys:
1. Public Key
2. Private Key
a-trust.at
Main Points:
- Uses two different keys.
- Public key can be shared with everyone.
- Private key must remain secret.
- Supports encryption, digital signatures and secure key exchange.
- Generally slower than symmetric encryption.
- Examples: RSA and ECC-based cryptography.
Difference Between Symmetric and Asymmetric Encryption
Symmetric	Asymmetric
One secret key	Two keys
Faster	Generally slower
Same key encrypts and decrypts	Uses related public/private keys
Key distribution is difficult	Public key can be shared
Suitable for large data	Suitable for key exchange and signatures
Example: AES	Example: RSA, ECC
4. Public Key and Private Key
Public Key:
- A cryptographic key that can be shared publicly.
- Used to encrypt data in public-key encryption systems or verify digital signatures.
Private Key:
- A secret cryptographic key.
- Used to decrypt data encrypted for its owner or create digital signatures.
Example: If Alice wants to send a secure message to Bob, she encrypts it using Bob's public key. Bob decrypts it using his private key.
5. Modern Encryption Algorithms
Algorithm	Type	Brief Description
DES	Symmetric	Older encryption algorithm with a 56-bit key; insecure today.
3DES	Symmetric	Applies DES three times; now deprecated.
AES	Symmetric	Advanced Encryption Standard; widely used and highly secure.
Blowfish	Symmetric	Uses variable-length keys; older alternative.
Twofish	Symmetric	A secure block cipher and successor candidate to Blowfish.
ChaCha20	Symmetric	Fast stream cipher used in modern communication.
RSA	Asymmetric	Uses public and private keys based on integer factorization.
ECC	Asymmetric	Uses elliptic curve mathematics for public-key cryptography.
Important for exams
 AES is one of the most widely used modern symmetric encryption algorithms.
6. RSA (Rivest–Shamir–Adleman)
RSA is an asymmetric cryptographic algorithm developed in 1977 by Ron Rivest, Adi Shamir and Leonard Adleman.

It uses two keys: Public Key and Private Key.

Working:
1. Two large prime numbers are selected.
2. A public key is generated using mathematical calculations.
3. A private key is generated and kept secret.
4. Data encrypted with the public key can be decrypted using the corresponding private key.
Main Points:
- Based on the difficulty of factoring large numbers.
- Used for encryption, digital signatures and key transport.
- Commonly uses 2048-bit or larger keys.
- RSA is not a Diffie-Hellman-style key agreement protocol.
Example: RSA can securely transport a randomly generated AES key.
7. Diffie-Hellman Key Exchange (DH)
Diffie-Hellman is a cryptographic technique developed in 1976 by Whitfield Diffie and Martin Hellman.

It allows two people to generate a common secret key over an insecure network without directly sharing the secret key.
leducphong.medium.com
Working:
1. Alice and Bob agree on public mathematical values.
2. Alice generates a private value.
3. Bob generates a private value.
4. They exchange their public values.
5. Both independently calculate the same shared secret.
Main Points:
- Does not directly transmit the secret key.
- Uses modular exponentiation.
- Based on the difficulty of the Discrete Logarithm Problem.
- Used in secure communication protocols.
- Basic DH does not provide authentication by itself and can be vulnerable to man-in-the-middle attacks.
A. Modular Exponentiation Technique
Modular exponentiation is a mathematical technique used in traditional Diffie-Hellman key exchange.

It calculates large powers while taking the remainder after division by a fixed number.

Formula:
\[
A=g^a \mod p
\]
Where:
- \(g\) = Public generator.
- \(a\) = Alice's private key.
- \(p\) = Public prime number.
- \(A\) = Alice's public value.
Similarly, Bob calculates his public value.

Both calculate:
\[
S=B^a\mod p=A^b\mod p
\]
The result is the same shared secret.
8. Elliptic Curve Cryptography (ECC)
ECC stands for Elliptic Curve Cryptography. It is a modern public-key cryptographic technique based on the mathematics of elliptic curves.

It provides strong security using comparatively smaller keys than traditional RSA.
cryptobook.nakov.com
Main Points:
- Uses elliptic curve mathematics.
- Provides strong security with smaller keys.
- Requires less storage and computational resources than comparable RSA security.
- Used in digital signatures and key exchange.
- Examples: ECDSA and ECDH.
Elliptic Curve Diffie-Hellman (ECDH)
ECDH is an elliptic curve-based version of Diffie-Hellman key exchange.

It allows two users to generate a common secret using elliptic curve mathematics.

Working:
1. Alice and Bob select an agreed elliptic curve.
2. Both generate private keys.
3. Both calculate their public keys.
4. They exchange public keys.
5. Both calculate the same shared secret using their private key and the other person's public key.
Main Advantage: It provides strong security with smaller key sizes and efficient computation.
9. Famous Modern Elliptic Curves
There are several famous elliptic curves used in modern cryptography.
1. NIST P-256 (secp256r1)
- A widely used 256-bit elliptic curve.
- Used in TLS, HTTPS, digital certificates and secure communication.
- Supported by many operating systems and security devices.
- Standardized by NIST.
2. Curve25519
- Designed by Daniel J. Bernstein.
- Known for speed and security.
- Commonly used for key exchange through X25519.
- Used in modern secure communication, including Signal and WireGuard.
3. SECP256k1
- A 256-bit elliptic curve.
- Famous for its use in Bitcoin.
- Used for generating and verifying Bitcoin digital signatures through ECDSA and Schnorr signatures.
- Also used in other blockchain systems.
Comparison of Famous Curves
Curve	Main Usage
NIST P-256	HTTPS, TLS, digital certificates
Curve25519	Secure key exchange, Signal, WireGuard
SECP256k1	Bitcoin and blockchain
Remember: Curve25519 is commonly used for key exchange (X25519), whereas Ed25519 is used for digital signatures. They are related but serve different purposes.
10. Shor's Algorithm – Quantum Computing Threat
Shor's Algorithm was developed by mathematician Peter Shor in 1994.

It is a quantum computing algorithm that can theoretically break widely used public-key cryptographic systems.

Main Points:
- Runs on a sufficiently powerful quantum computer.
- Can solve integer factorization problems efficiently.
- Can solve discrete logarithm problems efficiently.
- Therefore, it threatens RSA, traditional Diffie-Hellman and ECC/ECDH.
- It is not currently practical to break modern cryptographic keys using existing quantum computers.
Why is it dangerous?

Traditional computers would require an enormous amount of time to solve certain mathematical problems, whereas a sufficiently powerful fault-tolerant quantum computer could solve them much faster.
11. Post-Quantum Cryptography (PQC)
Post-Quantum Cryptography refers to new cryptographic algorithms designed to remain secure against attacks from both traditional and quantum computers.

These algorithms are designed to replace vulnerable public-key cryptographic systems such as RSA and ECC.
Important Post-Quantum Algorithms
Algorithm	Purpose
ML-KEM (Kyber)	Secure key encapsulation and establishment
ML-DSA (Dilithium)	Digital signatures
SLH-DSA (SPHINCS+)	Hash-based digital signatures
FN-DSA (Falcon)	Digital signatures
Main Points:
- Designed to resist quantum attacks.
- Based on mathematical problems believed to be difficult for quantum computers.
- NIST has standardized important post-quantum algorithms.
- Helps prepare future internet security against quantum computing threats.
12. Quick Revision – Important Points
Topic	Remember
Caesar Cipher	Traditional letter-shifting encryption
Symmetric Encryption	One common secret key
Asymmetric Encryption	Public and private keys
DES	Older symmetric encryption
AES	Modern symmetric encryption
RSA	Public-key cryptography
Diffie-Hellman	Shared secret key exchange
Modular Exponentiation	Mathematical basis of traditional DH
ECC	Elliptic curve-based cryptography
ECDH	Elliptic curve key exchange
P-256	Used in TLS and HTTPS
Curve25519	Used in modern secure key exchange
SECP256k1	Used in Bitcoin
Shor's Algorithm	Threatens RSA and ECC
Post-Quantum Cryptography	Designed to resist quantum attacks

Important  distinction:
- AES protects actual data using symmetric encryption.
- RSA can encrypt or transport encryption keys and create digital signatures.
- DH and ECDH establish shared secret keys.
- ECC is a family of public-key cryptographic techniques.
- PQC aims to protect cryptography against future quantum computers.