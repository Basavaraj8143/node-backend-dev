# Cryptography and Network Security – Notes (as per transcript)

> Only the transcript's content, no extras. Caption fixes: "Playface/Playfare" = **Playfair**, "file cipher" = **Feistel cipher**, "DS/dees" = **DES**, "Keraros/keros" = **Kerberos**, "S/m" = **S/MIME**, "IP sec/IPACE" = **IPsec**, "Defy Helman" = **Diffie-Hellman**, "nons" = **nonce**, "adjint" = **adjoint**.
> Marks tips from the video: read the question first; if it says "explain the algorithm", write the algorithm too (it carries about half the marks); verify numerical answers.

---

# MODULE 1

## Q1. Playfair cipher (rules + encryption/decryption)

**Playfair cipher:** the best-known multiple-letter encryption cipher. It treats **digrams (pairs of letters)** in the plaintext as single units and translates each into a ciphertext digram. It is based on a **5 × 5 matrix of letters constructed using a keyword**.

**Building the matrix**
- 5 rows × 5 columns = 25 cells, but the alphabet has 26 letters, so **J is left out (I and J share a cell)**; wherever J appears it is replaced with I.
- Write the **key first** (repeated letters written only once, e.g. "apple" → a p l e), then fill the remaining letters of the alphabet in order, skipping letters already used.

**Preparing the plaintext**
1. Split the plaintext into **pairs of two letters**.
2. **Repeated letters in a pair are not allowed:** insert a bogus letter **X** between them (e.g. *balloon* → ba **lx** lo on).
3. If a **single letter is left at the end**, add **X** (or Z) to complete the pair.

**Encryption rules**
1. **Different row and different column:** make a rectangle; each letter is replaced by the letter **in its own row, in the column of the other letter**.
2. **Same row:** replace each letter by the **next letter to its right** (wrapping around from the end of the row).
3. **Same column:** replace each letter by the **next letter below** it (wrapping around).

**Decryption** is the reverse: same row → take the letter to the **left**; same column → take the letter **above**; rectangle → same rectangle rule. Remove the extra X/Z at the end.

### Example 1: key = **monarchy**, plaintext = **cryptography**

Matrix:
```text
M O N A R
C H Y B D
E F G I K
L P Q S T
U V W X Z
```
Pairs: CR YP TO GR AP HY

| Pair | Position | Cipher |
|---|---|---|
| CR | rectangle | **DM** |
| YP | rectangle | **HQ** |
| TO | rectangle | **PR** |
| GR | rectangle | **KN** |
| AP | rectangle | **OS** |
| HY | same row → next letters | **YB** |

**Ciphertext: DM HQ PR KN OS YB.**
Decryption: DM→CR, HQ→YP, PR→TO, KN→GR, OS→AP, YB→HY (same row → previous letters) → **cryptography**.

### Example 2: key = **monarchy**, plaintext = **instruments**
Pairs: IN ST RU ME NT SZ (Z added to complete the last pair; X can also be used)

| Pair | Case | Cipher |
|---|---|---|
| IN | rectangle | **GA** |
| ST | same row (T wraps around to L) | **TL** |
| RU | rectangle | **MZ** |
| ME | same column → next below | **CL** |
| NT | rectangle | **RQ** |
| SZ | rectangle | **TX** |

**Ciphertext: GA TL MZ CL RQ TX.**
Decryption: GA→IN; CL (same column → letter **above**) → ME; ... TX→SZ. Result: *instrumentsz*; cut the extra **Z** at the end → **instruments**.

---

## Q2. Hill cipher (encryption and decryption)

**Hill cipher:** a **polygraphic substitution cipher based on linear algebra**: blocks of plaintext letters are encrypted using **matrix multiplication modulo 26**.

**Formulas:** **C = K · P mod 26**  and  **P = K⁻¹ · C mod 26**  (C = ciphertext, P = plaintext, K = key matrix).
**Letter → number:** A = 0, B = 1, … Z = 25.

**Steps (as written in the answer)**
1. **Key selection:** choose a square key matrix K of order n × n that is **invertible modulo 26** (e.g. 2 × 2 or 3 × 3). If the key is given as **letters**, convert them to numbers and arrange as a matrix (9 letters → 3 × 3, 4 letters → 2 × 2, 16 letters → 4 × 4). If the key is given as a **numeric matrix**, use it directly.
2. **Plaintext preparation:** remove spaces and punctuation, convert to uppercase.
3. If the length is not a multiple of n, **append filler letters (usually X)**.
4. Divide the plaintext into **blocks (column vectors) of size n**.
5. Convert letters to numbers.
6. Compute **C = K·P mod 26** for each block; convert the numbers back to letters.
7. **Decryption:** compute K⁻¹ mod 26; divide the ciphertext into blocks of n; compute **P = K⁻¹·C mod 26**; convert to letters.

*(Matrix multiplication: for a 3 × 3 matrix times a 3 × 1 vector, the result is 3 × 1; multiply each row of K with the column vector and add.)*

### Example 1: plaintext = **safe messages**, key = **ciphering**
- Key letters C I P H E R I N G → 2 8 15 / 7 4 17 / 8 13 6, so **K = [[2, 8, 15], [7, 4, 17], [8, 13, 6]]**.
- Plaintext vectors (3 letters each): **SAF, EME, SSA, GES**. SAF = (18, 0, 5).
- Encrypt SAF: rows give 2·18 + 8·0 + 15·5 = 111; 7·18 + 4·0 + 17·5 = 211; 8·18 + 13·0 + 6·5 = 174. Mod 26 → 7, 3, 18 → **HDS**.
- Do the same for EME, SSA, GES; combine the four results to get the ciphertext. *(Recomputed here as the audio is garbled: EME → IOE, SSA → YQO, GES → CAA, so ciphertext = **HDS IOE YQO CAA**.)*
- Marks split: encryption ≈ 5 marks, decryption ≈ 5 marks (decryption is harder).

