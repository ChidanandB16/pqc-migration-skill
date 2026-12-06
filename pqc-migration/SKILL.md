---
name: pqc-migration
description: Audit any codebase, server, or website for quantum-vulnerable cryptography (RSA, ECDSA, ECDH, DH, Ed25519) and produce a prioritized migration plan to post-quantum cryptography (ML-KEM, ML-DSA, SLH-DSA, hybrid TLS). Use this skill whenever the user mentions post-quantum, PQC, quantum-safe, quantum-resistant, Kyber, Dilithium, ML-KEM, ML-DSA, "harvest now decrypt later", migrating off RSA, crypto agility, or asks whether their app, API, website, TLS setup, JWTs, SSH keys, or code signing are safe from quantum computers, even if they don't say "audit" or "migration".
argument-hint: "[path | https://host:port] [--json] [--fail-on HIGH]"
disable-model-invocation: true
---

# Post-quantum migration (RSA/ECC to PQC)

Goal: find every place a repo or deployment relies on quantum-vulnerable public-key crypto,
rank them by real risk, and give the user a concrete, ordered plan with exact changes.

## Core idea (explain this to the user in plain words)

Two different risks, two different urgencies:

1. **Confidentiality** (key exchange, RSA/ECDH-encrypted data): attackers can record traffic
   today and decrypt it once a large quantum computer exists ("harvest now, decrypt later").
   **Urgent: fix now.** This is cheap: hybrid `X25519MLKEM768` in TLS is mostly a
   version/config change.
2. **Authentication** (certificates, JWT signatures, code signing): can only be forged
   *after* such a computer exists. **Less urgent**, but long-lived signatures (firmware,
   code signing, signed documents, root keys) should be planned early. Public web
   certificates cannot move yet, because mainstream browsers don't support PQ certificates.
   Verify the current state with a quick search before stating this as fact.

Symmetric crypto (AES-256, SHA-2/3) is fine. Don't flag it.

## Workflow

### 1. Inventory
Script paths are relative to this skill's folder (use the absolute path if you're
elsewhere). Use `python` on Windows, `python3` elsewhere. On a new machine, first run
`python scripts/selftest.py` and confirm it prints "All self-tests passed." If it doesn't,
tell the user the scanner is unreliable here. Setup help for other agents is in
`references/agent-setup.md`.

Route `$ARGUMENTS` when invoked as a slash command:
- If `$ARGUMENTS` is a URL (`https://...`) or `host:port`, run `scripts/check_tls.py $ARGUMENTS`.
- Otherwise treat `$ARGUMENTS` as a repository path (default `.`) and run `scripts/scan_repo.py` on it.

Run the scanner on the repo (stdlib Python, no installs):

```bash
python scripts/scan_repo.py <repo_path>            # markdown report
python scripts/scan_repo.py <repo_path> --json     # full machine-readable output
```

If the user has a live site or API, also check it:

```bash
python scripts/check_tls.py example.com            # or host:port
```

`check_tls.py` needs local OpenSSL 3.5+ to test the hybrid group. On older OpenSSL it says
`UNTESTABLE_LOCALLY` and still reports the classical handshake and certificate type. Relay
that honestly instead of claiming "not supported".

The scanner is regex-based: **treat hits as leads, not proof.** Open the flagged files and
read the context before classifying. Also look for what it can't see: TLS terminated at a
CDN/load balancer, secrets managers, HSM/KMS key types, third-party SaaS, mobile apps,
IoT/firmware, and database or backup encryption.

### 2. Triage
Sort every confirmed finding into one bucket:

| Bucket | What goes here | Action |
|---|---|---|
| **Do now** | TLS key exchange, RSA/ECDH-encrypted data or key wrapping, SSH key exchange, VPNs | Fix this sprint |
| **Plan** | Long-lived signatures (code/firmware/doc signing, internal CA roots), data that must stay secret 10+ years | Schedule, pick tech |
| **Stay agile** | JWT signing, TLS certificates, short-lived auth | Make algorithm swappable; wait for ecosystem |
| **Ignore** | Symmetric crypto, hashing, test fixtures, vendored code | Note and skip |

Ask the user (once, briefly) only if it changes the plan: how long must the data stay
secret, and where is TLS terminated.

### 3. Recommend replacements
Read `references/replacements.md` for the mapping table, per-server config snippets, library
support notes, and pitfalls. Use it to give exact config lines or code changes for the user's
actual stack, not generic advice.

### 4. Deliver the plan
Keep the default report minimal, modular, and around ~25 lines (fits on one screen) in
plain words. Use these 7 fixed blocks in order (skip a block only if empty):

1. `VERDICT:` one sentence (e.g. "2 urgent fixes, 1 to plan, 2 to keep flexible.").
2. `DO NOW` (max 5 lines): `- <file:line> | <current algo/state> -> <replacement + min version/config> | <one-phrase action>`
3. `PLAN LATER`: one line each (`- <file:line> | <current> -> <replacement> | <when/why>`).
4. `KEEP FLEXIBLE`: one line each (things to make swappable, not change yet).
5. `SKIPPED:` one line count and reason (e.g. "41 harmless hits (tests, docs, symmetric crypto).").
6. `VERIFY`: 1–3 exact commands the user can run to confirm the fix.
7. `NOT CHECKED:` one line on what the scan could not see (CDN, cloud keys, third-party services).

Rules for this format:
- Keep long snippets, multi-line diffs, and full server config blocks behind `expand`
  (put the exact target `file:line`, algorithm/version, and one-phrase action inline).
  If a term is needed (e.g. "harvest now, decrypt later"), explain it once in a few words.
- End with: `Say "expand DO NOW" (or any block) for details, exact diffs, or file locations.`
- When the user asks to expand a block, show **only** that block in detail from what you
  already read (without re-scanning the repo): exact config/code diffs, `file:line`,
  version requirements, and the reason.
- If the user asked for changes in the code, make minimal diffs and re-run `scan_repo.py`.

## Rules

- **Never write your own crypto.** Use maintained libraries (OpenSSL 3.5+, BoringSSL/AWS-LC,
  Go `crypto/mlkem`, Bouncy Castle, liboqs for prototypes).
- **Hybrid for key exchange**: keep the classical half (X25519) alongside ML-KEM.
- **Default parameter sets**: ML-KEM-768, ML-DSA-65. SLH-DSA when the most conservative
  assumptions matter.
- **Don't oversell**: don't claim a site is "quantum-safe" because key exchange is hybrid
  while its certificate is still RSA. Say precisely which half is done.
- **Don't scare**: current quantum computers can't break RSA-2048. The reason to move now
  is recorded traffic and slow migrations, not an imminent break.
- **Verify current facts** (browser/CA/library support changes fast) with a web search when
  one is available, and say what you checked.
- **Never print private key contents** from files the scanner flags. Recommend removing and
  rotating committed private keys.
