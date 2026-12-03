# PQC Baselines

Reference for `post-quantum-readiness-audit`, Steps 5 and 7.

## Step 5 — Runtime and library baselines

Compare lockfiles, version pins, and Dockerfiles against these baselines:

| Component | Baseline PQC Support | Blocker Note |
| :--- | :--- | :--- |
| **OpenSSL** | `>= 3.5` (native ML-KEM/ML-DSA/SLH-DSA, TLS 1.3 `X25519MLKEM768`) | Older versions lack native PQC |
| **Go** | `>= 1.24` (`crypto/mlkem`, default `X25519MLKEM768` in TLS 1.3) | Older Go lacks stdlib hybrid KEX |
| **OpenSSH** | `>= 9.9` (`mlkem768x25519-sha256`; default in `10.0`) | `9.0`–`9.8` default to `sntrup761x25519` (hybrid PQ, not NIST); only below `9.0` is classical |
| **Rust (`rustls`)** | `rustls >= 0.23` with the **`aws-lc-rs`** provider | `ring` lacks ML-KEM hybrid TLS. Check which provider is installed at startup (`install_default()`, crate features such as reqwest `rustls-tls` or tonic `tls-ring`), not just whether `aws-lc-rs` is in the lockfile |
| **Node / Python** | Linked OpenSSL / `cryptography` (see the OpenSSL row) | Check the container base OS's OpenSSL too |
| **gRPC runtimes** (grpcio, grpc-java, …) | Bundle their own TLS stack (often BoringSSL); Go's `google.golang.org/grpc` uses Go stdlib `crypto/tls` | For bundled stacks, the OS OpenSSL doesn't decide their key exchange; check the bundled version or a ClientHello capture, otherwise `unknown` |
| **Managed load balancers / CDNs** | Set by the provider | Probe them with the Step 6 live check instead of marking `unknown` |
| **JVM** | Algorithms: Java `>= 24` (JEP 496 ML-KEM, JEP 497 ML-DSA) or BouncyCastle `>= 1.79` | These add the **algorithms only, not hybrid TLS 1.3 key exchange**. Check whether the JDK in use offers `X25519MLKEM768` in TLS before marking JVM TLS mitigated; otherwise mark it `unknown` |
| **age** (`filippo.io/age`) | `>= 1.3.0` (`age1pq1…` hybrid `MLKEM768-X25519`) | Classic `age1…` (X25519) and `ssh-` recipients remain classical even on `>= 1.3.0`; check what key types are actually accepted or generated |

**Before claiming "Already mitigated":** client-side hybrid PQ TLS support (such
as Go ≥ 1.24's default `X25519MLKEM768`) only takes effect when the remote peer
also supports TLS 1.3 + hybrid KEX, and only if runtime flags (e.g., `GODEBUG`)
don't disable it. List legacy TLS 1.2 peers (e.g., older SMTP or DB servers) as
caveats rather than claiming full mitigation.

## Step 7 — PQ artifact sizes

PQ artifacts are **tens to hundreds of times larger** than their classical
equivalents. For comparison, Ed25519 has a 32 B public key and a 64 B signature.

| Algorithm | Public key | Ciphertext / signature |
| :--- | ---: | ---: |
| `ML-KEM-768` | 1,184 B | 1,088 B ciphertext |
| `ML-DSA-65` | 1,952 B | 3,309 B signature |
| `SLH-DSA` | 32–64 B | about 7.8–50 KB signature, depending on the parameter set |

Useful limits to check against: browser cookies `4 KB` (a single
ML-DSA-signed JWT can exceed it), common proxy header defaults `8 KB`, and the
Kubernetes termination log `4 KiB`.
