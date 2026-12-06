# Security

Security shows up all over this site as a cross-cutting concern (see [chapter 7 of the CPSA series](../Architecture/ISAQB-CPSA/07-cross-cutting-concerns.md)) and in operational topics like [authentication in SaaS operations](../saas-ops/authentication.md). This section is for topics big enough to need their own pages.

## Topics

* [Post-quantum cryptography](post-quantum/index.md): what the move away from RSA and elliptic curves means in practice, and what you can do now
    * [Finding what to migrate](post-quantum/inventory.md): the inventory, scanning and config checks
    * [Algorithms](post-quantum/algorithms.md): ML-KEM, ML-DSA, SLH-DSA and the other names you will run into
    * [OpenSSL](post-quantum/openssl.md): generating keys and certificates, testing servers
    * [Java](post-quantum/java.md): the JDK APIs and hybrid TLS
    * [Other languages](post-quantum/languages.md): Go, .NET, Node.js, Python, Rust
    * [Reverse proxies](post-quantum/reverse-proxies.md): Traefik, nginx and Apache httpd, databases and brokers
    * [Cloud and Kubernetes](post-quantum/cloud-kubernetes.md): managed load balancers, ingress, service meshes
    * [VPN](post-quantum/vpn.md): IPsec, WireGuard, OpenVPN
    * [SSH](post-quantum/ssh.md): OpenSSH key exchange
    * [Signing](post-quantum/signing.md): certificates, code signing, tokens, firmware
