# Secure data transfer
- Confidentiality: This ensures that unauthorized parties cannot read or intercept data as it travels between systems.
- Authentication: Authentication proves the identity of the users, devices, or systems participating in the transfer before any data is exchanged.
- Integrity: The property of maintaining and assuring the accuracy and completeness of the information. In other words, receiver can detect whether the message has been attacked.

## Basic Term
- Plaintext: original form of the message, denotated as $m$
- Cipher: the algorithm the sender and receiver choose to ensure secure data transfer
- Key: a string of chars, input to ciphers
- Ciphertext: Encrypted messages that get transmitted on insecure channel
- **Eavesdropper**:  The attacker secretly listens to or records unencrypted data as it travels across a network (such as plain-text HTTP traffic or unencrypted public Wi-Fi).
    * In short, read any message from Alice and Bob
    * 
- **Man in the middle**: Both victims believe they are talking directly to each other, but the attacker is secretly intercepting, relaying, and potentially altering all traffic in real time (e.g., Person A sends M, the attacker changes it to M', and sends M' to Person B).
    * In short, man in the middle can READ ADD DROP and MODIFY message between Alice and Bob

## Symmetric key cryptography
- Substitution cipher
    * Caesar Cipher: Shifts every letter forward or backward by a fixed number of positions (e.g., a shift of 3 turns 'A' into 'D').
    * Atbash Cipher: Reverses the alphabet so 'A' becomes 'Z', 'B' becomes 'Y', and so on.
- Block ciipher
    * What it is: A block cipher is a deterministic, symmetric-key cryptographic algorithm that encrypts and decrypts data in fixed-length groups of bits called blocks (typically 64 bits or 128 bits)
    * **Confusio**n makes the relationship between the encryption key and the ciphertext as complex as possible.
    * **Diffusion** spreads the influence of each plaintext bit across many ciphertext bits.
- AES

## Advanced Encryption Standard (AES)
**When to use:** It uses the same secret key for both **encryption and decryption**, it is built for speed and efficiency when handling large amounts of data.

Block cipher structure: It processes data in fixed 128-bit blocks, organized as a 4x4 matrix of bytes (16 bytes total).

### AES key size and Rounds
AES supports three key lengths. A longer key requires more processing rounds and generates more round keys. All three variants use a fixed 128-bit block size.
- AES-128: 128-bit key, 10 rounds, and 11 round keys ($K_0, K_1, \dots, K_{10}$).
- AES-192: 192-bit key, 12 rounds, and 13 round keys $K_0, K_1, \dots, K_{13}$.
- AES-256: 256-bit key, 14 rounds, and 15 round keys $K_0, K_1, \dots, K_{15}$.

**Key Expansion:** The original key is expanded into multiple 128-bit round keys, one for each round plus an additional key for the initial AddRoundKey operation.

**Note:** Each round key is 128 bits, regardless of the original key length.

Except for the final round (which skips MixColumns), each standard encryption round consists of four transformations:
1. SubBytes: A non-linear substitution step using an S-box lookup table for byte-level confusion. The AES S-box is a 16 × 16 table containing 256 values, one for each possible byte (0x00 to 0xFF).
    - A S-box lookup table is exactly the same for all bytes, rounds, keys, and standard implementations. Looks like this.![alt text](image/aes_sbox.png)
2. ShiftRows: A transposition step where the rows of the 4x4 array are cyclically shifted to the left by different offsets.
3. MixColumns: A linear mixing operation operating on each column of the state array (omitted in the last round).
4. AddRoundKey: A bitwise XOR operation between the current state and a round key derived from the main key via the key schedule. *(In class, we kinda blur or ignore this AddRoundKey)*
    - $\text{New State}[i,j] = \text{State} [i,j] \oplus \text{RoundKey} [i,j]$



![alt text](image/aes_round_steps.png)

Decryption uses the same key size and block structure, applying inverse transformations in reverse order.


## Mode of operation
Since AES only apply on the 128-bit plaintext, with the help of **mode of operation**, AES can safely process data that is larger than a single fixed-size block


**Think of each AES block below as an identical black box.** Given the same 128-bit key, every AES block performs exactly the same encryption algorithm. **In ECB and CBC, AES is applied on plaintext, but in CM it is on $\text{nonce}||\text{counter}$.**

