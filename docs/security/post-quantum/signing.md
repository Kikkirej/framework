# Signatures, certificates and tokens

Assessed as of **December 2026**. Last reviewed 2026-12-31 (SSH authentication added).

!!! tip "In short"
    Most certificates and signatures can wait: a signing key only has to hold as long as it's trusted, and public CAs, browsers, Git and Sigstore don't support the new algorithms yet. Exceptions: firmware, devices you buy now, long-lived root keys, and documents that must stay verifiable for years.

## How long a signature has to hold

A signing key only has to resist attack for as long as anything still trusts it. For short-lived certificates and logins that's months, so recorded traffic doesn't help an attacker later. For root keys, firmware and archives it's decades. That is why signatures are less pressing than key exchange (see the [overview](index.md#harvest-now-decrypt-later)). Things that stay trusted for many years are the exception.

## Status

| Area | Status | What to do now |
|---|---|---|
| Public HTTPS certificates | No post-quantum certificates yet | Keep ECDSA, automate renewal |
| Internal PKI, mTLS | ML-DSA works with OpenSSL 3.5, JDK 24+, Go 1.27, .NET 10 | Try it in a lab ([OpenSSL](openssl.md#certificates)). A new internal root CA you build now falls under the exceptions above |
| Cloud KMS | [AWS KMS](https://aws.amazon.com/about-aws/whats-new/2025/06/aws-kms-post-quantum-ml-dsa-digital-signatures) supports ML-DSA keys | Use for new signing keys where it fits |
| HSMs | Depends on vendor and firmware | Ask your vendor |
| SSH keys | Hybrid ML-DSA keys in OpenSSH 10.6 and later (IETF draft, not final), see [SSH](ssh.md#authentication-host-keys-user-keys-cas) | Wait for broader support; long-lived SSH CAs are an exception |
| Git commits | Not verified whether Git SSH signing works with the new key types | Wait |
| OpenPGP / GnuPG | Standard published (RFC 9980); GnuPG 2.5 can encrypt with ML-KEM, not sign | Use ML-KEM keys for long-lived encrypted files (this is key exchange, not signing, see [overview](index.md#what-the-problem-is)) |
| Container signing (Sigstore) | No post-quantum support known as of December 2026 | Wait |
| JWT and other tokens | ML-DSA standardised for JOSE/COSE ([RFC 9964](https://datatracker.ietf.org/doc/rfc9964/)) | Low priority, tokens are short-lived |
| Firmware, secure boot | LMS and XMSS standardised | Ask for it when buying devices |

## Public HTTPS certificates

Post-quantum certificates are large, and a whole certificate chain would make every connection noticeably bigger. Browsers are therefore working on a more compact format (Merkle Tree Certificates, [Chrome's plan](https://security.googleblog.com/2026/02/cultivating-robust-and-efficient.html)), with experiments through 2027. Until then, keep your ECDSA certificates. If renewal is automated (ACME), switching later is much easier.

## Firmware and devices

A device you buy in 2027 may run until 2040, and the key that checks its firmware is often built into the hardware. Ask vendors whether their devices can verify firmware signed with LMS, XMSS or ML-DSA, and put it into your purchasing requirements.

## Long-lived documents

Signed contracts, qualified electronic signatures and archived records may need to be verifiable for decades. If you run such a system, put it on the [inventory](inventory.md) and plan to re-timestamp archives with post-quantum algorithms once your trust service provider supports them.
