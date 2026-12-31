# Post-quantum VPNs

Assessed as of **December 2026**. Last reviewed 2026-12-28 (fact-check corrections).

!!! tip "In short"
    VPN tunnels carry a lot of internal traffic, so they're worth doing early. IPsec needs an update and a configuration line. OpenVPN 2.7 with OpenSSL 3.5 only needs the update, not a configuration line. WireGuard needs a pre-shared key or an add-on.

The data inside the tunnel is encrypted with AES or ChaCha20. According to NIST, BSI and others, these remain the recommended choices; the AI-lab findings name no algorithms, so this assessment may be revisited (see the [overview](index.md#what-the-problem-is)). What changes is the key exchange that sets up the tunnel.

## IPsec (IKEv2)

IKEv2 can do several key exchanges in a row and combine the results ([RFC 9370](https://datatracker.ietf.org/doc/rfc9370/)). ML-KEM is added as an extra exchange after the classical one. strongSwan supports this since version 6.0. In `swanctl.conf`, the extra exchange is added with `ke1_`:

```
connections {
    site-b {
        proposals = aes256gcm16-prfsha384-x25519-ke1_mlkem768, aes256gcm16-prfsha384-x25519
        children {
            net {
                esp_proposals = aes256gcm16-x25519-ke1_mlkem768, aes256gcm16
            }
        }
        # remote_addrs, local, remote ... as before
    }
}
```

The second proposal is the fallback for peers that don't support ML-KEM yet. Remove it once both sides are updated. `swanctl --list-sas` shows what was negotiated. Use ML-KEM as the additional exchange (`ke1_`) and not as the first one, because the larger messages can otherwise run into MTU problems. All keywords are in the [strongSwan documentation](https://docs.strongswan.org/docs/latest/config/proposals.html).

For commercial firewalls, ask the vendor about ML-KEM support. If a partner runs the other end of a tunnel, talk to them early.

## WireGuard

WireGuard has no post-quantum key exchange yet. It has always had an optional pre-shared key that is mixed into the handshake, and that protects the tunnel as long as the key stays secret and was never sent over a classical channel:

```bash
wg genpsk > peer-a-b.psk
```

```ini
[Peer]
PublicKey = ...
PresharedKey = <content of peer-a-b.psk>
AllowedIPs = 10.0.0.2/32
```

Distribute the key over a channel that is itself post-quantum (for example SSH with OpenSSH 9.0 or newer), keep it out of plaintext repositories, and rotate it regularly. A static key that is never rotated exposes all past and future tunnel traffic if it leaks. Rosenpass (below) automates exactly this. `wg show` tells you whether a pre-shared key is set.

To get a real post-quantum key exchange, [Rosenpass](https://rosenpass.eu/) runs next to WireGuard and replaces the pre-shared key every two minutes. Mesh VPN products built on WireGuard (NetBird, Tailscale and others) are adding the same idea; check their documentation.

## OpenVPN

OpenVPN sets up its tunnel with TLS. OpenVPN 2.7 built with OpenSSL 3.5 uses the hybrid `X25519MLKEM768` by default. To set it explicitly, on server and client:

```
tls-groups X25519MLKEM768:X25519:secp384r1
```

As with the [reverse proxies](reverse-proxies.md), an old `tls-groups` line without an ML-KEM group switches it off. Appliances with OpenVPN built in (OPNsense, pfSense, OpenVPN Access Server) have their own settings.
