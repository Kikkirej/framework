# Post-quantum SSH

Assessed as of **December 2026**. Last reviewed 2026-12-28 (fact-check corrections).

!!! tip "In short"
    OpenSSH has used a post-quantum key exchange by default since version 9.0 (2022). If both ends run OpenSSH 9.0 or newer and nothing in your config or crypto policy overrides the defaults, the key exchange is already post-quantum. Host and user keys stay classical for now (see below). Check old servers, appliances and SSH implementations other than OpenSSH.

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

Your Ed25519 and ECDSA keys stay as they are. A login key only has to resist attack while it's trusted (see [how long a signature has to hold](signing.md#how-long-a-signature-has-to-hold)), so recorded sessions can't be used to log in later. OpenSSH has no post-quantum keys yet anyway.