**Decryption steps (finding K⁻¹)**
1. **K⁻¹ = d⁻¹ × adj(K) mod 26**.
2. **Determinant d** of K: for the 3 × 3 matrix above, d = 2(4·6 − 17·13) − 8(7·6 − 17·8) + 15(7·13 − 4·8) = **1243** (signs alternate +, −, +).
3. **d⁻¹** satisfies **d · d⁻¹ mod 26 = 1**; find it by **trial and error**: 1243 × 5 mod 26 = 1, so **d⁻¹ = 5**.
4. **Adjoint of K:** for each element, ignore its row and column, compute the 2 × 2 determinant, and apply the alternating sign pattern (+ − + / − + − / + − +); then take the **transpose** of that matrix.
5. Multiply the adjoint by d⁻¹ (= 5) and take **mod 26** → **K⁻¹**.
6. For each ciphertext block, compute **K⁻¹ · C mod 26** and convert the numbers to letters → SAF, EME, SSA, GES → **safe messages**.

*(Hill cipher is lengthy: attempt it only if you are good at maths and have time; otherwise choose Playfair or another question.)*

### Example 2: numeric key, plaintext = **pay more money** (very frequently repeated)
- Formulas: C = KP mod 26; P = K⁻¹C mod 26. Plaintext vectors: **PAY, MOR, EMO, NEY**; convert to numbers.
- **Encryption:** C = K·P mod 26 for each vector (K is the matrix given in the question); convert to letters and combine.
- **Decryption:** find K⁻¹ using the same method as above.
  - Compute the determinant. If it is **negative**, make it positive, take mod 26, then **subtract the result from 26**. Here the determinant is **−939**: 939 mod 26 = 3, so 26 − 3 = **23**.
  - Find d⁻¹ by trial: 23 × 17 mod 26 = 1, so **d⁻¹ = 17**.
  - Find the adjoint (ignore row/column, alternating signs; if a minus meets a minus it becomes plus), apply mod 26, take the **transpose**.
  - Multiply by d⁻¹ and take mod 26 → **K⁻¹**.
  - Decrypt each ciphertext block with K⁻¹·C mod 26 and convert to letters.

---

## Q3. Explain the Feistel cipher structure: encryption and decryption (with diagram).

- **Feistel cipher** is a **symmetric block cipher structure** used in many encryption algorithms such as **DES**.
- The plaintext block is divided into **two halves, L and R**; a **round function F** is applied repeatedly. The **same structure is used for encryption and decryption**, differing only in the **order of the round keys**.

**Encryption**
- The cipher has **n rounds**; each round: **Lᵢ = Rᵢ₋₁** and **Rᵢ = Lᵢ₋₁ XOR F(Rᵢ₋₁, Kᵢ)**.
- Diagram flow: plaintext (e.g. 64 bits) splits into L (32 bits) and R (32 bits). **R goes through function F with key K₁**, and its output is **XORed with L**; that result becomes the new R. The old R becomes the new L (it passes on unchanged). This repeats alternately with K₂ … K₁₆.
- After the **16th round the left and right halves are swapped**; the result is the **ciphertext**.

**Decryption**
- The ciphertext is divided into two parts and the **same process** is run, but the keys are used in **reverse order: K₁₆, K₁₅, … K₁**.
- After the last round the halves are swapped and the **original plaintext is recovered**.

**Design features**
- **Block size:** 64 bits is a reasonable trade-off (not too small, not too large).
- **Key size:** neither too large (slow) nor too small (easily hackable): choose in between.
- **Number of rounds:** 16 typically gives efficient, proper results.
- **Subkey generation algorithm:** a new key is produced for each round (K₁, K₂, K₃ …); this algorithm must be defined.
- **Round function F:** should not be too complex, yet cryptanalysis should be possible but not so easy that hackers can break it.
- **Fast software encryption/decryption:** otherwise it is impractical for large inputs.
- **Ease of analysis:** the algorithm should be easy to analyse, but not so easy that hackers can analyse and hack it.

---

## Q4. Explain the DES encryption algorithm with a neat diagram.

- **DES (Data Encryption Standard):** a **symmetric-key block cipher** that encrypts **64-bit blocks** using a **56-bit secret key**; it is based on the **Feistel cipher structure** and performs **16 rounds**.
- **Overall structure:** plaintext **64 bits**, effective key **56 bits**, **16 rounds**, each round uses a different **48-bit round key**.

**Steps**
1. **Initial permutation (IP):** the 64-bit plaintext is permuted using a fixed table; output is divided into **left 32 bits and right 32 bits**.
2. **16 Feistel rounds (i = 1 to 16):** **Lᵢ = Rᵢ₋₁**, **Rᵢ = Lᵢ₋₁ XOR F(Rᵢ₋₁, Kᵢ)**, where Kᵢ is the 48-bit round key and F is the DES round function.
3. **Round function F:**
   - **Expansion:** the 32-bit Rᵢ₋₁ is expanded to **48 bits**.
   - **Key mixing:** the expanded data is **XORed with the round key Kᵢ**.
   - **Substitution:** the 48-bit result is split into **eight 6-bit blocks**; each passes through an **S-box producing 4 bits** → total **32 bits**.
   - **Permutation:** the 32 bits are rearranged to increase diffusion.
4. **After the 16th round the two halves are swapped.**
5. **Final permutation** (the inverse of IP) gives the **ciphertext**.

**Key generation:** the **56-bit key** goes through a **permutation**, and from it the **48-bit round keys K₁ … K₁₆** are generated (with a permutation each time).

---

## Q5. Define cryptography and explain the symmetric cipher model.

- **Cryptography:** the science and art of securing information by transforming it into an **unreadable form** so that **only authorized parties** can access and understand it.

