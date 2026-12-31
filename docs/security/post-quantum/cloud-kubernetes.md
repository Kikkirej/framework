# Cloud load balancers and Kubernetes

Assessed as of **December 2026**. Last reviewed 2026-12-28 (fact-check corrections).

!!! tip "In short"
    Most cloud providers and CDNs now do post-quantum key exchange by default for connections from clients. The AWS load balancers (ALB/NLB) are the exception: there you choose a different security policy. Check the connection to your backends separately.

Often TLS doesn't end at your own proxy but at a CDN, a cloud load balancer or an ingress controller. Each hop has its own settings:

```mermaid
graph LR
    client["Browser / client"]
    cdn["CDN / cloud LB"]
    ingress["Ingress / gateway"]
    app["Application"]

    client -- "hop 1" --> cdn
    cdn -- "hop 2" --> ingress
    ingress -- "mesh or direct" --> app
```

## Managed load balancers and CDNs

| Service | Client to edge (hop 1) | Edge to backend (hop 2) |
|---|---|---|
| [Cloudflare](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/) | On by default | Used automatically when the origin supports it |
| [AWS CloudFront](https://aws.amazon.com/about-aws/whats-new/2025/09/amazon-cloudfront-TLS-policy-post-quantum-support) | On by default | Check separately |
| [AWS ALB / NLB](https://aws.amazon.com/about-aws/whats-new/2025/11/network-load-balancers-post-quantum-key-exchange-tls) | Opt-in: choose a security policy with `PQ` in its name | Check separately |
| [Google Cloud load balancing](https://docs.cloud.google.com/load-balancing/docs/post-quantum-tls) | Default from October 2026, can be deferred to October 2027; frontend only | No information published |
| [Azure Front Door](https://docs.azure.cn/en-us/frontdoor/tls-key-exchange-policy) | On in the default policy (the exact date isn't confirmed here) | No information published |
| [Azure App Service](https://azure.github.io/AppService/2026/11/09/post-quantum-tls-app-service-azure-functions.html) | Rolling out since November 2026 | |

As of December 2026 there is no announcement for Azure Application Gateway. To check any of them, see [OpenSSL: testing a server](openssl.md#testing-a-server).

## Kubernetes

Ingress controllers based on nginx or Traefik behave as described on the [reverse proxies](reverse-proxies.md) page. Gateways based on Envoy support `X25519MLKEM768` in current versions.

The Kubernetes control plane (API server, kubelet, `kubectl`) is written in Go and has offered the hybrid by default since it's built with Go 1.24 ([Kubernetes blog](https://kubernetes.io/blog/2025/07/18/pqc-in-k8s/)).

## Service meshes

* [Linkerd](https://linkerd.io/2025/10/31/announcing-linkerd-2.19): post-quantum by default since 2.19 (October 2025).
* Istio: depends on the version. Mesh-internal mTLS differs from gateway TLS, and it's opt-in through a compliance policy in the OpenShift Service Mesh, see for example the [OpenShift Service Mesh docs](https://docs.redhat.com/en/documentation/red_hat_openshift_service_mesh/3.3/html/installing/ossm-pqc-install) and the [CNCF Istio update](https://www.cncf.io/blog/2026/12/18/istio-pqc-update/).

A new proxy version doesn't prove that the hybrid is used. Check what the mesh actually negotiates, for example with `openssl s_client` against a sidecar port or a packet capture.

Your applications behind all this are clients and servers too, see [Java](java.md) and [other languages](languages.md).
