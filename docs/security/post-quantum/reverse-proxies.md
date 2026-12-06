# Post-quantum TLS in reverse proxies

Assessed as of **December 2026**.

!!! tip "In short"
    With a current version (nginx or Apache httpd on OpenSSL 3.5, Traefik built with Go 1.24 or newer), post-quantum key exchange is on by default. The usual reason it isn't: an old curve list in the configuration. Your existing certificates stay as they are.

Two rules apply to all three proxies:

1. The TLS library has to be new enough: OpenSSL 3.5 for nginx and httpd, Go 1.24 for Traefik.
2. No old curve list may override the defaults. Configs copied from hardening guides often set something like `X25519:prime256v1:secp384r1`, and that removes the hybrid again.

Hybrid key exchange only exists in TLS 1.3. TLS 1.2 clients keep working as before.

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
        - SecP256r1MLKEM768
        - X25519
        - CurveP256
```

On Kubernetes, the same goes into a `TLSOption` named `default`. Traefik logs a warning when the list has no post-quantum group. See the [Traefik TLS documentation](https://doc.traefik.io/traefik/security/tls-algorithms/).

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

```bash
openssl s_client -connect www.example.com:443 -groups X25519MLKEM768 </dev/null 2>/dev/null \
  | grep -i 'group'
# Negotiated TLS1.3 group: X25519MLKEM768
```

More ways to check are on the [OpenSSL](openssl.md#testing-a-server) page. If your traffic passes a cloud load balancer or CDN first, see [cloud and Kubernetes](cloud-kubernetes.md).

## The connection to your backends

If the proxy talks TLS to your backends, that connection follows the same rules. Traefik, nginx and httpd use their library defaults there too. For Java backends it depends on the JDK version, see [Java](java.md).

## Databases and message brokers

These follow the same pattern: the TLS library and the configuration decide.

* PostgreSQL 18: `ssl_groups = 'X25519MLKEM768:X25519:prime256v1'` with OpenSSL 3.5. Older versions can't use hybrid groups.
* MySQL has a [post-quantum TLS section](https://dev.mysql.com/doc/refman/en/post-quantum-crytpography-ssl.html) in its manual. MariaDB, Redis and Valkey follow their OpenSSL.
* Kafka, Elasticsearch and other Java-based servers need JDK 27 or later.

To check PostgreSQL: `openssl s_client -connect db:5432 -starttls postgres -groups X25519MLKEM768`.