**Symmetric cipher model** (diagram: Plaintext → Encryption algorithm → Ciphertext → Decryption algorithm → Plaintext, with the **same secret key shared by sender and recipient**; analogy: a locked box whose key both parties hold)

- **Plaintext:** the original intelligible message/data fed into the algorithm as input.
- **Encryption algorithm:** performs various **substitutions and transformations** on the plaintext.
- **Secret key:** an input to the encryption algorithm; its value is **independent of the plaintext and the algorithm**. Different keys give different outputs; the exact substitutions/transformations depend on the key.
- **Ciphertext:** the scrambled output; depends on plaintext and secret key. For a given message **two different keys produce two different ciphertexts**. It looks like a random stream of data and is unintelligible.
- **Decryption algorithm:** essentially the encryption algorithm **run in reverse**; takes ciphertext and the same secret key and produces the plaintext.

---

## Q6. Distinguish between confusion and diffusion; block cipher and stream cipher.

| Confusion | Diffusion |
|---|---|
| **Hides the relationship between plaintext and key** | **Spreads the influence of one plaintext bit over many ciphertext bits** |
| Makes discovery of the key difficult | Hides the **statistical structure** of the plaintext |
| Achieved by **substitution** techniques | Achieved by **permutation/transposition** techniques |
| Changes symbols without spreading | Spreads plaintext redundancy |
| Example: substitution cipher | Example: permutation cipher |

| Block cipher | Stream cipher |
|---|---|
| Encrypts data in **fixed-size blocks** | Encrypts data **one bit or one byte at a time** |
| Fixed block size | Continuous data stream |
| Slower | **Faster** and efficient for real-time data |
| An error affects the **entire block** | An error affects only that byte |
| Example: **DES** | Example: **RC4** |

---

# MODULE 2

## Q7. Public key cryptosystem: principles, applications, ingredients.

**Principles (why it was invented)**
Public key cryptography was invented to solve two difficult problems of symmetric-key encryption:
1. **Key exchange problem:** communicating parties must somehow **share a secret key before** secure communication starts, and both must keep it secret. Direct key exchange is not always feasible (risk, inconvenience, cost). If the key travels with the box, the carrier can open or copy it.
2. **Trust problem:** ensuring the **integrity of received data and verifying the identity of the source** is important. In symmetric systems the receiver cannot be sure the message came from a particular sender; a carrier could replace the content and re-lock the box.

**Public key cryptosystem:** uses **two keys as a pair**, one for encryption of plaintext and one for decryption of ciphertext: a **public key** (distributed widely) and a **private key** (kept secret). A message encrypted with the public key can be decrypted **only with the corresponding private key**. Useful for **confidentiality, secure communication and authentication**.

**Applications (three categories)**
1. **Encryption/decryption:** the sender encrypts a message with the **recipient's public key**.
2. **Digital signature:** the sender **signs a message with its private key** (applied to the message or to a small block of data that is a function of the message).
3. **Key exchange:** two sides cooperate to exchange a **session key**, involving the private key of one or both parties.

Algorithms: **RSA, elliptic curve, Diffie-Hellman, DSS**.

**Ingredients (requirements)**
- **Plaintext:** readable message/data fed into the algorithm.
- **Encryption algorithm:** encrypts the plaintext.
- **Public and private keys:** a pair selected so that **if one is used for encryption, the other is used for decryption** (the same key cannot do both).
- **Ciphertext:** scrambled output; depends on plaintext and key; two different keys give two different ciphertexts.
- **Decryption algorithm:** accepts the ciphertext and the matching key and produces the original plaintext.

---

## Q8. Authentication and secrecy in public key cryptosystem (with diagram).

**Secrecy (confidentiality)** – data stays secret from source to destination.
- Bob wants to send to Alice. Bob encrypts the message with **Alice's public key (PUa)**.
- Only **Alice's private key (PRa)** can open it; others (Joy, Mike, Ted) cannot, even if they intercept it.
- Diagram: message source → encryption algorithm (public key of destination) → [cryptanalyst in the middle cannot read] → decryption algorithm (private key of destination) → destination.

**Authentication** – verifying the received message is genuine.
- Bob encrypts the message with **his own private key (PRb)**.
- Alice decrypts it using **Bob's public key**. If Bob's public key opens it, it must have been locked with **Bob's private key**, proving **Bob sent it** (it could not be Joy's key).

**Both authentication and confidentiality:** combine both: encrypt first with the **sender's private key** (authentication), then with the **receiver's public key** (secrecy); at the receiver, decrypt with the **receiver's private key** then with the **sender's public key**.

---

## Q9. RSA algorithm (with numerical examples)

**RSA** (Rivest, Shamir, Adleman): an **asymmetric (public key) cryptographic algorithm** for secure data transmission; **public key for encryption, private key for decryption**.

**Algorithm**
1. Select two large **prime numbers p and q**.
2. Compute **n = p × q**.
3. Compute **Euler's totient φ(n) = (p − 1)(q − 1)**.
4. Choose public exponent **e** such that **1 < e < φ(n)** and **gcd(e, φ(n)) = 1**.
5. Compute private exponent **d = e⁻¹ mod φ(n)**, i.e. **e·d mod φ(n) = 1** (found by trial and error).
6. **Encryption: C = Mᵉ mod n.** **Decryption: M = Cᵈ mod n.**
7. Public key = {e, n}; private key = {d, n}.

### Example 1: p = 5, q = 11, e = 3, M = 9
- n = 5 × 11 = **55**; φ(n) = 4 × 10 = **40**.
- d: 3·d mod 40 = 1 → try values; 3 × 27 = 81, 81 mod 40 = 1 → **d = 27**.
- Encryption: C = 9³ mod 55 = 729 mod 55 = **14**.
- Decryption: M = 14²⁷ mod 55 = **9** (use modular exponentiation below). Verify it equals the original M.