- ECB: Electronic Codebook
    * ![alt text](image/aes_ecb.png)
$$\boxed{C_i=E_K(M_i)}$$
- CBC: Cipher Block Chaining 
    * ![alt text](image/aes_cbc.png)

$$\boxed{C_i=E_K(M_i\oplus C_{i-1}),\quad C_0=IV}$$

- CM: Counter Mode
    * ![alt text](image/aes_counter_mode.png)
    * Nonce (Number Used Once): Distinguishes different encrypted messages. Usually generated randomly using a cryptographically secure random number generator, or assigned using a unique sequential value. Commonly 96 bits 
    * Counter: Distinguishes different blocks within the same message. Initialized to a specified starting value (e.g., 0 or 1), then incremented by 1 for each block. Commonly 32 bits
    * In the lecture slide above, 1 in nounce + 1 is the counter, same as the 2 and 3 in the following.
$$\boxed{M_i=C_i\oplus E_K(\text{Nonce}\parallel i)}$$

![alt text](image/aes_ecb_image_eg.png)

## Kerckhoff's Principle
The principle holds that a cryptosystem should be secure, even if everything about the system, except the key, is public knowledge. This concept is widely embraced by cryptographers, in contrast to security through obscurity, which is not.

## Key distribution
**Motivation:** Sender and receiver is trying to use AES(a symmetric cryptography) to encrypt and decrypt data, they have to agree and share the secret key used in AES. If Alice sent it directly through network to Bob, an eavesdropper can see that key.

**When to use** a cryptographic protocol that **allows two parties** (traditionally called Alice and Bob) **to establish a shared symmetric secret key over an insecure public network** (like the internet) without ever transmitting the key itself.

How it works
![alt text](image/diffie_hellman.png)

## RSA
**When to use it:** you do not just **encrypt and decrypt** data; the very first step of the RSA cryptosystem is **generating the asymmetric key pair**.

- $m$: plaintext
- $c$: cipher text
- $e$: Public exponent
- $d$: Private exponent
- public key (e, n)
    * Encryption (e.g Alice use Bob's public key to encrypt message and sending this message to Bob)
    
$$\boxed{c=m^e \bmod n}$$

- private key (d, n)
    * Decryption (e.g Bob use his private key to decrypt message sent from Alice)
$$\boxed{m=c^d \bmod n}$$
- $n = pq$, $n$ is the multiplication of two big prime numbers
- digital signature
    * sign part (e.g Alice use her private key to sign a message)
    * verify part (e.g Bob use Alice's public key to see if Alice sign this message)
You can convince yourself, given $c=m^e \bmod n$, we can get ${m=c^d \bmod n}$.

**Why it works:** it is very easy to multiply two large prime numbers together, but it is extraordinarily difficult to factor their product back into those original primes.

## Message Authentication Code
Both **Message Authentication Codes (MACs)** and **digital signatures** provide message integrity and authenticity, but they rely on different cryptographic foundations and serve distinct use cases.
- symmetric

$$\boxed{
\operatorname{HMAC}(K,m)
= H\left((K' \oplus \mathrm{opad}) \parallel
H\left((K' \oplus \mathrm{ipad}) \parallel m\right)\right)
}$$
![alt text](image/mac_tag_verification.png)

## Digital signature
- Asymmetric (uses a private/public key pair)
- **Non-repudiation**: *(a security service that provides undeniable proof of the origin, integrity, and delivery of data)* : Only the holder of the private key could create the signature, proving origin to anyone with the public key. Common use case: Digital Contracts & E-Signatures:
![alt text](image/digital_signature.png)

## Certificate
![alt text](image/digital_certificate.png)

## TLS
TLS_ RSA_ WITH- AES_ 256_ CBC_ SHA256
- Server has a RSA-generated public and private key
- PMS is generated by client
- PRF is deterministic, so once client and server get the same PMS, MS and AESsession keys can be generated

TLS_ECDHE_RSA_WITH_ AES 128_ GCM_SHA256
- Use DH key distribution to generate same key $g^{ab}mod n$, which stands for pre-master key, then we use PRF to generate
- Forward Secrecy



