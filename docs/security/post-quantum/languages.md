# Other languages and runtimes

Assessed as of **December 2026**. Last reviewed 2026-12-28 (fact-check corrections). The JVM has its own page: [Java](java.md).

!!! tip "In short"
    It depends on the TLS library. Go (1.24+) and Node.js (24.5+) do post-quantum key exchange by default. Python, .NET and most command-line tools follow the OpenSSL they were built against or the operating system, so updating that is enough.

| Runtime | Hybrid key exchange by default | New algorithms in code |
|---|---|---|
| Go | Yes, since Go 1.24 | `crypto/mlkem` (1.24), `crypto/mldsa` (1.27) |
| Node.js | Yes, inherited from OpenSSL 3.5 (Node.js 24.5 and later) | Through `crypto` |
| Python | Follows the OpenSSL Python was built against | `cryptography` package (ML-KEM/ML-DSA since 47.0) |
| .NET | Follows the operating system | `MLKem`, `MLDsa`, `SlhDsa` since .NET 10 |
| Rust (rustls) | Depends on version, see below | Through aws-lc-rs |
| Java | JDK 27 and later, see [Java](java.md) | JDK 24 and later |

## Go

Since Go 1.24, `crypto/tls` uses `X25519MLKEM768` whenever `CurvePreferences` is empty. That covers a lot of cloud software at once: Traefik, Kubernetes, Prometheus, Caddy and most CLIs written in Go. Go applies `GODEBUG` defaults based on the `go` line in the `go.mod` of the main module, so a program that declares an older Go version may have the hybrid switched off (setting `tlsmlkem`, see the [Go GODEBUG documentation](https://go.dev/doc/godebug)). Check this if you build the program yourself. If your code sets `CurvePreferences`, add `tls.X25519MLKEM768` at the front or remove the setting.

## Node.js

Node.js ships its own OpenSSL, and the hybrid default comes from OpenSSL 3.5 (Node.js 24.5.0 upgraded to it, see the [release notes](https://nodejs.org/en/blog/release/v24.5.0)). Check it with `node -p process.versions.openssl`. If you set the `ecdhCurve` option, include `X25519MLKEM768`.

## Python

The `ssl` module uses the OpenSSL that Python was built against. Check with `python3 -c 'import ssl; print(ssl.OPENSSL_VERSION)'`. With OpenSSL 3.5 there's nothing to do. Installers from python.org on Windows and macOS bundle their own OpenSSL; which version they contain isn't checked here, so look at the output of the command above. The `cryptography` package has ML-KEM and ML-DSA since version 47.0; builds against OpenSSL 3.5 follow from version 49.0 (see the [changelog](https://cryptography.io/en/latest/changelog/)). Avoid `set_ecdh_curve()`: it accepts only one curve and replaces the default list.

## .NET

TLS in `HttpClient` and `SslStream` uses the operating system's TLS (Windows, or OpenSSL on Linux), so it follows the OS version (on Windows the TLS stack of the installed Windows version, on Linux the system OpenSSL). .NET 10 also has classes for ML-KEM and ML-DSA, see [Microsoft's overview](https://devblogs.microsoft.com/dotnet/post-quantum-cryptography-in-dotnet/).

## Rust

rustls with the default aws-lc-rs provider supports `X25519MLKEM768`. Whether it's preferred depends on the version and the `prefer-post-quantum` feature, see the [rustls defaults](https://docs.rs/rustls/latest/rustls/manual/_05_defaults/index.html). The `ring` provider doesn't support it.
