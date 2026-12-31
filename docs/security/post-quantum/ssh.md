# Post-quantum SSH

Assessed as of **December 2026**. Last reviewed 2026-12-31 (SSH authentication added).

!!! tip "In short"
    OpenSSH has used a post-quantum key exchange by default since version 9.0 (2022). If both ends run OpenSSH 9.0 or newer and nothing in your config or crypto policy overrides the defaults, the key exchange is already post-quantum. Host and user keys are still classical by default; hybrid post-quantum keys exist in OpenSSH 10.6 and later, but most teams should wait (see [authentication](#authentication-host-keys-user-keys-cas)). Check old servers, appliances and SSH implementations other than OpenSSH.

| OpenSSH | Change |
|---|---|
| 9.0 (2022) | `sntrup761x25519-sha512` becomes the default |
| 9.9 (2024) | Adds `mlkem768x25519-sha256`, based on the NIST standard |
| 10.0 (April 2025) | `mlkem768x25519-sha256` becomes the default |
| 10.1 (October 2025) | The client warns when a connection isn't post-quantum |

`sntrup761x25519` and `mlkem768x25519` are both post-quantum hybrids. `mlkem768x25519-sha256` is the better choice where compliance matters. More on the [OpenSSH post-quantum page](https://www.openssh.com/pq.html).

## Checking

What a connection negotiates:

```bash
ssh -v user@host exit 2>&1 | grep 'kex: algorithm'
# debug1: kex: algorithm: mlkem768x25519-sha256
```

What a server offers (as root on the server):

```bash
sshd -T | grep -i kexalgorithms
```

With OpenSSH 10.1 or newer, the client tells you on its own:

```
** WARNING: connection is not using a post-quantum key exchange algorithm.
** This session may be vulnerable to "store now, decrypt later" attacks.
** The server may need to be upgraded. See https://openssh.com/pq.html
```

On the server, OpenSSH 10.6 or newer has the `WarnWeakCrypto` option in `sshd_config`, enabled by default. sshd then logs every client whose key agreement is not post-quantum, which is a cheap way to find old clients for the [inventory](inventory.md).

## Configuration

Usually none is needed. If `sshd_config` or `ssh_config` has an explicit `KexAlgorithms` line, often from a hardening guide, put the post-quantum algorithms first:

```
KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,curve25519-sha256,curve25519-sha256@libssh.org
```

The names without `@openssh.com` need OpenSSH 9.9 or newer; the OpenSSH 9.9 release notes say `sntrup761x25519-sha512` got its IANA-assigned name in that release. On OpenSSH 9.0 to 9.8 use `sntrup761x25519-sha512@openssh.com`. On older versions the line can stop `sshd` or `ssh` from starting. Test with `sshd -t` before reloading, and keep a second session open while you change the server.

## Where it still fails

* OpenSSH older than 8.5 (for example RHEL 8), and systems where a crypto policy disables the algorithms
* Network gear, storage appliances and embedded devices with their own SSH implementation
* Tools with built-in SSH servers, such as Gerrit, or Java libraries like Apache MINA SSHD and JSch. Go's `golang.org/x/crypto/ssh` supports `mlkem768x25519-sha256` from Go 1.24 and lists it first in its default key exchange list

These belong on the [inventory](inventory.md).

## Host keys and user keys

Your Ed25519 and ECDSA keys keep working. A login key only has to resist attack while it's trusted (see [how long a signature has to hold](signing.md#how-long-a-signature-has-to-hold)), so recorded sessions can't be used to log in later. Post-quantum keys are only now arriving in OpenSSH, and they are not mature yet (see the next section).

## Authentication: host keys, user keys, CAs

What exists in released OpenSSH, according to the [release notes](https://www.openssh.org/releasenotes.html) (the [OpenSSH post-quantum page](https://www.openssh.com/pq.html) still says signature support is "in the future", so this page cites the release notes):

| OpenSSH | Change |
|---|---|
| 10.4 (2026-07-06) | Experimental, off by default: composite ML-DSA-44 + Ed25519 signatures. Generate with `ssh-keygen -t mldsa44-ed25519`, enable via `HostKeyAlgorithms` and `PubkeyAcceptedAlgorithms` |
| 10.6 (2026-10-06) | `ssh-mldsa44-ed25519` enabled. The name lost its `@openssh.com` suffix, so keys made with 10.4 must be regenerated |
| 10.6p2 (2026-11-05) | `ssh-mldsa44-ed25519` is allowed as a CA signature algorithm |
| 10.7 (2026-12-28) | Adds `ssh-mldsa87-p384` (ML-DSA-87 + ECDSA P-384) and the `-cert` variants. The default signature preference order now lists the post-quantum hybrids first |

Limits to keep in mind:

* These are **hybrids**: ML-DSA plus a classical algorithm (Ed25519 or ECDSA P-384). A signature is only valid if both parts verify.
* They follow an IETF working-group **draft** (draft-ietf-sshm-composite-sigs), not an RFC. Names and format may still change; 10.6 already renamed one.
* Only OpenSSH to OpenSSH interop is confirmed here. Support in other clients, libraries and network gear is not verified.
* Not verified: whether the new key types appear in the default host key list of every build, and whether Git's SSH signing works with them.

**To try it in a lab:** use OpenSSH 10.6 or newer on both sides, run `ssh-keygen -t mldsa44-ed25519 -f test_key`, and test with a throwaway server (`sshd -t`, second session open). Don't roll it out yet.

**Why most teams should wait:** interop with the rest of your SSH landscape is unclear and the draft can still change. A normal login key only has to hold while it's trusted, so a classical key is acceptable for now.

**The exception:** long-lived SSH CA keys and host keys that clients pin for years. A signing key only has to resist attack for as long as anything still trusts it, and these are trusted for a long time, so they must resist forgery that long. If you run an SSH CA, plan its migration; see the [signing principle](signing.md#how-long-a-signature-has-to-hold).
