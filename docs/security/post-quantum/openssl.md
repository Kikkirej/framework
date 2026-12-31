# Post-quantum with OpenSSL

Assessed as of **December 2026**. Last reviewed 2026-12-28 (fact-check corrections).

!!! tip "In short"
    OpenSSL 3.5 or newer supports the post-quantum algorithms and uses the hybrid `X25519MLKEM768` by default. Use it to check your servers and to try ML-DSA certificates.

## Check your version

```bash
openssl version
```

OpenSSL 3.5 (April 2025) is a long-term support release, supported until 2030 ([OpenSSL release policy](https://openssl-library.org/policies/releasestrategy/)). Debian 13 ships it. Many other distributions still have 3.0 (Ubuntu 24.04, for example). A current Alpine or Debian container is the quickest way to get it.

!!! note
    Your web server or proxy uses the OpenSSL it was built against, which isn't necessarily the `openssl` command on your path. See [reverse proxies](reverse-proxies.md) for how to check.

## Testing a server

```bash
openssl s_client -connect example.com:443 -groups X25519MLKEM768 </dev/null 2>/dev/null \
  | grep -i 'group'
```

If the server supports it, you see `Negotiated TLS1.3 group: X25519MLKEM768`. If the handshake fails, the server doesn't support it, doesn't speak TLS 1.3, or can't be reached.

`curl` built against OpenSSL 3.5 shows it too:

```bash
curl -sv -o /dev/null https://example.com 2>&1 | grep 'SSL connection'
# * SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 / X25519MLKEM768 / id-ecPublicKey
```

In Chrome and Firefox, the security tab of the developer tools shows the key exchange.

## Certificates

Public CAs don't issue post-quantum certificates yet, so keep using your current ECDSA or RSA certificates on public servers. Post-quantum key exchange works with them. For an internal test CA or a lab server you can create an ML-DSA certificate:

```bash
openssl genpkey -algorithm ML-DSA-65 -out mldsa65.key
openssl req -x509 -new -key mldsa65.key -out mldsa65.crt -days 365 \
  -subj "/CN=pq-test.example.internal"
```

A certificate signing request works the same way:

```bash
openssl req -new -key mldsa65.key -out mldsa65.csr -subj "/CN=service.example.internal"
```

## A test server

```bash
openssl s_server -accept 4433 -cert mldsa65.crt -key mldsa65.key \
  -groups X25519MLKEM768 -www
```

Connect with `openssl s_client -connect localhost:4433` from a second terminal. That's a post-quantum (hybrid) key exchange with an ML-DSA certificate: ML-KEM together with X25519 for the key exchange, ML-DSA for the certificate.

Next steps: [reverse proxies](reverse-proxies.md) for real servers, [Java](java.md) for the application side.
