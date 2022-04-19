Zff supports several methods to encrypt the dumped data.

Since zff v2, the data of each object can be encrypted with different encryption keys and methods. The encryption of object X is completly independend of the encryption of object Y.

If an object is encrypted, an (optional) encryption header is present in the [object header](https://github.com/ph0llux/zff/wiki/zff-header-layout#object-header).
The encryption header contains (among several other things) the used [encryption algorithm](https://github.com/ph0llux/zff/wiki/zff-header-layout#encryption-algorithms). Zff only supports [AEAD algorithms](https://en.wikipedia.org/wiki/Authenticated_encryption).
The encryption header contains also the encryption key in an encrypted form. The key is encrypted with an password based encryption method. The used method and all other needed parameters to decrypt the key (excluding the needed password itself ;) ) are stored in the PBEHeader (which can be found inside the encryption header).
In zff v2 the Password-Based Encryption Scheme 2 which is defined in [RFC 8018 Section 6.2](https://datatracker.ietf.org/doc/html/rfc8018#section-6.2) is used to encrypt the encryption key.
There are two key derivation functions and two encryption schemes supported:
| kdf | RFC |
|-----|-----|
| PBKDF2/SHA256 | [RFC 8018 Appendix A.2](https://datatracker.ietf.org/doc/html/rfc8018#appendix-A.2) |
| Scrypt | [RFC 7914 section 7.1](https://datatracker.ietf.org/doc/html/rfc7914#section-7.1) |

The [reference library](https://github.com/ph0llux/zff) uses the [PKCS#5 PBES2 implementation of the RustCrypto-Team](https://docs.rs/pkcs5/latest/pkcs5/pbes2/index.html) for the password based encryption of the encryption key(s).

[![CC BY SA 4.0](https://licensebuttons.net/l/by-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-sa/4.0/)