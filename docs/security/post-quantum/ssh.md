# Post-quantum SSH

Assessed as of **December 2026**.

!!! tip "In short"
    OpenSSH has used a post-quantum key exchange by default since version 9.0 (2022). If both ends run a current OpenSSH, you're done. Check old servers, appliances and SSH implementations other than OpenSSH.

| OpenSSH | Change |
|---|---|
| 9.0 (2022) | `sntrup761x25519-sha512` becomes the default |
| 9.9 (2024) | Adds `mlkem768x25519-sha256`, based on the NIST standard |
| 10.0 (April 2025) | `mlkem768x25519-sha256` becomes the default |
| 10.1 (October 2025) | The client warns when a connection isn't post-quantum |

Both are fine. `mlkem768x25519-sha256` is the better choice where compliance matters. More on the [OpenSSH post-quantum page](https://www.openssh.com/pq.html).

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

Test with `sshd -t` before reloading, and keep a second session open while you change the server.

## Where it still fails

* OpenSSH older than 8.5 (for example RHEL 8), and systems where a crypto policy disables the algorithms
* Network gear, storage appliances and embedded devices with their own SSH implementation
* Tools with built-in SSH servers, such as Gerrit, or Java libraries like Apache MINA SSHD and JSch. Go's SSH library supports it from Go 1.24, but it must be enabled

These belong on the [inventory](inventory.md).

## Host keys and user keys

Your Ed25519 and ECDSA keys stay as they are. A key only has to be secure at the moment you log in, so recorded sessions can't be used to log in later. OpenSSH has no post-quantum keys yet anyway.
