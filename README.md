# post-quantum-readiness-audit

An agent skill that finds everything in a codebase that depends on RSA,
elliptic-curve, or discrete-log cryptography, and the things that would block
moving it to post-quantum cryptography (PQC). It writes a verified, prioritized
report, `PQC_READINESS_REPORT.md`, at the repo root.

The audit is **read-only**: it doesn't change code, keys, or infrastructure,
and it never prints private key material.

## Why

In December 2026, Cloudflare and a group of major tech companies urged
organizations to assume anything using RSA or elliptic-curve cryptography is at
risk, and to move to NIST's post-quantum standards (ML-KEM, ML-DSA, SLH-DSA).
That cryptography is usually spread across TLS configs, JWT signing, SSH, VPNs,
KMS keys, signing pipelines, and dependencies, so it's hard to find by hand.
This skill gives an agent a repeatable way to inventory it and rank what to fix
first.

## Install

Clone the repo into your skills folder, so the folder name matches the skill:

```bash
git clone git@github.com:tommypacker/post-quantum-readiness-audit.git ~/.claude/skills/post-quantum-readiness-audit
```

To install it for a single project only, clone it into that repo's
`.claude/skills/` folder instead. Keep the `references/` folder: the skill reads
it during the audit.

To update later:

```bash
git -C ~/.claude/skills/post-quantum-readiness-audit pull
```

## Use

From the root of the repo you want to audit, ask your agent something like:

- "Are we affected by the RSA/ECC warning?"
- "Run a post-quantum readiness audit on this repo."
- "Find our RSA and elliptic-curve usage."

On large repos, expect the audit to take a while: it fans out to several
subagents and then runs a separate verification pass.

## What it checks

- **Source code:** direct use of RSA, ECDSA, EdDSA, ECDH/X25519, DH/DSA, and
  pairing-based crypto across Go, Python, JS/TS, Java/Kotlin, .NET, Rust,
  Ruby/PHP, C/C++, and mobile.
- **Protocols and auth:** TLS and mTLS (including service meshes), JWT, OIDC,
  SAML, SSH, VPNs, code and artifact signing, key wrapping, webhooks, and
  wallets.
- **Keys and certificates** committed to the repo, plus secrets left in
  comments.
- **Dependencies and runtimes:** OpenSSL, Go, OpenSSH, rustls, and JVM versions
  against PQC baselines, plus base images.
- **IaC and vendors:** KMS key specs, load balancer and CDN TLS policies, DKIM,
  DNSSEC, and which fixes depend on a vendor.
- **Migration blockers:** size limits that PQ keys and signatures will
  overflow, hardcoded algorithm allowlists, certificate pinning, and formats
  with no algorithm field.

Symmetric crypto and hashes (AES-256, SHA-2, HMAC) are out of scope. Weak ones
(MD5, SHA-1, AES-128) are listed separately.

## How findings are ranked

- **P0/P1 are reserved for live production issues.** An item gets P0 or P1
  only with cited evidence that it's live in production, that real assets are
  at stake (user data, what users run, or your own production systems and
  revenue, such as billing), and a concrete line on what an attacker could
  do. Anything
  unconfirmed is capped at P2 and marked `needs confirmation`, with the
  question that would settle it.
- **P0** covers things like long-lived sensitive data encrypted with RSA/ECC
  (harvest now, decrypt later), keys baked into shipped clients or firmware,
  and production private keys committed to the repo.
- **P1** covers internet-facing TLS without hybrid PQ key exchange, user login
  signatures, release signing, and production CAs.
- **Blockers** take the priority of the most important finding they block.
- **Vendor-owned items keep their priority.** The fix is written as the
  question to ask the vendor.

## The report

`PQC_READINESS_REPORT.md` is written for the engineers who own each system,
not for cryptographers. Every finding gets a short card:

- a plain-language title describing the problem (e.g., "Recorded API traffic
  could be decrypted later");
- **What it is:** what the system does with this cryptography;
- **Why it was flagged:** what an attacker could do, and the evidence that
  it's live in production;
- **How to fix:** concrete steps, the owner, and a rough effort;
- **Where** (file links) and **Details** (algorithm, state, confidence).

The report opens with a one-page summary of what to fix first, then has cards
for findings, other security issues found along the way, and blockers,
followed by what's already in good shape, questions for vendors, open
questions, weak primitives, a suggested order of work, and an appendix with a
glossary, search coverage, and verification changes.

## Files

- `SKILL.md`: the procedure, the production gate, and the priority rules.
- `references/search-patterns.md`: search patterns and noise rules.
- `references/pqc-baselines.md`: runtime/library baselines and PQ sizes.
- `references/report-template.md`: report sections and migration guidance.

## Limitations

- It only sees what's in the repo. Settings in cloud consoles, CDN dashboards,
  or other config repos show up as gaps to confirm, not findings.
- Library defaults and vendor timelines change quickly. If you have newer
  official guidance, tell the agent; the skill prefers it over its built-in
  baselines.
- Treat the report as a starting point for owners to confirm, not a final
  verdict.
