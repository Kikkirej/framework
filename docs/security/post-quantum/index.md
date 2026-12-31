# Post-quantum cryptography

Assessed as of **December 2026**. Last reviewed 2026-12-31 (SSH authentication added).

!!! tip "In short"
    * According to NIST, BSI and others, the quantum threat is to public-key cryptography (RSA, Diffie-Hellman and elliptic curves, used for key exchange and signatures); AES-256 and SHA-2/SHA-3 remain the recommended choices. The AI-lab findings name no algorithms, so this assessment may be revisited.
    * The first step is small: keep OpenSSL, OpenSSH, Go and your Java runtime up to date, and make sure no old configuration switches off their post-quantum defaults.
    * Most certificates and signatures can wait until CAs and browsers support the new algorithms. Exceptions: firmware, devices you buy now, long-lived root keys, and documents that must stay verifiable for years (see [signing](signing.md#how-long-a-signature-has-to-hold)).
    * Start the inventory now. Finding every place that uses public-key crypto takes longer than the changes themselves.

Everyone is talking about post-quantum cryptography, but rarely about what it means for a normal team. This section tries to answer that: what changes, what you can do this week, and what can wait.

## What the problem is

Secure connections use two kinds of cryptography. Public-key cryptography (RSA, elliptic curves) agrees on a key and proves who you are. Symmetric cryptography (AES) then encrypts the data with that key.

A large quantum computer could break the public-key part. According to NIST, BSI and others, the quantum threat is to public-key cryptography; AES-256 and SHA-2/SHA-3 remain the recommended choices. The AI-lab findings (see below) name no algorithms, so this assessment may be revisited. Your disk encryption and encrypted backups are fine with AES-256, as long as their keys aren't exchanged or wrapped with RSA or elliptic curves.

So "post-quantum migration" means replacing key exchange and signatures with new algorithms. They are standardised and already built into current software. See [algorithms](algorithms.md).

### Harvest now, decrypt later

No publicly known quantum computer can break RSA today, and estimates for when one might exist vary a lot. Key exchange still matters now, because someone could record encrypted traffic today and decrypt it later. That matters mainly for data that must stay secret for many years: health data and trade secrets, but just as much long-lived credentials such as API tokens, service account keys and passwords that stay valid for years.

Signatures have this problem much less, because recorded traffic doesn't help someone forge a signature later. They can mostly come later, except for things that stay trusted for a long time, like firmware and root keys. The principle is explained once on the [signing page](signing.md#how-long-a-signature-has-to-hold).

A simple rule of thumb: add how long your data must stay secret to how long your migration will take. The longer that sum, the earlier you should start.

## Why everyone is talking about it now

The timelines from NIST, BSI and the EU (below) were set years ago. The topic got louder in December 2026: the NSA advised a faster move to post-quantum cryptography (the advice is addressed to owners and vendors of National Security Systems), and OpenAI and Anthropic published a [joint statement](https://www.anthropic.com/news/joint-statement-cryptography) saying their AI models had found weaknesses in some of the classical cryptography that protects the internet. They don't say which algorithms are affected. They do say it's no immediate threat and the new post-quantum standards aren't affected. For separate research papers on the maths behind the new standards, a panel's initial assessment was that the attack needs far more compute than is available. ([Summary by The Hacker News](https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html))

The details of the findings aren't public, so they can't be checked independently. You don't need them to make the decision, though. Changing cryptography takes time: updates, vendors, partners, devices. Starting early means you can do it calmly.

## Timelines

| Who | Key dates |
|---|---|
| NIST (US) | Standards for ML-KEM, ML-DSA and SLH-DSA final since August 2024. RSA and elliptic curves deprecated after 2030, disallowed after 2035 ([NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final), final, published 2026-10-27) |
| EU | Start by **end of 2026**, critical systems by end of 2030, everything else by 2035 ([roadmap](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography)) |
| BSI (Germany) | Post-quantum key exchange in hybrid mode with classical algorithms. Classical-only key exchange to end around 2030/2031, according to coverage of the 2026 edition of [TR-02102-1](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/Technische-Richtlinien/TR-nach-Thema-sortiert/tr02102/tr02102_node.html) |
| NCSC (UK) | Planning by 2028, most important systems by 2031, everything by 2035 ([timelines](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines)) |

The end-of-2026 milestone means "have started": an inventory, a plan, and the easy changes done.

## What it means in practice

```mermaid
graph TD
    start["Where do I use public-key crypto?"]
    tls["TLS: websites, APIs, services"]
    cloud["Cloud load balancers,<br/>Kubernetes"]
    vpn["VPN"]
    ssh["SSH"]
    sig["Certificates, signing"]
    rest["Data at rest (AES)"]

    start --> tls
    start --> cloud
    start --> vpn
    start --> ssh
    start --> sig
    start --> rest

    tls --> tlsdo["Now: update, check config"]
    cloud --> clouddo["Now: check defaults per service"]
    vpn --> vpndo["Now: update, small config change"]
    ssh --> sshdo["Usually already PQ, verify old servers"]
    sig --> sigdo["Mostly later, but not firmware or root keys"]
    rest --> restdo["Fine with AES-256, if keys aren't wrapped with RSA/EC"]
```

* TLS is the main task, and mostly an update. OpenSSL 3.5 and later and Go 1.24 and later use the hybrid key exchange `X25519MLKEM768` by default. Java needs JDK 27 or later, or a vendor backport (see [Java](java.md)). See [reverse proxies](reverse-proxies.md), [Java](java.md) and [other languages](languages.md).
* Managed load balancers and service meshes each have their own defaults. See [cloud and Kubernetes](cloud-kubernetes.md).
* VPNs carry a lot of internal traffic, and the fix differs per VPN type. See [VPN](vpn.md).
* SSH has used post-quantum key exchange by default since OpenSSH 9.0. Check old servers. Hybrid post-quantum host and user keys exist in OpenSSH 10.6 and later but are draft-based; most teams should wait. See [SSH](ssh.md).
* Most certificates and signatures can wait, except for firmware, devices you buy now, long-lived root keys and documents that must stay verifiable for years. See [signing](signing.md).

## Getting started

1. Make an inventory of where you use public-key crypto ([how](inventory.md)).
2. Sort it by how long the data must stay secret and how hard the system is to change.
3. Update OpenSSL, OpenSSH and runtimes, and remove old curve lists from configs.
4. Check that the hybrid key exchange is actually used ([OpenSSL](openssl.md#testing-a-server)).
5. Ask vendors and cloud providers for their post-quantum plans.
6. Look at it again once a year.