### Example 2: n = 33 (p = 3, q = 11), e = 7, M = 5
- n = **33**; φ(n) = 2 × 10 = **20**.
- If e is not given: choose e between 1 and 20 with gcd(e, 20) = 1 (5 fails; **7 works**, take the least).
- d: 7·d mod 20 = 1 → 7 × 3 = 21, 21 mod 20 = 1 → **d = 3**.
- C = 5⁷ mod 33 = **14**; M = 14³ mod 33 = **5**.
- **Public key = {7, 33}; private key = {3, 33}; ciphertext = 14; decrypted message = 5.**

### Modular exponentiation trick (for large powers like 14²⁷ mod 55)
- Write the exponent in **binary**, e.g. 13 = **1101**, with place values 8, 4, 2, 1 (2³, 2², 2¹, 2⁰).
- Compute the base to powers 1, 2, 4, 8 (mod n) successively.
- **Ignore the powers where the binary digit is 0**; multiply the remaining ones and take mod n.
- Example: 7¹³ mod 20: 7¹ = 7, 7² = 9, 7⁴ = 1, 7⁸ = 1; skip 7² (digit 0) → 7 × 1 × 1 mod 20 = **7**.
- Do the same for 14²⁷ mod 55 (27 in binary; skip the zero positions) → **9**.

---

## Q10. Diffie-Hellman key exchange algorithm (with numerical)

**Diffie-Hellman:** a **public key technique used to securely establish a shared secret key between two parties over an insecure channel**. Its security is based on the **difficulty of the discrete logarithm problem**.

**Algorithm**
1. Choose a **large prime q** and a **primitive root α of q** (both public).
2. Each user selects a **private key**: user A selects **X_A**, user B selects **X_B**.
3. Compute **public keys: Y_A = α^X_A mod q** and **Y_B = α^X_B mod q**.
4. Shared secret key: **K = (Y_B)^X_A mod q = (Y_A)^X_B mod q**.
   *(Be careful which private key goes with which public key; mixing them gives a wrong answer. Compute both formulas to verify; they must match.)*

**Example:** q = 71, α = 7, X_A = 5, X_B = 12
- Y_A = 7⁵ mod 71 = **51**; Y_B = 7¹² mod 71 = **4**.
- K = Y_B^X_A mod 71 = 4⁵ mod 71 = **30**; also Y_A^X_B mod 71 = **30**.
- Write A's public key, B's public key and the shared secret key (**K = 30**).

---

## Q11. Man-in-the-middle attack (and Diffie-Hellman).

- **Man-in-the-middle (MITM) attack:** an attacker **secretly intercepts, alters or relays communication between two parties who believe they are communicating directly**.
- Diagram: A and B appear connected, but a man **M** sits in the middle; messages from A go to M, M reads/modifies and forwards to B (and vice versa).

**Working**
- Two legitimate users A and B try to communicate securely; the attacker places himself between them without their knowledge, intercepting messages in both directions; he may **read, modify, and forward altered data**.

**MITM on Diffie-Hellman**
- The attacker **substitutes the public keys** with his own **Y_M**. A and B unknowingly establish shared keys **with the attacker**; the attacker can decrypt, read and re-encrypt all messages.

**Step by step (participants: user A, user B, attacker M)**
1. A and B agree on public values **q and α**.
2. A sends public key **Y_A** to B; **M intercepts** it and sends **his own Y_M** to B.
3. B sends public key **Y_B** to A; **M intercepts** it and sends **Y_M** to A.
4. A computes a shared key **with M**; B computes a shared key **with M**; M now holds **two shared keys** (one with A, one with B).
5. A believes the key is shared with B and B believes it is shared with A, but **M can decrypt A's messages, read/modify them, re-encrypt for B**, and likewise in the other direction.

---

# MODULE 3

## Q12. Public key authority and public key certificates for distribution of public keys.

**Public key authority**
- Stronger security by providing **tighter control over distribution of public keys from the directory**. Users must **know the authority's public key** and interact with the directory **in real time** to securely obtain any desired public key. **Seven messages** are required.
- Diagram/steps (A wants B's public key):
  1. A requests the public key of B (with timestamp T1).
  2. The authority replies with a message **encrypted with the authority's private key** containing **B's public key, the original request, and the timestamp** (the request echo and time stamp let A verify that this is the answer to its own current request and not an old one). A decrypts it with the authority's public key.
  3. A sends B a message **encrypted with B's public key** containing **ID_A and a nonce N1** (nonce = unique transaction identifier).
  4. B requests A's public key from the authority (timestamp T2).
  5. The authority replies (encrypted with its private key) with A's public key, the request and timestamp.
  6. B sends A a message encrypted with **A's public key** containing **N1 and N2** (N1 confirms the message from A arrived; N2 identifies B's own nonce).
  7. A replies with **N2**, encrypted with B's public key, confirming it received it.
- Result: A and B both securely hold each other's public keys.

