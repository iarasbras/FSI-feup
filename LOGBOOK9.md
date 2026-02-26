# LOGBOOK 9 - FSI - Grupo 4 - Turno 13
#### Team :

- Guilherme Sá, up202409670  
- Henrique Vilarinho, up202307037    
- Iara Brás, up202208825

## Task 1: Frequency Analysis



In this first task, we were given a ciphertext encrypted using a monoalphabetic cipher, a method of encoding messages by consistently replacing each letter in the plaintext with a different, fixed letter.



To decipher the text, we ran the `freq.py` script to obtain n-gram statistics for a frequency analysis. 



The result was:



``` 

[12/04/25]seed@VM:~/.../Files$ python3 freq.py
-------------------------------------

1-gram (top 20):

n: 488

y: 373

v: 348

x: 291

u: 280

q: 276

m: 264

h: 235

t: 183

i: 166

p: 156

a: 116

c: 104

z: 95

l: 90

g: 83

b: 83

r: 82

e: 76

d: 59

-------------------------------------

2-gram (top 20):

yt: 115

tn: 89

mu: 74

nh: 58

vh: 57

hn: 57

vu: 56

nq: 53

xu: 52

up: 46

xh: 45

yn: 44

np: 44

vy: 44

nu: 42

qy: 39

vq: 33

vi: 32

gn: 32

av: 31

-------------------------------------

3-gram (top 20):

ytn: 78

vup: 30

mur: 20

ynh: 18

xzy: 16

mxu: 14

gnq: 14

ytv: 13

nqy: 13

vii: 13

bxh: 13

lvq: 12

nuy: 12

vyn: 12

uvy: 11

lmu: 11

nvh: 11

cmu: 11

tmq: 10

vhp: 10

```    

From the links provided in the lab, we could understand that "the" and "and" are the most frequently trigrams present in the english language, so we switched `ytn` to `THE` and `vup` to `AND`.     
We switched the lowercase letters to uppercase to be able to differentiate the cyphered text from the one we had already figured it out.    

`[12/04/25]seed@VM:~/.../Files$ tr ’ytnvup’ ’THEAND’ < ciphertext.txt > test.txt`

Then we noticed that the third most common 2-gram is "in" and it might be `mu` in our text, since "i" is also one of the most frequent 1-grams. Then, we went for the fourth most common 2-gram, which is "er", in our case, it's `nh, which is coherent, as "n" is the most common 1-gram and it corresponds to "e".

`[12/04/25]seed@VM:~/.../Files$ tr "ytnvupmh" "THEANDIR" < ciphertext.txt > test.txt`

