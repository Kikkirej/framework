# Post-quantum in Java

Assessed as of **December 2026**.

!!! tip "In short"
    JDK 27 and later use hybrid post-quantum key exchange in TLS by default. On JDK 21 or 25, TLS stays classical, but incoming traffic usually ends at a proxy anyway. ML-KEM and ML-DSA are available in code since JDK 24.

## Where TLS actually happens

For a typical Spring Boot service, what matters most is where each TLS connection ends:

* Incoming traffic usually ends at a reverse proxy, ingress controller or load balancer. Enable it there, see [reverse proxies](reverse-proxies.md).
* Traffic inside a cluster may go through a service mesh with its own TLS, see [cloud and Kubernetes](cloud-kubernetes.md).
* Outgoing calls from your application (REST clients, JDBC drivers, Kafka clients, OAuth) use the JDK's TLS. These stay classical until you run JDK 27 or later. The servers you connect to need support too, see [databases and message brokers](reverse-proxies.md#databases-and-message-brokers).

## Hybrid TLS

| JDK | Post-quantum support |
|---|---|
| 24 | ML-KEM ([JEP 496](https://openjdk.org/jeps/496)) and ML-DSA ([JEP 497](https://openjdk.org/jeps/497)) in code |
| 25 (LTS) | Same as 24 |
| 27 | Hybrid TLS key exchange `X25519MLKEM768`, preferred by default ([JEP 527](https://openjdk.org/jeps/527)) |

JDK 27 isn't an LTS release. The next LTS with hybrid TLS will be JDK 29 (September 2027). On JDK 21 or 25, [Bouncy Castle](https://www.bouncycastle.org/)'s TLS provider supports the hybrid, but swapping the TLS provider in a Spring Boot app needs careful testing.

On JDK 27 nothing needs to be configured. To set the list explicitly:

```bash
java -Djdk.tls.namedGroups="X25519MLKEM768,x25519,secp256r1" -jar app.jar
```

!!! warning
    Check start scripts, Dockerfiles and Helm charts for an existing `jdk.tls.namedGroups`. An old list without `X25519MLKEM768` switches the hybrid off.

## ML-KEM in code

```java
KeyPairGenerator kpg = KeyPairGenerator.getInstance("ML-KEM");
kpg.initialize(NamedParameterSpec.ML_KEM_768);
KeyPair receiver = kpg.generateKeyPair();

// sender: only needs the receiver's public key
KEM kem = KEM.getInstance("ML-KEM");
KEM.Encapsulated enc = kem.newEncapsulator(receiver.getPublic()).encapsulate();
SecretKey senderKey = enc.key();
byte[] ciphertext = enc.encapsulation();   // send this to the receiver

// receiver
SecretKey receiverKey = kem.newDecapsulator(receiver.getPrivate()).decapsulate(ciphertext);
```

Both sides now have the same key, which you'd use (after a key derivation function such as HKDF) for AES.

## ML-DSA in code

```java
KeyPairGenerator kpg = KeyPairGenerator.getInstance("ML-DSA");
kpg.initialize(NamedParameterSpec.ML_DSA_65);
KeyPair kp = kpg.generateKeyPair();

Signature signer = Signature.getInstance("ML-DSA");
signer.initSign(kp.getPrivate());
signer.update(data);
byte[] signature = signer.sign();

Signature verifier = Signature.getInstance("ML-DSA");
verifier.initVerify(kp.getPublic());
verifier.update(data);
boolean valid = verifier.verify(signature);
```

`keytool` can create ML-DSA keys as well:

```bash
keytool -keystore pq.p12 -storepass changeit -genkeypair -alias mldsa \
  -keyalg ML-DSA -groupname ML-DSA-65 -dname "CN=pq-test"
```

For Go, .NET, Node.js, Python and Rust see [other languages](languages.md).