**Public key certificates**
- With the authority, a user must appeal to it for the public key of **every other user** it wants to contact, and the exchange is **vulnerable to tampering**.
- **Public key certificates** exchange keys **without contacting a public key authority**. A certificate **binds an identity to a public key**, with all its content **signed by a trusted certificate authority (CA)**. Anyone who knows the CA's public key can verify it; everyone has the CA's public key. A participant can convey its key to another by transmitting its certificate.
- Diagram: A gets its certificate from the CA (A sends its public key to the CA; the CA returns, **signed with its private key**: timestamp T, ID_A and A's public key = certificate of A); likewise B; A and B **exchange certificates**.
- **Requirements of the scheme:**
  1. Any participant can read a certificate to determine the **name and public key of the owner**.
  2. Any participant can **verify** the certificate originated from the CA and is not counterfeit.
  3. **Only the CA can create and update certificates.**
  4. Any participant can verify the **currency** of the certificate.
- The universally accepted certificate format is **X.509**.

---

## Q13. Four general categories of schemes for distribution of public keys.

1. **Public announcement:** each user broadcasts their public key to everyone; **not secure** (hackers can also use/forge it).
2. **Publicly available directory:** a directory of public keys accessible by everyone; **not secure** as hackers can access it too.
3. **Public key authority:** (explained in Q12, summarised).
4. **Public key certificates:** (explained in Q12, summarised).

*(If only two are asked, explain those in detail; if all four, explain more briefly.)*

---

## Q14. Secret key distribution with confidentiality and authentication / symmetric key distribution using asymmetric encryption.

**Why it is needed (simple secret key distribution)**
- Once public keys are distributed, public-key encryption can distribute **secret keys for conventional encryption**.
- **Basic method:** A generates a public/private key pair and sends B a message with **A's public key and an identifier of A (ID_A)**. B generates a **secret key Ks** and transmits it to A (encrypted with A's public key).
- **Weakness:** a third party can intercept and replay or substitute messages, i.e. a **man-in-the-middle attack**; the receiver may end up talking to a hacker.

