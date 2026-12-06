# Other languages and runtimes

Assessed as of **December 2026**. The JVM has its own page: [Java](java.md).

!!! tip "In short"
    It depends on the TLS library. Go and Node.js do post-quantum key exchange by default in current versions. Python, .NET and most command-line tools follow the system's OpenSSL, so updating the system is enough.

| Runtime | Hybrid key exchange by default | New algorithms in code |
|---|---|---|
| Go | Yes, since Go 1.24 | `crypto/mlkem` (1.24), `crypto/mldsa` (1.27) |
| Node.js | Yes, with the bundled OpenSSL 3.5 (Node.js 24.5 and later) | Through `crypto` |
| Python | Follows the system OpenSSL | `cryptography` package |
| .NET | Follows the operating system | `MLKem`, `MLDsa`, `SlhDsa` since .NET 10 |
| Rust (rustls) | Available with the default aws-lc-rs provider | Through aws-lc-rs |
| Java | JDK 27 and later, see [Java](java.md) | JDK 24 and later |

## Go

Since Go 1.24, `crypto/tls` uses `X25519MLKEM768` whenever `CurvePreferences` is empty. That covers a lot of cloud software at once: Traefik, Kubernetes, Prometheus, Caddy and most CLIs written in Go. If your code sets `CurvePreferences`, add `tls.X25519MLKEM768` at the front or remove the setting.

## Node.js

Node.js ships its own OpenSSL. Check it with `node -p process.versions.openssl`. If you set the `ecdhCurve` option, include `X25519MLKEM768`.

## Python

The `ssl` module uses the OpenSSL that Python was built against. Check with `python3 -c 'import ssl; print(ssl.OPENSSL_VERSION)'`. With OpenSSL 3.5 there's nothing to do. Avoid `set_ecdh_curve()`: it accepts only one curve and replaces the default list.

## .NET

TLS in `HttpClient` and `SslStream` uses the operating system's TLS (Windows, or OpenSSL on Linux), so it follows the OS version. .NET 10 also has classes for ML-KEM and ML-DSA, see [Microsoft's overview](https://devblogs.microsoft.com/dotnet/post-quantum-cryptography-in-dotnet/).

## Rust

rustls with the default aws-lc-rs provider supports `X25519MLKEM768`. Whether it's preferred depends on the version and the `prefer-post-quantum` feature, see the [rustls defaults](https://docs.rs/rustls/latest/rustls/manual/_05_defaults/index.html). The `ring` provider doesn't support it.
