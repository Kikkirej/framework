# Finding what to migrate

Assessed as of **December 2026**. Last reviewed 2026-12-28 (fact-check corrections).

!!! tip "In short"
    Make a list of where your systems use public-key crypto, and sort it by how long the data must stay secret. Scripts and a few search patterns get you most of the way. A spreadsheet is enough.

This is step 1 of [getting started](index.md#getting-started). The changes themselves are often small. Finding all the places is the work.

## What goes on the list

* TLS endpoints you serve, and TLS connections your applications open
* SSH, including network devices and Git servers
* VPNs
* Certificates and the CAs that issue them
* Signing: code, containers, documents, firmware
* Keys in HSMs or cloud KMS, and backup keys wrapped with RSA
* Devices and appliances you can't update yourself

Then sort by two questions: how long must the data stay secret, and how hard is the system to change?

## Checking TLS endpoints

This loop needs OpenSSL 3.5 (see [OpenSSL](openssl.md)) and checks a list of hosts. It first checks that the host answers TLS at all, and only then asks for the hybrid group, so an unreachable host isn't reported as classical:

```bash
while read -r host; do
  if ! timeout 10 openssl s_client -connect "$host:443" -servername "$host" \
         </dev/null >/dev/null 2>&1; then
    echo "$host no connection"
  elif timeout 10 openssl s_client -connect "$host:443" -servername "$host" \
         -groups X25519MLKEM768 </dev/null 2>/dev/null | grep -q 'X25519MLKEM768'; then
    echo "$host post-quantum"
  else
    echo "$host classical"
  fi
done < hosts.txt
```

This shows what the server accepts, not what browsers get: a server can accept the hybrid and still prefer a classical group when a client offers both. To see what a browser gets, use the browser's security tab, or a plain `s_client` without `-groups` (see [OpenSSL](openssl.md#testing-a-server)).

For a detailed report on a single server, use [testssl.sh](https://github.com/testssl/testssl.sh). Check the release notes of your version to see whether it knows the hybrid group; older versions may report the server as classical.

Outgoing connections from your applications don't show up in a scan. For those, check the TLS library or runtime version (see [Java](java.md) and [other languages](languages.md)). Your SBOM, if you have one, lists them.

## Checking SSH

`ssh -v` shows the key exchange per host (see [SSH](ssh.md#checking)). [ssh-audit](https://github.com/jtesta/ssh-audit) checks whole networks.

## Finding configuration that switches it off

Current software does post-quantum key exchange by default. When it doesn't, there's usually an old curve list somewhere. Search your repositories, Helm charts and server configs:

```bash
grep -rnE 'ssl_ecdh_curve|SSLOpenSSLConfCmd +(Curves|Groups)|curvePreferences|CurvePreferences|jdk\.tls\.namedGroups|KexAlgorithms|tls-groups|ecdhCurve|ssl_groups' .
```

In a TLS setting, a list without an `MLKEM` group switches the hybrid key exchange off. For SSH, look for `mlkem768x25519` or `sntrup761x25519` in the list instead. The patterns cover the usual places, but not everything: also check `openssl.cnf`, system crypto policies and proxies not listed here (for example HAProxy `curves` and Envoy `ecdh_curves`).

## Writing it down

A table like this is enough to start:

| System | Use | Algorithm today | Software / version | Data must stay secret for | Owner | Next step |
|---|---|---|---|---|---|---|
| api.example.com | TLS (inbound) | X25519, ECDSA cert | Traefik 3.x | 10 years | Platform team | Already hybrid, verify |
| backup job | Key wrapping | RSA-3072 | Vendor appliance | 10 years | Ops | Ask vendor |
| build pipeline | Container signing | ECDSA P-256 | cosign | Until image is retired | Dev team | Wait for support |

If you need a standard format, CycloneDX has one for this (the cryptographic bill of materials, [CBOM](https://cyclonedx.org/capabilities/cbom/)). Update the list about once a year.
