# Report Template

Reference for `post-quantum-readiness-audit`, Step 10. Write
`PQC_READINESS_REPORT.md` at the repo root, or output the report in chat only
if the user asks you not to write files.

## Who it's for and how to write it

Write for an engineer or engineering manager who owns the affected system but
isn't a cryptography specialist. For every item, they should be able to answer
three questions without reading anything else: **what is this, why does it
matter, and what do I do about it?**

- **Plain language first.** Describe the problem by what it does, not by
  algorithm: "Login tokens could be forged", not "RS256 ID tokens". Put
  algorithm names, key sizes, and states in each card's **Details** line.
- **Spell out jargon** on first use in the report (e.g., "harvest now, decrypt
  later: recording encrypted traffic today to decrypt it once the encryption
  is broken"), and define every term you use in the Appendix glossary.
- **Be concrete about consequences:** say who is affected and what an attacker
  could actually do, in one or two sentences.
- **Make every fix actionable:** the specific config or code change, or the
  exact question to ask a vendor, plus who owns it and a rough effort (small /
  medium / large). If something must happen first, say so in the same card.
- **Link locations** as relative Markdown links (`[path:line](path#Lline)`
  style where the host supports it, otherwise `path:line`).
- **Keep cards short:** about 5–10 lines for P0/P1 and 3–4 lines for P2. Put
  long file lists and raw evidence in the Appendix, keyed by ID.
- Sort items by priority, then ID. Record ID changes in the Appendix (see the
  ID rule in `SKILL.md`).

## Finding card format

Use this format for every P0, P1, and P2 finding, and for related security
findings (non-PQC):

```markdown
### F-03 · P1 · Recorded API traffic could be decrypted later

**What it is:** The public load balancer in front of the API terminates TLS
with a security policy that only offers classical key exchange.

**Why it was flagged:** An attacker who records traffic today could decrypt it
once that key exchange is broken ("harvest now, decrypt later"), exposing API
keys and request data for every customer. It's live: the policy is set in the
production ingress config (`deploy/prod/ingress.yaml:12`).

**How to fix:**
1. Switch the load balancer to a TLS 1.3 policy that offers hybrid
   post-quantum key exchange (`X25519MLKEM768`).
2. Confirm clients still connect; older TLS 1.2 clients fall back to
   classical key exchange, which is expected.
- **Owner:** platform team · **Effort:** small

**Where:** [`deploy/prod/ingress.yaml:12`](deploy/prod/ingress.yaml#L12)

**Details:** ECDHE (X25519 / P-256) key exchange · internet-facing ·
classical · confidence high
```

For P2, keep the same headings but use one or two sentences each, and skip
**Details** unless it adds something. For blockers, use the same card with the
heading `### B-01 · P1 · <what prevents the fix>` and add **Blocks:** with the
finding IDs. For related security findings (non-PQC), use the same card with
the heading `### R-01 · Act now · <what's wrong>` (for immediate risks) or
`### R-02 · Note · <what's wrong>` (for lower-urgency items).

## The "At a glance" block

Put this near the top of the summary, filled in from the final tables:

```markdown
**At a glance**

| Priority | What it means | Findings | Blockers |
| :--- | :--- | ---: | ---: |
| 🔴 **P0** Critical | Live exposure now; fix first | 1 | 0 |
| 🟠 **P1** High | Live production risk | 3 | 1 |
| 🟡 **P2** Medium | Lower risk, or not confirmed live | 3 | 1 |
| ⚪ **P3** Low | Test, dev, or unused code | 2 | 0 |
| **Total** | | **9** | **2** |

**By type:** 4 could be decrypted later (key exchange or encryption) ·
3 could be forged (signatures) · 2 other

**Who fixes them:** 5 code · 2 config · 1 dependency · 1 vendor

**Also found:** 2 other security issues (1 to act on now) · 1 open question
that could raise a finding to P1 · 3 areas already protected · 1 weak
primitive
```

- Every number comes from the final tables. The **Total** row must equal the
  number of finding and blocker cards, and **By type** and **Who fixes them**
  must each add up to the findings total.
- Keep rows with zero; "0 P0" is useful news.
- Use the same badges (🔴 🟠 🟡 ⚪, plus ❗ for non-PQC issues that need
  action now) in the **Fix first** list and the P3 table, but not in card
  headings, where they break the links.

## Sections, in this order

1. **Summary (about one page)**, in this order:
   - One or two sentences on the overall picture, in plain language.
   - **At a glance:** the counts block below.
   - **Fix first:** every P0/P1 finding and every related security finding
     that needs action now, one line each: priority badge, ID linked to its
     card, plain-language title, and the consequence.
   - **Open questions:** the number of `needs confirmation` items that could
     become P0/P1, and who needs to answer them.
   - One line each on the mode used and how production was determined.
2. **Findings:** cards for P0, then P1, then P2. List P3 items in a short table
   (ID, title, where, why it's low).
3. **Other security issues found (non-PQC):** cards, act-now items first.
   Include classically broken `RSA < 2048` here too. Not counted in the PQC
   totals.
4. **Blockers:** cards for every blocker, each naming the findings it blocks
   and the change that removes it. End with a short **Checked and fine** list
   (verified non-blockers).
5. **Already in good shape:** what's already protected (existing PQ or hybrid
   use), in plain language, with the caveats (e.g., hybrid TLS only works when
   the other side supports it too).
6. **Questions for vendors:** every vendor-owned P0/P1 gets its own
   copy-paste question. One row per vendor: what we rely on them for,
   the finding IDs, and the exact question to send.
7. **Open questions:** every `needs confirmation` item, with the question,
   who can answer it, what was already searched, and what the priority becomes
   for each answer. Also list configs that aren't in the repo and any guesses
   (e.g., assumed library defaults).
8. **Weak primitives:** weak symmetric/hash primitives only (`MD5`, `SHA-1`,
   `AES-128`, `3DES`, `RC4`), with their role. Unprioritized.
9. **Suggested order of work:** a short ordered plan by finding ID, starting
   with P0/P1 and the blockers they need, then grouped by the fix guidance
   below. Effort labels are rough guides, not commitments.
10. **Appendix:**
    - **Glossary** of every term used in the report.
    - **Coverage table:** each subagent (or search area), the searches run,
      hits found vs. read, and any re-runs.
    - **Verification:** "N items checked, M changed", then each change.
    - Full file lists, resource counts, longer evidence, and
      sensitivity/lifetime notes, keyed by ID.

## Fix guidance (for writing "How to fix")

Use these as the default fixes, adapted to each finding:

- **Key exchange first (usually lowest effort):** TLS 1.3 + hybrid
  `X25519MLKEM768`, SSH `mlkem768x25519-sha256`. These are usually toolchain
  or config bumps.
- **Data at rest & tokens (moderate effort):**
  - Wrap stored data with hybrid `ML-KEM` (FIPS 203), and re-encrypt
    long-lived archives.
  - Use plain `AES-256-GCM` with a symmetric key instead **only where no
    public-key step is needed** to deliver the key: the same service, or a
    KMS-held symmetric key, both encrypts and decrypts. Otherwise the
    key-distribution problem comes back.
  - Replace internal asymmetric JWTs with `HMAC-SHA256/384` or opaque tokens
    **only where the issuer and all verifiers share one trust boundary**. With
    HMAC, every verifier holds the secret and can mint tokens, so keep
    asymmetric (moving to `ML-DSA`) wherever verifiers shouldn't be able to
    issue.
- **Agility & signatures (highest effort):** widen DB/header/buffer limits,
  remove static cert pins, add versioned algorithm envelopes, then transition
  to `ML-DSA` (FIPS 204) / `SLH-DSA` (FIPS 205) / `LMS`/`XMSS` (firmware).
- **Vendor-owned:** write the fix as the exact question to send the vendor,
  plus anything we can do meanwhile (e.g., make our side accept more than one
  algorithm).
