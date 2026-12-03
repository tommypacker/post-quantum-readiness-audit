# Search Patterns

Reference for `post-quantum-readiness-audit`, Steps 2, 3, 4, 5 and 7. Exclude `node_modules`,
`vendor`, `.venv`, `dist`, `build`, `target`, and `.git` from source scans.

## Search-noise guidance (applies to every search)

Run ambiguous short acronyms **case-sensitively** and with word boundaries:
`\bSRP\b`, `\bOPAQUE\b`, `\bDHE?\b`, `\bDSA\b`, `\bECC\b`, `\bKZG\b`,
`\bHPKE\b`. Only count a hit when a crypto import/library or crypto-related
identifier appears in the same file. For example, lowercase `opaque` in
UI/graphics code and `dh` loop variables are not findings. Run the remaining
patterns case-insensitively.

Read the surrounding context of every hit to confirm real usage, and separate
production code from tests and docs.

## Step 2 — Direct cryptographic APIs in source

**Generic patterns (case-insensitive):**
- `\bRSA\b|RSA_|rsa\.|RSAPublicKey|RSAPrivateKey|PKCS1|OAEP|RSA-PSS|PS(256|384|512)|RS(256|384|512)`
- `\bECDSA\b|ECDHE?|EllipticCurve|elliptic|secp256k1|secp(256|384|521)r1|prime256v1|P-(256|384|521)|ES(256|384|512)K?`
- `Ed(25519|448)|EdDSA|X(25519|448)|Curve(25519|448)|ECIES|DiffieHellman|ElGamal|BLS12-381|BN254|alt_bn128|Groth16|SPAKE2`

**Generic patterns (case-sensitive, crypto context required):**
- `\bECC\b|\bDSA\b|\bDHE?\b|\bHPKE\b|\bSRP\b|\bOPAQUE\b|\bKZG\b`

**Ecosystem APIs:**
- **Go:** `crypto/(rsa|ecdsa|ecdh|ed25519|elliptic|dsa|x509|tls)`, `golang.org/x/crypto/(ssh|curve25519|nacl|openpgp)`, `filippo.io/age`, `golang-jwt`, `go-jose`.
- **Python:** `cryptography.hazmat.primitives.asymmetric`, `Crypto(dome)?.PublicKey`, `rsa`, `ecdsa`, `nacl.(signing|public)`, `paramiko`, `jwt`, `authlib`, `ssl.SSLContext`.
- **JS/TS:** `node:crypto` (`generateKeyPair`, `createSign/Verify`, `publicEncrypt/privateDecrypt`, `createECDH`, `diffieHellman`), WebCrypto (`crypto.subtle`), `jsonwebtoken`, `jose`, `node-forge`, `elliptic`, `tweetnacl`, `@noble/(curves|ed25519)`, `openpgp`, `ethers`, `viem`, `@solana/web3.js`, `@simplewebauthn`.
- **Java/Kotlin:** `KeyPairGenerator`, `Signature.getInstance`, `Cipher.getInstance("RSA")`, `KeyAgreement`, BouncyCastle, Nimbus JOSE, `jjwt`, `KeyStore`.
- **C#/.NET:** `RSA.Create`, `RSACryptoServiceProvider`, `ECDsa`, `ECDiffieHellman`, `X509Certificate2`, `SigningCredentials`.
- **Rust:** `rsa`, `p256`, `p384`, `k256`, `secp256k1`, `ed25519-dalek`, `x25519-dalek`, `ring`, `aws-lc-rs`, `rustls`, `openssl`, `rcgen`, `jsonwebtoken`, `age`.
- **Ruby/PHP:** `OpenSSL::PKey::(RSA|EC)`, `openssl_(pkey_new|sign|public_encrypt)`, `sodium_crypto_(sign|box)`, `phpseclib`, `firebase/php-jwt`.
- **C/C++:** OpenSSL/BoringSSL (`EVP_PKEY_(RSA|EC|ED25519|X25519)`, `RSA_`, `EC_KEY_`, `ECDSA_`), `mbedtls_`, `wolfSSL`, libsodium (`crypto_sign_`, `crypto_box_`, `crypto_kx_`).
- **Mobile & WebAuthn:** iOS `SecKeyCreateRandomKey`, `kSecAttrKeyType(RSA|ECSECPrimeRandom)`, `CryptoKit` (`P256`, `Curve25519`); Android `KeyGenParameterSpec` (`KEY_ALGORITHM_RSA|EC`), Secure Enclave; WebAuthn COSE algs `-7`, `-257`, `-8`.

## Step 3 — Protocol extras

- **Signed URLs:** `SignedURL`, `SignedURLOptions`, `GoogleAccessID`,
  `generate_signed_url`, `presign`. (S3 presigning is HMAC and out of scope;
  service-account-signed URLs are usually RSA.)