**Secret key distribution with confidentiality and authentication**
1. A (the initiator) sends B a message **encrypted with B's public key** containing **nonce N1 and ID_A**.
2. B replies to A, **encrypted with A's public key**, with **N1 and its own nonce N2**: this proves the reply came from B.
3. A returns **N2** (encrypted with B's public key), assuring B that the party is A.
4. Only after this exchange does A send the actual **secret key Ks** to B (encrypted), providing confidentiality and authentication.

**Hybrid scheme (optional):** uses a **key distribution center (KDC)** (similar to the public key authority) to request keys.

---

## Q15. Use of control vector for controlling key usage (encryption and decryption).

- Keys are given to everyone, but someone using a key **more than required** may be a hacker/spy, so **key usage must be controlled**.
- A **control vector** defines a **set of bits that specify the permitted operations for a key**: which **algorithm** may be used, **allowed operations** (encrypt/decrypt), **key usage constraints** (how much), **mode of operation**.

**Encryption**
1. The **control vector is processed by a hash function**.
2. The **hash output is XORed with the master key** to produce a derived key.
3. The **session key is encrypted using the derived key**.
4. The output is the **encrypted session key bound to the control vector**.

**Decryption:** the reverse process; it succeeds **only if the correct control vector is used**.
Diagram: control vector → hash; hash XOR master key → encryption function with session key → encrypted session key.

---

## Q16. X.509 certificate format.

**Format (fields in order):** Version · Certificate serial number · Signature algorithm identifier (algorithm + parameters) · Issuer name · Period of validity (not before / not after) · Subject name · Subject's public key information · Issuer unique identifier · Subject unique identifier · Extensions · Signature (covers all other fields).

- **Version:** which version of the format (v3 added extensions).
- **Serial number:** unique integer within the issuing CA, unambiguously identifying the certificate.
- **Signature algorithm identifier:** the algorithm used to sign the certificate.
- **Issuer name:** the CA that issued and signed it.
- **Period of validity:** first and last dates for which it is valid.
- **Subject name:** the user to whom the certificate refers.
- **Subject public key info:** the subject's public key and algorithm.
- **Issuer/subject unique identifiers:** optional fields for reuse of names.
- **Extensions:** one or more extension fields (added in version 3).
- **Signature:** covers all the other fields.

**Notation:** Y<<X>> = certificate of user X issued by CA Y; Y{I} = signing of I by Y (I with an encrypted hash code appended). CA<<A>> = {V, SN, AI, CA, UCA, A, UA, Ap, T^A} where V = version, SN = serial number, AI = algorithm identifier, CA = certificate authority, UCA = unique identifier of CA, A = user name, UA = optional unique identifier of user A, Ap = public key of A, T^A = period of validity.

**Forward and reverse certificates:** **forward certificates** = certificates of X generated by other CAs; **reverse certificates** = certificates generated by X that are certificates of other CAs.

**Certificate revocation:** a certificate can be revoked **before its expiry** because: the user's private key is assumed **compromised**; the user is **no longer certified** by the CA; the **subject name changed**; the certificate was **superseded**; it was **not issued in conformance with CA policies**; or the CA's own certificate is compromised. The **certificate revocation list (CRL)** holds issuer name, update date, next update, etc.

---

## Q17. PKIX architecture model.

**PKIX (Public Key Infrastructure X.509):** the infrastructure holding all information related to public keys and certificates.

**Components**
- **End entity:** end users or devices (server, router, etc.) identifiable in the subject field of a public key certificate.
- **Certification authority (CA):** issuer of the certificates (and CRLs).
- **Registration authority (RA):** registers/vets users on behalf of the CA (optional).
- **CRL issuer:** optional component to which a CA can delegate publishing CRLs.
- **Repository:** any method of storing certificates and CRLs so end entities can retrieve them.

**Management functions**
- **Registration:** the user's first step to enrol in the PKI (online/offline procedure); shared secret keys are issued for subsequent authentication.
- **Initialization:** initializing keys so they can be used.
- **Certification:** the CA issues a certificate for the user's public key.
- **Key pair recovery:** key pairs (for digital signature creation/verification, encryption/decryption) can be recovered from backup.
- **Key pair update:** replace key pairs with new ones.
- **Revocation request:** request revoking a certificate that is abnormal or expired.
- **Cross-certification:** one CA certifies another CA, so they validate each other.

**Protocols:** **Certificate Management Protocol (CMP)** to manage certificate-related things; **Certificate Management Messages over CMS** to exchange the messages.

---

# MODULE 4

## Q18. PGP: confidentiality and authentication services.

**Authentication**
1. Sender creates the message; **SHA-1 generates a 160-bit hash code** of it.
2. The hash code is **encrypted with RSA using the sender's private key** and prepended to the message.
3. The receiver uses **RSA with the sender's public key** to decrypt and recover the hash code.
4. The receiver generates a new hash code for the message and **compares** it with the decrypted one: if they match, the message is **authentic**.

**Confidentiality**
1. Sender generates the message and a **random 128-bit number as a session key** (one per session).
2. The message is **encrypted using CAST-128 (or IDEA or 3DES) with the session key**.
3. The **session key is encrypted with RSA using the recipient's public key** and prepended to the message.
4. The receiver uses **RSA with its private key** to decrypt and recover the session key, then uses the **session key to decrypt the message**.
- Instead of RSA, **Diffie-Hellman** could be used for key exchange (PGP uses a variant, ElGamal, which is outside the current syllabus).

**Confidentiality and authentication together:** first a **signature is generated for the plaintext message and prepended**; then the **plaintext message plus signature is encrypted using CAST-128**; the **session key is encrypted using RSA**. (Two encryptions happen.) Diagram: combine the two diagrams above.

---

## Q19. How PGP is used for exchange of messages.

- **PGP (Pretty Good Privacy):** a cryptographic system for **secure email**, combining **public key cryptography, symmetric key cryptography and hash functions** to provide **confidentiality, integrity, authentication and non-repudiation**.

**Process**
1. **Message creation:** the sender prepares the plaintext message.
2. **Hashing (integrity):** a hash value is generated using a secure hash algorithm; unique to the message.
3. **Digital signature (authentication):** the hash is **encrypted using the sender's private key**; this encrypted hash is the **digital signature**, attached to the message.
4. **Compression:** the message and signature are compressed to **reduce size and improve security**.
5. **Encryption:** a **session key** is generated; the message is encrypted using the session key and the **session key is encrypted with the receiver's public key** (two encryptions).
6. **Transmission.**
7. **At the receiver:** the reverse steps are performed one by one; a hash is generated from the received message and compared with the received hash. If they match, the message is **not compromised and authentication is verified**.

**Services:** confidentiality, integrity, authentication, and **non-repudiation** (the sender cannot deny sending).

---

## Q20. Kerberos: overview with suitable diagram.

- **Kerberos** is an **authentication/key-distribution service** that provides **session keys and authentication**.

**Overview (diagram steps)**
1. The user logs onto the workstation and requests services on a host.
2. User requests a **ticket-granting ticket (TGT)** from the **authentication server (AS)**; the AS checks the Kerberos database.
3. The AS returns the **ticket plus session key** to the user (**once per login session**).
4. The user requests a **service-granting ticket** from the **ticket-granting server (TGS)** (**once per type of service**).
5. The TGS returns the **service ticket and session key**.
6. The user presents the ticket to the **application server**, which provides **service/authentication details** (once per service session).

**Components:** client, authentication server (AS), ticket granting server (TGS), application server, Kerberos database.

**Key features:** **single sign-on** (request and response both within a single login), **no password transmission**, **mutual authentication** (client and server verify each other), **timestamp-based security**.

### Kerberos version 4: four logical message exchanges
| # | Direction | Purpose / contents |
|---|---|---|
| 1 | Client → AS | Request TGT; contains **client ID, TGS ID, timestamp**; no password is sent; once per user login session |
| 2 | AS → Client | Provides **TGT and session key**; encrypted with a **key derived from the user's password**; the client decrypts with its password; allows further requests without re-entering the password |
| 3 | Client → TGS | Request a specific service (e.g. mail): contains **TGT, authenticator (client ID, timestamp) and requested service ID**; once per type of service |
| 4 | TGS → Client | Replies with **service ticket and session key** (session keys are valid for a limited time) |

### Kerberos version 5: six message exchanges in three phases
1. **Authentication service exchange (Client ↔ AS):** (1) client requests a ticket, adding a **requested lifetime** (new in v5), without sending the password; (2) AS replies with the **TGT and session key**, encrypted using a key derived from the user's password; AS verifies the client and sends the credentials needed to access the TGS.
2. **Ticket-granting service exchange (Client ↔ TGS):** (3) client requests a service ticket, sending **TGT, authenticator and requested service ID** (the authenticator proves identity and freshness); (4) TGS replies with the **service ticket** (encrypted with the client–TGS session key), after verifying the request.
3. **Client/server authentication exchange (Client ↔ Application server):** (5) client sends the **service ticket and authenticator** to prove its identity to the application server; (6) **optional mutual authentication**: the server replies with the **timestamp incremented by one**, confirming its identity to the client.

---

## Q21. Differences between Kerberos v4 and v5, and technical deficiencies of v4.

**Environmental shortcomings of v4 (improved in v5)**
1. **Encryption system dependence:** v4 requires **DES** (export restrictions and doubts about its strength); in v5 ciphertext is tagged with an **encryption type identifier**, so any encryption technique can be used.
2. **Internet protocol dependence:** v4 requires **IP addresses**; v5 tags network addresses with **type and length**, allowing any network address type.
3. **Message byte ordering:** v4 uses the sender's own byte ordering (tagging messages to show it) and doesn't follow the standard convention; v5 uses **ASN.1 and BER (basic encoding rules)** with unambiguous byte ordering.
4. **Ticket lifetime:** v4 encodes lifetime in **8 bits in units of 5 minutes** (maximum 1280 minutes, a little over 21 hours), which may be inadequate; v5 allows **arbitrary lifetimes** (start and end times).
5. **Authentication forwarding:** v4 does not allow credentials issued to one client to be forwarded to another host; **v5 provides this**.
6. **Inter-realm authentication:** v4 needs **N² Kerberos-to-Kerberos relationships** for N realms; v5 requires **fewer relationships**.

**Technical deficiencies of v4 (overcome in v5)**
1. **Double encryption:** tickets were encrypted twice; the second encryption is unnecessary and wasteful; v5 uses **single encryption**.
2. **PCBC encryption:** v4 uses a **non-standard DES mode (PCBC)** that is vulnerable to attacks; v5 attaches a **checksum/hash to the message before encryption using CBC**.
3. **Session keys:** v4 uses the same session key for authenticator; v5 lets client and server **negotiate a sub-session key** used for **only one connection**.
4. **Password attacks:** both are vulnerable, but **v4 more so**; v5 provides **pre-authentication**, making password attacks harder (but it doesn't prevent them).

---

## Q22. S/MIME and its functions.

- **S/MIME (Secure/Multipurpose Internet Mail Extension):** makes email more secure; similar to PGP in offering the ability to **sign and/or encrypt** messages; security is based on **RSA** data. It provides **authentication, message integrity, non-repudiation of origin (digital signatures) and data confidentiality (encryption)**.

**Functions**
1. **Enveloped data:** consists of **encrypted content** (and encrypted content-encryption keys for recipients).
2. **Signed data:** a **digital signature** is formed and is always present within the message (content + signature encoded).
3. **Clear-signed data:** as with signed data, a digital signature is formed, but **only the signature is encoded using Base64**, so the content stays readable.
4. **Signed and enveloped data:** **signed-only and encrypted-only entities may be nested**: encrypted data may be signed, and signed or clear-signed data may be encrypted.

---

## Q23. MIME header fields, content types and transfer encoding.

**MIME header fields (five)**
1. **MIME-Version:** version of MIME.
2. **Content-Type:** what kind of content is transferred.
3. **Content-Transfer-Encoding:** which encoding algorithm is used to transfer the data.
4. **Content-ID:** unique identifier for a particular part of the message.
5. **Content-Description:** description of the message part.

**Content types:** **text, multipart, message, image, audio, video, application**.
- The Content-Type header has a **boundary parameter** that defines the delimiter between body parts. **Each boundary starts on a new line and consists of two hyphens followed by the boundary value**; the **final boundary has two hyphens as a suffix** to indicate the end of the last part. Within each part there may be an optional ordinary MIME header.

**Content transfer encoding:** the format in which the message is transferred: **7-bit, 8-bit, binary**, plus two encoding schemes: **quoted-printable** and **Base64**, plus **x-token** (a named non-standard encoding).
- **7-bit:** data represented by short lines of ASCII characters.
- **8-bit:** short lines, but may contain non-ASCII characters.
- **Binary:** not human-readable.
- **Quoted-printable:** essentially human-readable; safe for all data.
- **Base64 (radix-64):** commonly used for encoding arbitrary binary data; converts **6-bit blocks of input to 8-bit blocks of output**.
- The two schemes give a choice between a **human-readable** technique and one that is **safe for all types of data and reasonably compact**.

---

# MODULE 5 (IP Security)

## Q24. IP security architecture.

**Overview:** **IPsec (IP Security)** is a **network-layer security framework** providing **confidentiality, integrity, authentication and replay protection**; it secures IP packets travelling between two communicating agents. Both sides have the same components.

**Components (diagram: two agents, each with SPD, IKEv2 and SAD, linked by the IKE SA and the IPsec SA pair, with ESP protecting the data)**
- **Security Policy Database (SPD):** the "rule book"; defines **which traffic should be protected and how**. For each incoming/outgoing packet it decides whether to **discard**, **allow without protection (bypass)** or **protect using IPsec** (e.g. use ESP for traffic to a specific IP, use encryption + authentication, which algorithms to use). **It stores policies only, not keys.**
- **IKEv2 (Internet Key Exchange v2):** the "diplomat" between the two systems; performs **key exchange, authenticates both peers and establishes a secure channel called a security association (SA)**. Two tasks: **establish the IKE SA** and **negotiate IPsec SAs**. Happens before any data is sent.
- **IKE SA:** the first secure bond created by IKEv2; it **protects only the IKE messages** and is used to safely negotiate IPsec SAs; protects against man-in-the-middle attacks.
- **IPsec SA pair:** IPsec uses **unidirectional SAs** (one for sending, one for receiving). Each SA contains the **encryption algorithm, authentication algorithm, keys and sequence numbers**.
- **Security Association Database (SAD):** the "keeper of secrets"; stores **active IPsec SAs** with **keys, algorithms, SPI (security parameter index) and SA lifetime**; on packet arrival the SA is used to **identify the right SA, decrypt and verify integrity**.
- **ESP (Encapsulating Security Payload):** where protection really happens: **encrypts data, authenticates data and protects against replay attacks**; it uses the SAs stored in the SAD.

**Flow of operation:** packet arrives → **SPD is checked** (protected or not) → if protection is needed and no SA exists, **IKEv2 negotiates the keys** → IPsec SAs stored in the **SAD** → **ESP encrypts and authenticates** the data → secure packet transmitted → **receiver uses SAD to decrypt and verify**.

---

## Q25. IPsec benefits, applications and services.

**Applications:** used over **LAN, private/public WANs and the Internet**; widely useful in **enterprise networking**.
- Why IPsec instead of a private line/VPN: a private channel is very **costly**; IPsec uses the public network but applies **encryption**, so intercepted data is unreadable.
- **Secure branch office connectivity:** build a **VPN over the Internet** instead of costly private networks.
- **Secure remote access:** users connect securely by dialling any ISP and using IPsec, avoiding long-distance toll charges.
- **Extranet and intranet connectivity:** secure links with partners or between internal networks, giving authentication, confidentiality and key exchange.
- **Strengthening e-commerce:** adds an extra layer by ensuring all designated traffic is **encrypted and authenticated**.

**Benefits**
- On a **firewall or router**, it gives **strong protection to all traffic crossing the boundary**; internal traffic does not carry the extra overhead.
- IPsec in a firewall is **very resistant to bypass**.
- It works **below the transport layer**, so it is **transparent to applications** (no software change on user/server systems).
- **Transparent to end users** (no training in cryptographic methods needed).
- Can **secure individual users** when necessary (e.g. remote employees, secure virtual subnets for sensitive applications).

**Services (provided at the IP layer; Authentication Header (AH) and ESP per RFC 4301)**
- **Access control:** restricts communication to authorized users/systems.
- **Connectionless integrity:** packets are not altered in transit.
- **Data origin authentication:** confirms the true source of the data.
- **Anti-replay protection:** rejects duplicate packets using **sequence numbers**.
- **Confidentiality:** encrypts data to prevent unauthorized viewing.
- **Limited traffic flow confidentiality:** hides traffic patterns.
- (AH ensures authentication and integrity; ESP provides encryption and can also offer authentication.)

---

## Q26. ESP packet format.

Fields (diagram: top-level format and substructure of the payload):
- **Security Parameter Index (SPI):** **32-bit** value that, with the destination, **uniquely identifies the security association** used to process the packet.
- **Sequence number:** **monotonically increasing counter** supporting **anti-replay protection** (each packet carries a new number).
- **Payload data:** **variable length**; the data to be transferred.
- **Padding:** used for **alignment/block cipher requirements** and to **obscure the actual message length**.
- **Pad length:** **8 bits**; number of padding bytes preceding this field.
- **Next header:** **8 bits**; identifies the **type of payload** (TCP, UDP, IPv6 extension header, etc.).
- **Integrity check value (ICV):** computed over the **ESP header and encrypted portions** (excluding the authentication data itself); required **only when integrity protection is selected** and a combined-mode algorithm is not used. With **authenticated-encryption (combined mode)** algorithms, the algorithm returns both the decrypted payload and the integrity result.
- The substructure of the payload data has the same parameters, plus the **initialization value** (padding, pad length, next header).

---

## Q27. IKE header and payload formats.

- **IKE (Internet Key Exchange):** defines **procedures and packet formats to establish, negotiate, modify and delete security associations**. As part of SA setup, IKE uses a variety of **payloads to exchange key generation and authentication data**; the payload formats form a consistent, flexible framework independent of the specific key exchange, encryption and authentication method.
- An IKE message = **IKE header followed by one or more payloads**; the message is carried over a transport protocol; **UDP is the default transport**.

**IKE header fields**
- **Initiator SPI:** value generated by the initiator to uniquely identify the IKE SA.
- **Responder SPI:** value generated by the responder to uniquely identify the same IKE SA.
- **Next payload:** type of the first payload after the header.
- **Major version (4 bits):** IKE version in use.
- **Minor version (4 bits):** minor version of IKE.
- **Exchange type:** type of exchange (IKE_SA_INIT, IKE_AUTH, CREATE_CHILD_SA, INFORMATIONAL).
- **Flags:** contain the **initiator bit, version bit and response bit**.
- **Message ID:** used for **retransmission control and matching request/response pairs**.
- **Length:** total length of the complete IKE message (header + all payloads) in octets.

**Generic payload header:** **next payload, critical bit (C), reserved, payload length** (optional to draw).

---

## Q28. IP traffic processing model: inbound and outbound packets.

IPsec operates on **every individual IP packet**: outbound packets are processed **before transmission** and inbound packets **after reception but before delivery to the higher-layer protocol** (TCP/UDP).

**Outbound processing (data from a higher layer such as TCP forms an IP header and body)**
1. **SPD lookup** to find an entry matching the packet's selector fields.
2. **No match:** the packet is **discarded** and an error is generated.
3. **Match found, policy applied:**
   - **Discard:** packet dropped.
   - **Bypass:** IPsec processing skipped; packet sent normally.
   - **Protect:** search the **SAD** for the relevant SA and apply it; if none exists, **IKE creates a new SA** and installs the keys.
4. **IPsec transformation** per the SAD entry: **encryption, authentication or both**, in **transport or tunnel mode**.
5. The processed packet is passed to the network for transmission.

**Inbound processing**
1. Examine the **IP protocol field (IPv4) / next header field (IPv6)** to see whether the packet contains **ESP or AH** protection.
2. **Unsecured packet:** consult the **SPD**: if the policy is **bypass**, remove the IP header and deliver the payload to the higher layer; if **discard** (or no entry matches), **discard** the packet.
3. **Secured packet (ESP or AH):** search the **SAD** for the matching SA; **no match → discard**; **match → apply ESP/AH processing**, then deliver to the higher layer.

---

## Q29. Basic combinations of security associations.

IPsec allows multiple SAs; there are **four cases**:
1. **End-to-end security between hosts:** both hosts implement IPsec and **share secret keys**. Possible combinations: **AH, ESP, ESP inside AH (or AH inside ESP)**, within a tunnel SA. Supports authentication and encryption (authenticate-before-encrypt or after).
2. **Gateway-to-gateway security:** hosts do not use IPsec; only the **security gateways** protect the traffic. **A single tunnel-mode SA** is enough because the entire inner packet is secured: the **basic VPN model**.
3. **Gateway-to-gateway plus end-to-end (case 1 + case 2):** very high level of security; also offers **traffic flow confidentiality**; individual **end-to-end SAs** inside the **gateway-to-gateway tunnel SA** (a smaller tunnel inside a bigger tunnel).
4. **Remote access through a firewall:** a **tunnel-mode SA between the remote host and the firewall/gateway** (optionally with a host-to-host SA); enables secure access to internal servers, similar to **remote access VPN**.

Diagrams: case 1 – hosts connected via one or more SAs (through routers); case 2 – tunnel SA between security gateways; case 3 – a gateway tunnel with individual host SAs inside; case 4 – remote host connected to a gateway by a tunnel SA, with optional additional SA to the internal host.
