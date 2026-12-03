---
name: post-quantum-readiness-audit
description: >-
  Audit a codebase, configs, dependencies, and IaC for every place relying on
  RSA, elliptic-curve, or discrete-log cryptography (ECDSA, ECDH, Ed25519,
  X25519, secp256k1, P-256, DH, DSA, pairings), plus PQC runtime and size-limit
  blockers. Produces a verified, prioritized migration inventory (CBOM) toward
  NIST post-quantum / hybrid standards. Use when asked "are we affected by the
  RSA/ECC warning", "find our RSA and elliptic curve usage", "post-quantum
  readiness", "CBOM", or referencing the Dec 2026 Cloudflare / industry joint
  statement.
---

# Post-Quantum Readiness Audit

Inventory every direct and indirect dependency on RSA, elliptic-curve, and
discrete-log cryptography, plus the blockers to migrating to post-quantum (PQ)
standards. Follow the **Guardrails** at the end throughout.

Reference files (in this skill's `references/` folder):
- `search-patterns.md`: search patterns and noise rules (Steps 2, 4, 5 and 7).
- `pqc-baselines.md`: runtime/library baselines and PQ sizes (Steps 5 and 7).
- `report-template.md`: report sections, finding-card format, and fix guidance (Step 10).

## Scope

| In scope (public-key, assume at risk) | Out of scope (symmetric/hash, generally fine) |
| :--- | :--- |
| RSA (any size), RSA-PSS, RSA-OAEP, PKCS#1 v1.5 | AES-256, ChaCha20-Poly1305 |
| ECDSA (`P-256/384/521`, `secp256k1`), EdDSA (`Ed25519/448`) | SHA-2 (≥256), SHA-3, BLAKE2/3 |
| ECDH / `X25519` / `X448`, ECIES, HPKE (classical KEM) | HMAC, HKDF, PBKDF2, scrypt, Argon2, bcrypt |
| DSA, DH/DHE, ElGamal, PAKE (`SRP`, `OPAQUE`, `SPAKE2`), pairings (`BLS12-381`, `BN254`, `Groth16`, `KZG`) | |

The prioritized inventory holds only RSA/ECC/discrete-log exposure. Everything
else goes in its own report section, outside the inventory and its counts:
- **Weak primitives** (unprioritized): `AES-128`, `SHA-1`, `MD5`, `3DES`, `RC4`.
  `RSA < 2048` is the exception: it stays in the inventory (see Step 8).
- **Already mitigated:** `ML-KEM`/`Kyber`, `X25519MLKEM768`, `X25519Kyber768`,
  `ML-DSA`/`Dilithium`, `SLH-DSA`/`SPHINCS+`, `FN-DSA`/`Falcon`, `LMS`, `XMSS`.
- **Related security findings:** missing cryptography (unsigned artifacts,
  DNSSEC off) and non-PQC issues you notice along the way (disabled TLS
  verification; secrets in comments, git history or IaC state; other bugs). A
  committed private key used in production is the exception: it stays a P0 in
  the inventory.

---

## Procedure

Use fast search (`rg`, `git grep`, or `grep`), excluding `node_modules`,
`vendor`, `.venv`, `dist`, `build`, `target`, and `.git` from source scans.

### Step 1 — Map Repository & Choose Mode

1. Identify languages, services/packages, externally reachable components
   (public APIs, web/mobile apps, shipped SDKs), Dockerfiles, IaC, proxies, DB
   migrations, and CI configs.
2. **Map what is deployed to production:** deploy manifests, prod Helm
   values/overlays, CI release jobs, Terraform workspaces, service entrypoints,
   and published packages/apps. Note how you determined it; Step 8's gate
   depends on it.
3. Record the starting state with `git status --porcelain` for the post-write
   check.
4. Count tracked files (`git ls-files | wc -l`) and top-level services.
5. **Choose a mode** and say which and why, in one line:
   - **Single-agent:** `< ~3,000` files **and** one service, or you can't
     spawn subagents. Do Steps 2–10 yourself.
   - **Fan-out:** `>= ~3,000` files, **or** a multi-service monorepo, **or** a
     quick probe for `RSA|ECDSA|Ed25519|X25519|BEGIN .*PRIVATE KEY` returns
     `> ~200` hits. Run Steps 2–7 in subagents, then do Steps 8–10 yourself.

### Fan-Out Mode

Spawn **read-only** subagents in parallel (at most ~5–6 at a time; batch the
rest), on a faster/cheaper model when available. Split by non-overlapping scope:

| Subagent | Step | Scope | Reference file |
| :--- | :--- | :--- | :--- |
| **A** (4–6 of them) | 2, source code | One per top-level service/package/language; merge tiny ones | `search-patterns.md` |
| **B** | 3, protocols & auth | Whole repo, protocol/config/SDK patterns | `search-patterns.md` |
| **C** | 4, keys, certs & comment secrets | Whole repo, including secrets in comments and docs | `search-patterns.md` |
| **D** | 5–6, dependencies, IaC & vendors, plus the weak-primitive sweep | Manifests, lockfiles, Dockerfiles, IaC, K8s/Helm, CI, DNS/email; weak primitives repo-wide | `pqc-baselines.md`, `search-patterns.md` |
| **E** | 7, size limits, pinning & agility | Whole repo: size caps, length checks, alg allowlists, DB schemas, cookie/header configs, pinning, UDP/MTU | `pqc-baselines.md`, `search-patterns.md` |

Keep these as separate subagents. In particular, don't fold E into another
subagent: its searches are different and get skipped when merged.

Each subagent prompt must include (**subagents can't see this file**):
1. Its exact scope and the exclusion list.
2. Its step's text, copied in full, plus its reference file: give the absolute
   path if it can read files, otherwise paste the relevant sections.
3. The **Scope** section, the production map from Step 1, and the
   **Guardrails**.
4. This output contract: return only a JSON array (or matching Markdown table)
   plus an `unknowns` list, no prose. Fields:
   - `file` (`path:line` or resource id), `component`, `algorithm` (e.g.
     `RSA-2048`, `ECDSA P-256`, `size-limit`, `unknown`)
   - `use`: `key-exchange/encryption | signature/authentication |
     agility/blocker | weak-primitive | related-security | unknown`
   - `context` (one line), `data_sensitivity`
   - `reachability`: `internet | internal | offline | test`
   - `production`: `live | non-prod | unknown`, plus `production_evidence`
   - `impact_path`: one line on what an attacker who can break RSA/ECC could
     do here
   - `fix_owner`: `code | config | dependency | vendor`
   - `current_state`: `classical | hybrid-pq | pq | blocker | unknown` (use
     `unknown` when it depends on settings outside the repo)
   - `blocks` (for blockers), `confidence`: `high | medium | low`, `notes`
5. Report any non-PQC security issue noticed along the way as a row with
   `use: related-security`, whatever the subagent's main scope.
6. A `coverage` block: each pattern or search run, directories covered, hits
   found, hits actually read, and anything skipped and why. Any "none found"
   claim must name the searches behind it.

**Merging (you):**
- Check each subagent's coverage first. Re-run or re-spawn (narrower) any
  subagent whose coverage is thin: it read far fewer hits than it found,
  skipped directories in its scope, or returned zero findings in an area that
  clearly uses auth/TLS. An empty result isn't proof of absence.
- Deduplicate by file/resource, keeping the richer row. Where subagents
  contradict each other, re-check the code yourself before keeping either
  claim.
- Link each blocker to the findings it blocks.
- Collect every subagent's `unknowns` and skipped items into **Open
  questions**, so gaps don't vanish in the merge.
- Put a coverage table in the Appendix (subagent, searches, hits found/read,
  re-runs).

---

### Step 2 — Direct Cryptographic APIs in Source

Search with `references/search-patterns.md`: its noise rules, the generic
patterns, and the ecosystem APIs for each language from Step 1. Read the
context of every hit to confirm real usage, and separate production code from
tests and docs.

### Step 3 — Protocols, Auth & Signing Flows (Indirect Usage)

- **TLS / mTLS:** proxy/mesh/LB configs (nginx, Envoy, HAProxy, Caddy, Traefik,
  Ingress, ALB/CloudFront/Cloudflare, Istio/Linkerd/Consul Connect, which
  default to classical ECDSA/RSA mTLS leaf certs even when no curve is named),
  `minVersion`, cipher/curve lists, `cert-manager` (`privateKey.algorithm`),
  and DB/Redis/Kafka/NATS/gRPC TLS. **Flag pinned TLS 1.2 or disabled TLS
  1.3**: hybrid PQ key exchange (`X25519MLKEM768`) is TLS 1.3-only.
- **JWT / OAuth / OIDC / SAML:** `RS*`/`PS*`/`ES*`/`EdDSA`, JWKS (`kty`), IdP
  integrations (Auth0, Okta, Cognito, Entra, Google), SAML XMLDSig/XMLEnc.
  Note internal JWTs whose issuer and verifiers share one trust boundary
  (candidates for HMAC or opaque tokens).
- **SSH & VPNs:** `sshd_config`/`ssh_config` `KexAlgorithms` (look for
  `mlkem768x25519-sha256` or `sntrup761x25519-sha512`), deploy keys,
  Git-over-SSH in CI, WireGuard (`Curve25519`; check for a PSK or PQ hybrid),
  IPsec/IKEv2, OpenVPN.
- **Code / Artifact / OTA Signing:** GPG/PGP, Sigstore/cosign, Notary,
  Apple/Android/Authenticode, npm/PyPI/Maven signing, SLSA attestations,
  offline license keys, and verification keys baked into shipped
  binaries/firmware.
- **Data Encryption & Key Wrapping:** RSA-OAEP/ECIES/HPKE envelope encryption,
  KMS/Vault asymmetric keys, `age`/`sops` (`age1…` = classical X25519 and `ssh-`
  = classical RSA/Ed25519; `age1pq1…` in `filippo.io/age >= 1.3.0` is hybrid PQ
  `MLKEM768-X25519`), `kubeseal`, PGP backups.
- **Webhooks, E2E, Wallets & Hardware:** asymmetric webhook signatures, AWS
  SigV4a (ECDSA), Signal X3DH / Noise handshakes, blockchain wallets
  (`secp256k1`, `Ed25519`, `ecrecover`), FIDO2/passkeys, TPM/HSM/PIV.
- Also run the Step 3 patterns in `references/search-patterns.md` (signed URLs,
  GitOps artifact verification, CA lifetimes, shell crypto, vendor configs).

### Step 4 — Key Material & Certificates on Disk

Search with the Step 4 list in `references/search-patterns.md`. Inspect
committed certs with `openssl x509 -noout -text -in <file>` if available
(record algorithm, size, expiry). Also run its comment-secrets search and
report hits as related security findings, following the secret-handling
rule in **Guardrails**. For
any committed private key in a test directory, add the question "was its
public half ever installed anywhere real?" to **Open questions**.

### Step 5 — Dependencies, Runtimes & Base Images

Compare lockfiles, version pins, and Dockerfiles against the baselines table in
`references/pqc-baselines.md`, including its caveats before claiming anything
is already mitigated. Also run the weak-primitives search in
`references/search-patterns.md` repo-wide, so the **Weak primitives** section
reflects a real sweep.

### Step 6 — IaC, Cloud & Third-Party Dependencies

- Terraform, Pulumi, CloudFormation, Helm/K8s: KMS key specs (`RSA_*`, `ECC_*`),
  ACM/managed certs, LB/CDN TLS policies, Vault `pki`/`transit`, SAML providers,
  Secrets Manager keypairs.
- **DNS / Email / ACME:** DKIM (`k=rsa`/`k=ed25519`), DNSSEC algorithms, ACME
  account keys.
- **External vendors** (CDN, IdP, payment gateway, KMS, CI platform OIDC/GitHub
  Apps, blockchain): record as `fix_owner: vendor`.
- **Live TLS check (main agent only; optional; ask the user first).** List
  the public hostnames the org controls (from IaC, DNS, ingress; skip vendor
  and third-party hosts) and get approval before probing. If
  `openssl version` is 3.5 or later, run `openssl s_client -connect <host>:443
  -groups X25519MLKEM768:X25519 -brief </dev/null` and record the negotiated group and certificate key type as
  "observed <date> from <location>". One vantage point may not cover every
  edge location. Without a capable tool or approval, leave the state
  `unknown`.

### Step 7 — PQC Size Limits, Cert Pinning & Crypto-Agility

Using the sizes in `references/pqc-baselines.md` and the Step 7 patterns in
`references/search-patterns.md`, find code and configs that will silently break
or truncate. Search for app-level caps and length checks across the whole
repo, not just DB schemas and proxies:
- **DB schemas & validators:** `VARCHAR(255/512/1024)`, fixed `BINARY(64)`,
  `[64]byte` / `MAX_SIG_LEN` buffers, exact-length hex/base64 regexes for keys,
  certs, JWTs, or signatures. List verified unbounded columns (`bytea`, `text`,
  `jsonb`) as non-blockers so owners don't re-check them.
- **Cookies, URLs & headers:** JWTs in browser cookies, URL redirect
  fragments, auth headers near proxy limits.
- **Cert / SPKI pinning:** hardcoded public-key or cert hashes in clients.
- **UDP / MTU-sensitive protocols:** DNSSEC, QUIC Initial packets, IKEv2, DTLS.
- **App-level caps:** max token/header/body byte limits, fixed slices
  (`data[:256]`), exact signature-length checks (`len(sig) != 64`), and keys
  written to size-capped places (Kubernetes termination logs, env vars,
  annotations).
- **Missing algorithm agility:** stored/wire formats with no algorithm ID,
  `kid`, or version field; hardcoded alg allowlists (`WithValidMethods`,
  `algorithms=[...]`, `kty == "RSA"` checks); IaC validation regexes that
  accept only one key type. Distinguish dynamic from hardcoded code paths.

---

### Step 8 — Classify & Prioritize

Give each item a stable, priority-neutral ID: `F-01`… for findings, `B-01`…
for blockers, `R-01`… for related security findings. Never renumber or reuse
an ID; when verification changes or removes an item, keep the ID and record the
change in the Appendix (e.g., `F-13: P1 → P2`, `B-17 removed: refuted`).

#### Production gate (required for P0 and P1)

**P0 and P1 are reserved for live production issues that can impact users or
risk compromise.** All three must hold:

1. **Live in production,** with cited `production_evidence` (prod deploy
   manifest/overlay, release job, service entrypoint, published package/app,
   prod IaC workspace). "It's in the repo" is not evidence. In repos whose
   deploy config lives elsewhere, default-on code reachable from the
   production entrypoint or release artifact counts as live; feature-flagged
   paths whose flags live outside the repo stay `unknown` unless enabled in
   prod config.
2. **Real assets at stake:** any of
   - user data, credentials, sessions, or funds;
   - the integrity of what users run (releases, updates, firmware);
   - the organization's own production systems and revenue: infrastructure
     and admin access, deploy pipelines, billing and metering, and licence
     enforcement.
3. **Concrete impact path:** one line on what an attacker who can break
   RSA/ECC could do (decrypt recorded traffic carrying X, forge session tokens
   for any user, sign a malicious update clients will install).

If any condition fails, the item is **P2 at most**. If production status is
unknown, cap it at P2, mark it `needs confirmation: possible P0/P1`, and add
the settling question to **Open questions**. Never promote on assumption.

**`needs confirmation` is not a shortcut.** Before using it, search the repo
for shipping evidence: release workflows, image push or publish jobs, Helm
values and overlays, install docs, customer-facing guides. Record what you
searched next to the item. If the evidence is in the repo, use it and settle
the item. Conversely, in a hosted service, code that is deployed but only puts
real assets at risk once a customer opts in (e.g., an optional per-customer KMS
backend) needs evidence that someone uses it; without that, it's `needs
confirmation`, not P0/P1. For shipped CLIs, libraries, and SDKs whose users
choose features at runtime, documented first-class features compiled into the
published release count as live; reserve `needs confirmation` for behavior that
depends on external server configuration (such as a KMS/Vault key type), not
whether users invoke a documented feature.

**Signs something isn't live:** launch flags off in IaC defaults
(`*_live = false`, `enabled = false`, `image = null`); a feature that needs a
newer chart or app version than production runs; packages nothing imports;
per-customer opt-ins whose usage lives in a database. For the last, write the
exact query that would settle it under **Open questions**; don't run it.

#### Priorities

- **P0** (must pass the gate):
  - A committed private key used (or possibly used) in production.
  - Long-term-sensitive live user data encrypted or exchanged with classical
    RSA/ECC (harvest now, decrypt later: stored ciphertexts, backups, E2EE,
    sensitive KMS wrapping). For opt-in encryption that normally travels inside
    TLS (e.g., SAML encrypted assertions), state the condition: P0 when enabled
    in production over classical TLS or logged/persisted; lower if strictly
    inside hybrid-PQ TLS with no persistence.
  - Verification keys baked into shipped clients/firmware that users run
    (rotation is hard).
  - Production wallet/blockchain **key custody**. Signature verification only
    (e.g., SIWE/SIWS login) is P1.
- **P1** (must pass the gate): internet-facing TLS without hybrid PQ KEX; mTLS
  carrying sensitive data; SSH access without PQ KEX; user-auth signatures
  (JWT/OIDC/SAML, WebAuthn/passkeys, SIWE/SIWS); signing we control for
  artifacts that ship to users or production; CAs that issue production certs.
- **P2:** anything failing the gate or marked `needs confirmation`;
  internal-only TLS without sensitive data, internal-only tokens, webhooks,
  DKIM/DNSSEC; blockers not tied to a P0/P1 finding.
- **P3:** test fixtures (including dev/test keys, noting they must never be
  reused in production), dev tooling, docs,
  confirmed dead code, staging-only or local-only setups. A confirmed
  `reachability: test` item is always P3. If a real production key was
  committed in a test directory, re-tag it `production: live` with real
  reachability and keep it P0.

**Adjustments:**
- **Harvest vs. forgery.** Only key exchange and encryption can be recorded
  now and decrypted later. Signatures can only be forged after a break, and
  token or message lifetime doesn't matter, because a forger mints new ones.
  Judge signature risk by how long the signing key stays trusted and whether
  its public key is published (JWKS, certificates, firmware). This changes the
  reasoning, not the floor: live login and signing findings stay P1.
- **Fix owner never changes priority.** A vendor-owned item that passes the
  gate (IdP-signed login tokens, a VPN carrying production traffic, CA-issued
  public certs) keeps its P0/P1. Make the suggested migration the concrete
  vendor ask, and list it under **Questions for vendors** too.
- **RSA < 2048 gets a floor:** at least P1 if it passes the gate, whatever its
  category (RSA-1024 DKIM is P1), because it's breakable today. Also note it in
  **Other security issues found (non-PQC)**.
- **Current state needs evidence.** Mark `classical` only with evidence (repo
  config, library/runtime version, documented default). If it depends on
  settings outside the repo (CDN/LB dashboards, managed services, uninspectable
  images), mark it `unknown` and add the question to **Open questions**. An
  `unknown`-state item can still pass the gate.
- **Blockers** (TLS 1.2 pinning, old OpenSSL/Go, `rustls`+`ring`, size limits,
  cert pinning, missing agility) take the **highest priority of any
  gate-passing finding they block**, marked "required to fix F-x". A blocker
  tied to no gate-passing finding is P2 at most. Count blockers separately from
  findings.

---

### Step 9 — Verify & Challenge Findings

Before writing the report, run a skeptical verification pass. **In fan-out mode,
or with `> ~15` findings, this pass is mandatory and uses a Reviewer subagent**
(read-only, fresh context) whenever subagents are available. Spot-checking the
P0/P1 items yourself does not replace it. Copy the checks below, the production
map, Step 8, and the **Guardrails** into its prompt, and have it return
**only** a list of changes (`id`, `verdict: confirm | demote | promote | remove
| fix-field`, `evidence`, `change`), not a rewritten report. Only if you can't
spawn subagents, run every check yourself on every P0/P1 item, every blocker,
and every `needs confirmation` item.

Either way, record the result in the Appendix: "Verification: N items checked,
M changed", followed by each change.

The checks:

1. **Gate:** every P0/P1 has non-empty `production_evidence` and
   `impact_path` and meets all three conditions; demote the rest. No
   `reachability: test` item is above P3 (except a production key in a test
   directory). Every `needs confirmation` item lists what was searched for
   shipping evidence; if that evidence is in the repo, settle the item instead.
2. **Code:** re-read the exact `file:line` of every P0/P1 and a sample of
   low-confidence items. Confirm the path is active, the line numbers are
   exact, and the callers match the claimed exposure.
3. **Rules:** re-apply Step 8's priorities and adjustments to every P0/P1
   (harvest vs. forgery, custody vs. verification, opt-in encryption
   conditions, vendor-owned,
   RSA < 2048 floor, evidence for `classical`). Move weak primitives, missing
   crypto, and non-PQC issues to their own sections.
4. **Blockers, IDs & counts:** every `blocks` ID exists; **recompute each
   blocker's priority** after finding priorities are final; IDs weren't
   renumbered or reused. **Recount** every number for the summary (the "At a glance"
   block and `needs confirmation` items) from the final tables rather than
   carrying earlier numbers forward.
5. **Counter-evidence:** for each "already mitigated" claim, confirm no
   override (`minVersion`, `CurvePreferences`, `GODEBUG`) disables it and
   include the peer-side caveats. For each "hardcoded" claim, check whether
   config/runtime paths are actually dynamic.

Apply every correction before Step 10.

---

### Step 10 — Write Report

Write `PQC_READINESS_REPORT.md` following `references/report-template.md`.
The report is for the engineers who own each system, not for cryptographers:
every finding gets a short card that says, in plain language, **what it is**,
**why it was flagged** (the consequence and the production evidence), and
**how to fix it** (concrete steps, owner, effort). Keep algorithm names and
other jargon in each card's Details line and the glossary.

**Post-write check:** confirm no raw private key material is in the report,
and that compared with the Step 1 `git status --porcelain` snapshot, the only
new or changed path is `PQC_READINESS_REPORT.md`.

**Readability check:** reread every P0/P1 card and a sample of P2 cards as
someone who owns the system but isn't a cryptographer. Each must say what it
is, why it was flagged, and how to fix it in plain language; the title must
describe the problem, not the algorithm; the fix must be a concrete action
with an owner; and every term used must be in the glossary. Rewrite any card
that fails.

## Guardrails

- Read-only: don't edit source code, rotate keys, or change infrastructure.
  Only write the report.
- Never print, copy, or transmit private keys or secrets; record paths, types,
  and sizes only. When searching for secrets, locate them with `grep -l` or
  `-c`, and view lines only through a mask
  (`sed -E 's/[A-Za-z0-9_+/=-]{12,}/<REDACTED>/g'`). Never print raw matches
  or open a flagged file in full. This applies to every subagent, including
  the Reviewer.
- The only network calls allowed are the Step 6 live TLS checks, after the
  user approves the host list.
- Don't send repository contents to external services while auditing.
- Prefer recall when *finding* usage (a dismissed false positive is cheaper
  than a missed RSA key in an updater), but be strict when *ranking*, and
  still apply the noise rules so the report isn't buried in irrelevant hits.
- If the user supplies newer official guidance, prefer its targets and
  deadlines over the defaults here.
