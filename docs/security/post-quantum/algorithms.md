# Post-quantum algorithms

Assessed as of **December 2026**. Last reviewed 2026-12-28 (fact-check corrections).

!!! tip "In short"
    You'll mostly meet two names: `X25519MLKEM768` for key exchange in TLS (and `mlkem768x25519-sha256` in SSH), and ML-DSA for signatures. Both are standardised and built into current software.

There are two jobs to replace: key exchange (agreeing on a secret key) and signatures (proving who you are). The new algorithms are split the same way. For key exchange they're called KEMs (key encapsulation mechanisms): one side wraps a random secret with the other side's public key, and the other side unwraps it.

## The algorithms you'll meet

| Algorithm | Origin | Used for | Standard |
|---|---|---|---|
| ML-KEM | Based on Kyber | Key exchange | FIPS 203 |
| ML-DSA | Based on Dilithium | Signatures | FIPS 204 |
| SLH-DSA | Based on SPHINCS+ | Signatures, conservative fallback based only on hash functions | FIPS 205 |
| LMS / XMSS | | Signatures for firmware and code signing. Stateful: the signer must never reuse a key state, so they need HSM support or careful tooling | NIST SP 800-208 |

You may also read about FN-DSA (Falcon), HQC, FrodoKEM and Classic McEliece. They're backups or special cases, and most teams won't need them.

## Sizes

The new keys and signatures are bigger. That's the main cost. ML-KEM and ML-DSA are about as fast as today; SLH-DSA signs much more slowly.

| Algorithm | Public key | Ciphertext / signature |
|---|---|---|
| X25519 (today) | 32 B | 32 B |
| ECDSA P-256 (today) | 64 B | 64 B |
| ML-KEM-768 | 1,184 B | 1,088 B |
| ML-DSA-65 | 1,952 B | 3,309 B |
| SLH-DSA-SHA2-128s | 32 B | 7,856 B |

The sizes for X25519 and P-256 are raw sizes; encoded they are slightly larger. An extra kilobyte per TLS handshake is no problem. For certificate chains it adds up, which is one reason post-quantum certificates take longer (see [signing](signing.md)).

## Hybrid key exchange

A hybrid runs a classical and a post-quantum key exchange together and combines both results. An attacker would have to break both. If the new algorithm ever turns out to have a weakness, you're still as safe as today.

The name you'll see everywhere is `X25519MLKEM768`: X25519 plus ML-KEM-768, standardised for TLS 1.3 in [RFC 10024](https://datatracker.ietf.org/doc/rfc10024/). SSH uses the same combination under the name `mlkem768x25519-sha256`. BSI and the other European agencies recommend hybrids, and they're the default in OpenSSL 3.5, Go, OpenSSH and most browsers and CDNs.

## Which one to pick

| Use case | Choice |
|---|---|
| TLS, SSH | `X25519MLKEM768` / `mlkem768x25519-sha256`, the default |
| High-security key exchange | ML-KEM-1024 (in TLS: `SecP384r1MLKEM1024`) |
| Signatures, internal PKI | ML-DSA-65 |
| Root CAs, long-lived signatures | ML-DSA-87 or SLH-DSA |
| Firmware | LMS, XMSS or ML-DSA-87 |

P-256 has different names per software: `prime256v1` = `secp256r1` = `CurveP256`.

Where to find them: [OpenSSL](openssl.md), [Java](java.md), [reverse proxies](reverse-proxies.md), [SSH](ssh.md).