- **GitOps and runtime artifact verification:** Flux `verify:` with
  `provider: cosign`, Kyverno `verifyImages`, sigstore policy-controller
  `ClusterImagePolicy`, Argo, and `cosign sign|verify` in workers and scripts,
  not just CI.
- **CA lifetimes:** `isCA: true` with a `duration` over `8760h` (1 year),
  `validity_period_hours`, `tls_self_signed_cert`.
- **Shell crypto:** `openssl (pkeyutl|rsautl)` (with `rsa_padding_mode:oaep`
  the digest defaults to SHA-1), `openssl (genrsa|genpkey|ecparam)`,
  `ssh-keygen -t`, Terraform `tls_private_key`.
- **Vendor config dumps** (PAN-OS, FortiGate, strongSwan, Cisco): a weak
  crypto profile only counts if a gateway or tunnel actually references it.

## Step 4 — Key material & certificates on disk

- PEM blocks: `BEGIN (RSA |EC |DSA |OPENSSH |ENCRYPTED )?(PRIVATE|PUBLIC) KEY`
  and `BEGIN CERTIFICATE` (also matches `CERTIFICATE REQUEST`).
- PGP armor: `BEGIN PGP (PRIVATE|PUBLIC) KEY BLOCK`.
- JWK private keys: `"kty"\s*:\s*"(RSA|EC|OKP)"` with `"d"\s*:` (including
  inside `.env*` and config files).
- SSH keys: `ssh-rsa`, `ssh-dss`, `ssh-ed25519`, `ecdsa-sha2-`.
- Key files: `*.pem`, `*.key`, `*.crt`, `*.cer`, `*.der`, `*.p12`, `*.pfx`,
  `*.jks`, `*.keystore`, `*.pub`, `*.asc`, `*.gpg`, `id_*`, `jwks.json`,
  `known_hosts`, `authorized_keys`.

**Never print private key contents.** Record only the path, type, and size.

**Secrets in comments and docs** (report as related security findings; never
print the value): comments or docs that mention `key`, `secret`, `token`,
`password`, `bypass`, `eval(uation)? key`, or `license key` next to a long
literal (roughly 20+ characters of base64/hex/alphanumerics). Check whether
the code stores only a hash of the value while the comment holds the original.

## Step 7 — Size limits, pinning & agility

Run these repo-wide, then read each hit to see whether it touches keys,
signatures, certs, or tokens:
- **Byte/size caps:** `(?i)max\w*(bytes|size|len|length)\s*[:=]`,
  `MaxHeaderBytes`, `maxHeaderSize`, `max_request_header_size`,
  `large_client_header_buffers`, `client_max_body_size`
- **Fixed slices and exact length checks:** `\[:\s*\d{2,4}\]`,
  `len\(\s*\w*(sig|signature|key|pub|token)\w*\s*\)\s*[!=<>]=?\s*\d+`,
  `\.length\s*[!=<>]=?=?\s*\d+` near sig/key/token names
- **Size-capped destinations:** `/dev/termination-log`,
  `terminationMessagePath`, keys or tokens written to env vars, annotations,
  labels, or URL query strings
- **Alg allowlists:** `WithValidMethods`, `algorithms\s*=\s*\[`,
  `alg\w*\s*[!=]=\s*["'](RS|PS|ES|EdDSA)`, `SigningMethod(RS|ES|PS)`,
  `kty\W+RSA`, `jwt.decode\(.*algorithms`
- **IaC validation:** `validation\s*{` blocks whose `condition` or regex
  mentions a single key type (e.g., `ed25519`, `BEGIN RSA`)
- **DB schemas:** `VARCHAR\(\d+\)`, `BINARY\(\d+\)`, `size:\d+`,
  `\[\d+\]byte`, `MAX_SIG_LEN`
- **Pinning:** `sha256/`, `Fingerprint`, `pinned`, `CertificatePinner`,
  `TrustKit`, `InsecureSkipVerify` combined with a custom `VerifyPeerCertificate`

## Weak primitives (Step 5 sweep)

Search repo-wide; count only **security roles** (signing, MACs, passwords,
encryption, certificate or token validation), not checksums, cache keys, or
content IDs:
- `\bMD5\b|md5\(|hashlib\.md5|crypto/md5|MessageDigest.getInstance\("MD5"\)`
- `\bSHA-?1\b|sha1\(|hashlib\.sha1|crypto/sha1|HmacSHA1`
- `AES-?128|aes128|AES/ECB|MODE_ECB`
- `\b3DES\b|DESede|TripleDES|des-ede3|\bDES\b`
- `\bRC4\b|ARCFOUR`
