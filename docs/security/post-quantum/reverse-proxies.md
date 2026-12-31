# Post-quantum TLS in reverse proxies

Assessed as of **December 2026**. Last reviewed 2026-12-28 (fact-check corrections).

!!! tip "In short"
    With a current version (nginx or Apache httpd on OpenSSL 3.5, Traefik built with Go 1.24 or newer, which current Traefik v3 releases are), post-quantum key exchange is on by default. The usual reason it isn't: an old curve list in the configuration. Your existing certificates stay as they are.

Two rules apply to all three proxies:

1. The TLS library has to be new enough: OpenSSL 3.5 for nginx and httpd, Go 1.24 for Traefik.
2. No old curve list may override the defaults. Configs copied from hardening guides often set something like `X25519:prime256v1:secp384r1`, and that removes the hybrid again.

Hybrid key exchange only exists in TLS 1.3. TLS 1.2 clients keep working as before, but they stay classical. If much of your traffic still uses TLS 1.2, measure it, and plan to drop TLS 1.2 where you can.

## Traefik

Traefik uses Go's TLS, so OpenSSL plays no role. Current Traefik v3 releases already negotiate `X25519MLKEM768` if you haven't set `curvePreferences`.

If you have set it, put the hybrid groups first:

```yaml
# dynamic configuration
tls:
  options:
    default:
      minVersion: VersionTLS12
      curvePreferences:
        - X25519MLKEM768
        - X25519
        - CurveP256
```

`SecP256r1MLKEM768` and `SecP384r1MLKEM1024` can be added to the list only with a Traefik built with Go 1.26 or newer. On Kubernetes, the same goes into a `TLSOption` named `default`. According to the Traefik documentation, Traefik logs a warning for every TLS option that doesn't allow only TLS 1.3 and post-quantum key exchanges. See the [Traefik TLS documentation](https://doc.traefik.io/traefik/security/tls-algorithms/).

## nginx

Check which OpenSSL nginx was built with:

```bash
nginx -V 2>&1 | grep -i openssl
```

With OpenSSL 3.5 and no `ssl_ecdh_curve` set, nginx already prefers the hybrid. If you set the directive, include it:

```nginx
ssl_protocols   TLSv1.2 TLSv1.3;
ssl_ecdh_curve  X25519MLKEM768:X25519:prime256v1:secp384r1;
```

With an older OpenSSL, nginx refuses to start with this line. Images based on Debian 13 work out of the box.

## Apache httpd

Check the OpenSSL version with `apachectl -V | grep -i openssl` or in the startup log. Without explicit settings, httpd uses OpenSSL's defaults, which include the hybrid in 3.5. To set it explicitly:

```apache
SSLProtocol -all +TLSv1.2 +TLSv1.3
SSLOpenSSLConfCmd Groups X25519MLKEM768:X25519:secp256r1:secp384r1
```

Older configs often have `SSLOpenSSLConfCmd Curves ...` with a classical list. `Curves` and `Groups` are the same setting, so replace or extend it.

## Checking the result

Use the test on the [OpenSSL](openssl.md#testing-a-server) page: `Negotiated TLS1.3 group: X25519MLKEM768` means it works. If your traffic passes a cloud load balancer or CDN first, see [cloud and Kubernetes](cloud-kubernetes.md).

## The connection to your backends

If the proxy talks TLS to your backends, that connection follows the same rules. Traefik, nginx and httpd use their library defaults there too. For Java backends it depends on the JDK version, see [Java](java.md).

## Databases and message brokers

These follow the same pattern: the TLS library and the configuration decide.

* PostgreSQL 18: `ssl_groups = 'X25519MLKEM768:X25519:prime256v1'` with OpenSSL 3.5. Older versions can't use hybrid groups.
* MySQL has a [post-quantum TLS section](https://dev.mysql.com/doc/refman/en/post-quantum-crytpography-ssl.html) in its manual. For MariaDB, Redis and Valkey no documentation was checked; they use the TLS library they were built with, so OpenSSL 3.5 is the prerequisite.
* Kafka, Elasticsearch and other Java-based servers need upstream JDK 27 or later, a vendor backport (see [Java](java.md)) or a [Bouncy Castle](https://www.bouncycastle.org/) TLS provider.

P-256 has different names per software: `prime256v1` = `secp256r1` = `CurveP256`.

To check PostgreSQL: `openssl s_client -connect db:5432 -starttls postgres -groups X25519MLKEM768`.