From here, by opening the `test.txt file, we could figure out some words whose missing letters seemed obvious. For example:
```
"THIq" "q" -> "s"
"RIrHT AbTER" "rb" -> "gf"
"NATIxNAi" "xi" -> "ol"
```

`[12/04/25]seed@VM:~/.../Files$ tr "ytnvupmhqrbxi" "THEANDIRSGFOL" < ciphertext.txt > test.txt`

We kept following this logic until we found all the letters, getting the article "What to Expect (and Not Expect) at the Oscars", published in the The New York Times. All the text in test.txt had no lowercase letters, meaning we deciphered everything from `cyphertext.txt`. 



`tr "ytnvupmhrbqlsxiazdegcjfok" "THEANDIRGFSWKOLCUYPBMQVJX" < ciphertext.txt > test.txt`



In conclusion, monoalphabetic ciphers are vulnerable to frequency analysis because the letter frequency distribution in the ciphertext is preserved (it only shifts), and identifying common single letters, bigrams, and short words allows for the systematic reconstruction of the substitution key. 

## Task 2: Encryption using Different Ciphers and Modes

In this second task we start by creating a file with 1000 bytes (plaintext.txt), to test the different cyphers and modes, for that we used the command:

`< /dev/urandom tr -cd 'a-zA-Z0-9' | head -c 1000 > plaintext.txt`

### Encrypt
**aes-128-ecb**

`openssl enc -aes-128-ecb -e -in plaintext.txt -out cipher_ecb.bin -K 00112233445566778889aabbccddeeff`

**aes-128-cbc**

`openssl enc -aes-128-cbc -e -in plaintext.txt -out cipher_cbc.bin -K 00112233445566778889aabbccddeeff -iv 0102030405060708090a0b0c0d0e0f10`

**aes-128-ctr**

`openssl enc -aes-128-ctr -e -in plaintext.txt -out cipher_ctr.bin -K 00112233445566778889aabbccddeeff -iv 0102030405060708090a0b0c0d0e0f10`

### Question 1

**Flags Used:**

- -aes-128-ecb, -aes-128-cbc, -aes-128-ctr : Defines the cipher mode

- e : Specifies encryption.

- -in : The input file.

- -out : The output file.

- -K : Specifies the hexadecimal key used for encryption/decryption.

- -iv: Specifies the hexadecimal Initialization Vector (IV)

The ECB mode does not use -iv because this mode does not require an Initialization Vector.

**Differences Between Modes:**

The primary difference among the AES-128 operating modes lies in how they handle input blocks and manage dependencies, which directly affects security and performance during encryption.

AES-128-ECB: Encrypts each block independently using the same key. Because identical plaintext blocks produce identical ciphertext, patterns in the data can leak, making this mode insecure. Its advantage is speed and full parallelism, since blocks don’t depend on each other.

AES-128-CBC: Chains blocks together by XORing each plaintext block with the previous ciphertext block. This removes the pattern leakage problem of ECB and is far more secure. It requires an IV for the first block. However, because each block depends on the previous one, encryption cannot be parallelized.

AES-128-CTR: Converts AES into a stream cipher by encrypting a counter value (combined with a unique IV) to produce a keystream, which is XORed with plaintext. It offers strong security and high performance. Since each counter block is independent, both encryption and decryption can run fully in parallel—provided the IV/counter is never reused with the same key.

### Decrypt

**aes-128-ecb**

`openssl enc -aes-128-ecb -d -in cipher_ecb.bin -out decipher_ecb.txt -K 00112233445566778889aabbccddeeff`

**aes-128-cbc**

`openssl enc -aes-128-cbc -d -in cipher_cbc.bin -out decipher_cbc.txt -K 00112233445566778889aabbccddeeff -iv 0102030405060708090a0b0c0d0e0f10`

**aes-128-ctr**

`openssl enc -aes-128-ctr -d -in cipher_ctr.bin -out decipher_ctr.txt -K 00112233445566778889aabbccddeeff -iv 0102030405060708090a0b0c0d0e0f10`

### Question 2

To decrypt, we used the previous commands, with the input (flag -in) as 'cipher_[mode].bin' and the output (flag -out) as 'decipher_[mode].txt', with the flag -d instead of -e, which indicates that we will be decrypting the input file. 

The main difference between AES-128-CTR and the other modes is that CTR turns AES into a stream cipher. It uses XOR with a keystream generated from a counter, which gives it more flexibility and allows all blocks to be processed in parallel. In contrast, ECB and CBC operate strictly as block cipher modes, where data is handled block by block. Because of this block-based structure these modes are less flexible and offer limited or no parallelism compared to CTR.

## Task 5: Error Propagation – Corrupted Cipher Text

After doing the encryption and decryption of the plaintext.txt file, we are now tasked with analysing what would happen if we changed a single byte in each of the cyphered strings and then decyphered them.

For this we are going to change the 200th byte (`50 * 4`) of every encrypted file to `0xFF`
### ECB

The ECB, or Elecronic Code Book, type of encryption encrypts and decrypts strings block by block, with the blocks being 16 bytes in length. <br>
This process is done independently for every byte, which means that only the block with the modified byte will change when we decrypt it.

Answer: 16 bytes (Size of the Block).

![ECB_Diagram](Pictures/ECB_Diagram.png)

![ECB_Diff](Pictures/ECB_Diff.png)

### CBC

Before encrypting the string, CBC first XORs it with either an initialization vector or with the previous encrypted block.

For the decryption part it first decrypts the encrypted block and then applies the XOR with the previous encrypted block. <br>
This cancels out and gives the original block back (Per the `(A XOR B) XOR B = A` principle)

![CBC_Diagram](Pictures/CBC_Diagram.png)

We now know that C XOR C' is gonna be equal to all 0s except for the modified byte, which leads us to the conclusion that there should be 17 altered bytes (16 from the altered block + 1 from the following block). 

![CBC_Diff](Pictures/CBC_Diff.png)

### CTR

For CTR, encryption and decryption are done by using a nonce, a counter and the key. The counter, which starts at 0, is concatenated to the nonce and then this value is encrypted, which generates the keystream. <br>
The important takeaway from this is that the keystream is independent from the cyphered text.

![CTR_Diagram](Pictures/CTR_Diagram.png)

Considering the property `A XOR B = C -> C XOR B = A` and the fact that the keystream is independent from the crypted text, it is possible to conclude that only 1 byte will get altered in decyphered text when we change 1 byte in the cyphered text.

![CTR_Diff](Pictures/CTR_Diff.png)

## Challenge

The provided ciphertext was encrypted using a Vigenère cipher operating on a 36-symbol alphabet (A–Z and 0–9). The key length was known to be **5**, but the key itself was unknown. The objective was to recover the key, decrypt the message, and answer the question:  
**“What should happen to the fat cats?”**

---

### **Encrypted Message**

**N516MHZIFBN5OEDSVKGIY9WD7T4MD9YBP6MJDWDPY0WFOF2MAOXBWDGNX6GPH62D8K3Q4FFA4AOHZIF8T7MFTTCZVMIW66TTCLK9JBP2O1W09JZ3LF90WZ39FXZ2DIBW5DJ9QK9Z7IF8YSS6OMWXGRJ9J27P01KON4MLCJ**

---

### **1. Frequency-Analysis Approach (Classical Cryptanalysis)**

Because the key length is 5, the ciphertext can be split into **five independent Caesar ciphers**, one for each key position modulo 5. For each subset, all shifts in the 36-symbol alphabet can be tested. Each shifted result is then compared to English letter-frequency distributions using a chi-square score to determine how likely the output resembles real English.

The best shift for each of the five subsets produces a 5-character Vigenère key.

### **Why we prioritised the keys FDSIN, FSI21, and FSI25 during this approach**

Although frequency analysis can recover the key from scratch, we also used contextual reasoning based on the problem’s origin:

- The challenge comes from the course and clue **Fundamentos de Segurança Informática (FSI)**.   
- Therefore, before performing exhaustive statistical testing, we prioritised keys that were *plausible human choices*:

| Candidate Key | Reason |
|---------------|--------|
| **FDSIN** | Extended form of the course acronym |
| **FSI21** | Acronym + official course number |
| **FSI25** | Another realistic acronym-plus-number combination |

This heuristic reduces trial time because testing keys derived from the course name or numbers is faster than doing the frequency analysis and pratical in this case because of the clue.

After applying frequency analysis to confirm the correct shifts, the resulting key was:

### 🔑 **FSI25**

---

### **Decrypted Message**

Decrypting the ciphertext using the key **FSI25** yields:

INTERCHANGING MIND CONTROL
COME LET THE REVOLUTION TAKE ITS TOLL
IF YOU COULD FLICK A SWITCH AND OPEN YOUR THIRD EYE
YOU'D SEE THAT WE SHOULD NEVER BE AFRAID TO DIE
RISE UP AND TAKE THE POWER BACK
IT'S TIME THE FAT CATS HAD A HEART ATTACK

The plaintext corresponds to part of the lyrics from **“Uprising” by Muse.”**

---

### **Why the answer is “heart attack”**

The challenge explicitly asks:

> **“What should happen to the fat cats?”**

From the decrypted message, the relevant line is:

> **“It’s time the fat cats had a heart attack.”**

Therefore, according to the plaintext:

### **The fat cats should have a heart attack.**

This confirms the correct key, validates the decryption process, and provides the required answer to the challenge.