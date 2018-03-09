# Cryptographic Algorithms

## AES (Advanced Encryption Standard)
The [Advanced Encryption Standard](https://csrc.nist.gov/csrc/media/publications/fips/197/final/documents/fips-197.pdf) is a asymmetric encryption used for documents that contain sensitive, but not classified information. The standard specifies the [Rijndael algorithm](https://www2.rivier.edu/journal/ROAJ-Fall-2010/J455-Selent-AES.pdf) **[1]** , which is a symmetric block cipher **[2]** that can process data blocks **[3]** of 128-bits. The algorithm uses keys **[4]** of with length of 128, 192, and 256-bits. This produces three different types of the standard AES-128, AES-192, and AES-256. The standard encryption uses AES-128 where both the block and key size are 128-bits. The block size is commonly denoted by Nb and the key size is commonly denoted as Nk. Using AES-128 means that each block is made of 128-bits and therefore Nb is equal to 4. The algorithm uses a specified number of rounds to transform the data for each block. The initial block is added to a expanded key derived from the initial cipher key. Then the next round consists of operations of the S-box **[5]** , shifts, and a MixColumn. The results is added to the next expanded key and when all of the rounds are finished the final result is an encrypted cipher block.

**[1]** Chosen algorithm for the [National Institute of Standards and Technology(NIST)](https://www.nist.gov/) from multiple submissions. The cryptographic algorihtm specified in the AES. The algorithm was created by two Belgian computer scientists, Vincent Rijgmen and Joan Daemem.

**[2]** A series of transformations that convert plaintext to ciphertext using the Cipher Key.

**[3]** A sequence of binary bits that comprise the input, output, state, and round key. Can be interpreted as an array of bytes.

**[4]** A secret key that is used by the key expansion routine to generate a set of round keys.

**[5]** A lookup table with one-to-one mapping for byte-by-byte substitution and is used to convert plain text to cipher text. The byte values range from 0 to 255. 

## SHA (Secure Hash Algorithm)
The Secure Hash Algorithm is part of the [Secure Hash Standard](https://csrc.nist.gov/CSRC/media/Publications/fips/180/4/archive/2012-03-06/documents/Draft-FIPS180-4_Feb2011.pdf) that is typically used with other cryptographic algorithms, such as digital signature algorithms **[1]** , key-hash message authentication codes **[2]** , and in the generation of random numbers. This standard specifies secure hash algorithms for [SHA-1](http://www.dtic.mil/dtic/tr/fulltext/u2/a406543.pdf) , SHA-224, SHA-256, SHA-384, SHA-512, SHA-512/224, and SHA-512/256. All of the algorithms are one-way hash functions **[3]** that can process a message to produce a condensed representation. If any changes occur to the message then, with a high probability, the result will be a different condensed representation. The algorithms are different in there security strength of the data being hashed. The SHA-1 algorithm can be described in two stages. The preprocessing state which involves padding a message **[4]** , parsing **[5]** the padded message into m-bit blocks, and setting initialization values used in the other stage. The other stage is the hash computation stage which generates a message schedule **[6]** . The generated schedule, along with functions, constants, and word operations are used to generate a series of hash values. The final hash value generate is used to determine the condensed representation of the message. The SHA-1 algorithm generates a 160-bit condensed representation of the message.

**[1]** The Digital Signature Algorithm was approved in FIPS 186-4. It supports key sizes greater than or equal to 1024 bits specifying four choices for the pair of L and N.

**[2]** A type of message authentication code involving a cryptographic hash function and a secret cryptographic key. 

**[3]** 

**[4]** 

**[5]**

**[6]**

### Biblography
National Institute of Standards and Technology, “Announcing the ADVANCED ENCRYPTION STANDARD (AES).” Federal Information Processing Standards Publications, 26-Nov-2001. https://csrc.nist.gov/csrc/media/publications/fips/197/final/documents/fips-197.pdf

D. Selent, “ADVANCED ENCRYPTION STANDARD,” InSight: River Academic Journal, vol. 6, no. Fall 2010, pp. 1–3. https://www2.rivier.edu/journal/ROAJ-Fall-2010/J455-Selent-AES.pdf

National Institute of Standards and Technology, “Secure Hash Standard (SHS).” Federal Information Processing Standards Publications, 11-Feb-2011. https://csrc.nist.gov/CSRC/media/Publications/fips/180/4/archive/2012-03-06/documents/Draft-FIPS180-4_Feb2011.pdf
