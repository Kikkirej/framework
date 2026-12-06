# Signatures, certificates and tokens

Assessed as of **December 2026**.

!!! tip "In short"
    Most signatures can wait: a signature only has to be secure at the moment it's checked, and the tools aren't ready yet. Two exceptions: firmware and devices you buy now, and documents that must stay verifiable for decades.

Recorded traffic can't be used to fake a signature later, which is why signatures are less pressing than key exchange (see the [overview](index.md#harvest-now-decrypt-later)). Things that stay trusted for many years are the exception.

## Status

| Area | Status | What to do now |
|---|---|---|
| Public HTTPS certificates | No post-quantum certificates yet | Keep ECDSA, automate renewal |
| Internal PKI, mTLS | ML-DSA works with OpenSSL 3.5, JDK 24+, Go 1.27, .NET 10 | Try it in a lab ([OpenSSL](openssl.md#certificates)) |
| Cloud KMS | [AWS KMS](https://aws.amazon.com/about-aws/whats-new/2025/06/aws-kms-post-quantum-ml-dsa-digital-signatures) supports ML-DSA keys | Use for new signing keys where it fits |
| HSMs | Depends on vendor and firmware | Ask your vendor |
| Git commits, SSH keys | No post-quantum option yet | Wait |
| OpenPGP / GnuPG | Standard published (RFC 9980); GnuPG 2.5 can encrypt with ML-KEM, not sign | Use ML-KEM keys for long-lived encrypted files |
| Container signing (Sigstore) | In development | Wait |
| JWT and other tokens | ML-DSA standardised for JOSE/COSE ([RFC 9964](https://datatracker.ietf.org/doc/rfc9964/)) | Low priority, tokens are short-lived |
| Firmware, secure boot | LMS and XMSS standardised | Ask for it when buying devices |

## Public HTTPS certificates

Post-quantum certificates are large, and a whole certificate chain would make every connection noticeably bigger. Browsers are therefore working on a more compact format (Merkle Tree Certificates, [Chrome's plan](https://security.googleblog.com/2026/02/cultivating-robust-and-efficient.html)), with experiments through 2027. Until then, keep your ECDSA certificates. If renewal is automated (ACME), switching later is a configuration change.

## Firmware and devices

A device you buy in 2027 may run until 2040, and the key that checks its firmware is often built into the hardware. Ask vendors whether their devices can verify firmware signed with LMS, XMSS or ML-DSA, and put it into your purchasing requirements.

## Long-lived documents

Signed contracts, qualified electronic signatures and archived records may need to be verifiable for decades. If you run such a system, put it on the [inventory](inventory.md) and plan to re-timestamp archives with post-quantum algorithms once your trust service provider supports them.
