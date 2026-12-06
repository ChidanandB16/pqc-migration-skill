<div align="center">
  <img src="./assets/pqc-logo.png" alt="PQC Migration Skill Logo" width="108" height="108" />
  <h1>pqc-migration</h1>
  <p><strong>Post-Quantum Cryptography Audit &amp; Migration Skill for Coding Agents</strong></p>
  <p>A Python 3.8+ standard-library-only Agent Skill that scans repositories for RSA, ECC, DH, and Ed25519 usages, probes live TLS 1.3 endpoints for <code>X25519MLKEM768</code>, and produces a prioritized migration plan.</p>
  <p>
    <a href="https://github.com/sujalmallick/pqc-migration-skill"><img src="https://img.shields.io/badge/Python-3.8%2B%20(stdlib%20only)-3776AB?logo=python&logoColor=white" alt="Python 3.8+" /></a>
    <a href="pqc-migration/SKILL.md"><img src="https://img.shields.io/badge/Manual--Only-Slash%20Commands-818CF8" alt="Manual-Only Slash Commands" /></a>
    <a href="pqc-migration/scripts/selftest.py"><img src="https://img.shields.io/badge/Self--Tests-Passing-22C55E" alt="Self-Tests" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT License" /></a>
  </p>
</div>

---

## Problem Addressed

Generic coding agents asked to audit a repository for post-quantum readiness often:
1. Flag **symmetric crypto** (`HS256`, `AES-256`, `bcrypt`) as quantum-vulnerable false alarms.
2. Mix up **urgent confidentiality** ("harvest now, decrypt later" in TLS key exchange or RSA-OAEP data encryption) with **less-urgent authentication** (short-lived JWTs or public TLS certificates).
3. **Overclaim** ("quantum-safe") when only TLS key exchange is hybrid (`X25519MLKEM768`) while certificates remain RSA/ECDSA.

`pqc-migration` provides a heuristic regex repo scanner, a live `openssl` TLS probe, strict anti-overclaiming rules, and concrete server/code replacement recipes.

---

## Triage Model

| Bucket | Scope | Action |
| :--- | :--- | :--- |
| **Do now** | TLS key exchange, RSA-OAEP / ECDH data encryption, SSH key exchange, VPNs | Fix this sprint (e.g., hybrid `X25519MLKEM768`) |
| **Plan** | Long-lived signatures (code/firmware/doc signing, internal CA roots), 10+ year secrets | Schedule and pick tech (`ML-DSA-65` / `SLH-DSA`) |
| **Stay agile** | JWT signing, public TLS certificates, short-lived auth | Make algorithm configurable; wait for ecosystem |
| **Ignore** | Symmetric crypto (`AES-256`, `SHA-2/3`, `HS256`), test fixtures, vendored code | Note and skip |

---

## How to Use

### 1. Clone

```bash
git clone https://github.com/sujalmallick/pqc-migration-skill.git
```

### 2. Use with `/` Commands (Manual-Only)

`pqc-migration` sets `disable-model-invocation: true` in [SKILL.md](pqc-migration/SKILL.md) and `allow_implicit_invocation: false` in [agents/openai.yaml](pqc-migration/agents/openai.yaml) so it runs only when explicitly invoked.

```bash
# Preview installation (never overwrites without --force)
python pqc-migration/scripts/install_commands.py --agent all --dest /path/to/project --dry-run

# Install for a specific agent (e.g. claude, gemini, codex, cursor, antigravity)
python pqc-migration/scripts/install_commands.py --agent claude --dest /path/to/project
```

Commands:
- `/pqc-scan [path]` (`/pqc:scan` in Gemini CLI, `$pqc-migration` in Codex): Audit a repository and deliver a migration plan.
- `/pqc-tls <host[:port] | https://host:port>` (`/pqc:tls`): Probe a live server for hybrid `X25519MLKEM768` key exchange.
- `/pqc-expand <BLOCK>` (`/pqc:expand`): Expand one block (`VERDICT`, `DO NOW`, `PLAN LATER`, `KEEP FLEXIBLE`, `SKIPPED`, `VERIFY`, `NOT CHECKED`) from the last report.

### 3. Run the Scripts Directly

```bash
# Self-test (note: on Windows without OpenSSL 3.5+, live s_server handshake tests are skipped)
python pqc-migration/scripts/selftest.py

# Scan a repository (compact summary by default; --full or --json for all hits)
python pqc-migration/scripts/scan_repo.py /path/to/repo
python pqc-migration/scripts/scan_repo.py /path/to/repo --full
python pqc-migration/scripts/scan_repo.py /path/to/repo --json

# Probe a live TLS endpoint (requires local OpenSSL 3.5+ to test X25519MLKEM768)
python pqc-migration/scripts/check_tls.py https://example.com:443
```

---

## Agent Support: Docs-Verified, Not Live-Tested

Slash commands and agent configurations are **docs-verified, not live-tested** in external agent CLIs:

| Agent | Format & Project Path | Docs-Verified | Live-Tested | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Claude Code** | `.claude/commands/*.md` | Yes (`code.claude.com`) | No | `disable-model-invocation: true` in `SKILL.md` |
| **Codex CLI** | `.codex/skills/pqc-migration/` | Yes (Codex docs) | No | `allow_implicit_invocation: false` in `agents/openai.yaml` |
| **Gemini CLI** | `.gemini/commands/pqc/*.toml` | Yes (`geminicli.com`) | No | Never installs into `.gemini/skills/` |
| **Antigravity** | `.agent/workflows/*.md` | Path verified (`migrate-workflows`) | No | Uses plain prose (arg interpolation unverified) |
| **Cursor** | `.cursor/commands/*.md` | Yes (Cursor docs) | No | Command files only |
| **GitHub Copilot** | `.github/prompts/*.prompt.md` | Project path yes | No | Global IDE profile path unverified |
| **Windsurf** | `.windsurf/workflows/*.md` | Project path yes | No | Global path unverified |
| **Cline** | `.clinerules/workflows/*.md` | Project path yes | No | Global path unverified |
| **Roo Code** | `.roo/commands/*.md` | Yes (Roo Code docs) | No | Command files only |
| **OpenCode** | `.opencode/commands/*.md` | Yes (`opencode.ai`) | No | Command files only |

---

## Benchmark Summary

### 1. Recall on Multi-Surface Repos (`pomerium` @ `f0dd3f22`, `traefik-helm` @ `49257540`; `n=2`, blind)

| Condition | All-GT Recall | In-Scope Recall | False Alarms | Input Tokens (Avg) | Output Tokens (Avg) | Active Time (Avg) | Report Lines |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **C** (rules only, unconstrained) | **90.6%** (`29.0/32`) | **86.4%** (`19.0/22`) | 0 | 104.7k | 13.4k | 126.2s | 68.2 |
| **C7** (rules only, ~25-line 7-block cap) | 79.7% (`25.5/32`) | 72.7% (`16.0/22`) | 2 | 78.3k | 7.7k | 97.5s | 23.8 |
| **B_7c** (current skill, ~25-line cap) | 62.5% (`20.0/32`) | 50.0% (`11.0/22`) | 0 | 89.2k | 7.4k | 122.8s | 24.0 |
| **V1** (grep-uncovered prompt, ~25-line cap) | 78.1% (`25.0/32`) | 68.2% (`15.0/22`) | 0 | 81.5k | 9.0k | 136.8s | 25.2 |
| **V1 + expand FINDINGS** (2-turn) | 75.0% (`24.0/32`) | 63.6% (`14.0/22`) | 1 | 156.5k | 11.2k | 152.5s | 66.5 |

- **Cap & recall note:** The ~25-line 7-block cap is **a cause** of the recall drop (`C` `86.4%` -> `C7` `72.7%`, `n=2`, `2` repos, `22` in-scope items, where `1` item = `4.5` percentage points), alongside regex scanner gaps on non-standard TLS/PKI/CI constructs (`B_7c` `50.0%`). On a separate `n=2` blind check (`authelia` @ `e20bff18`, `nginxinc/kubernetes-ingress` @ `fbae6103`), `B_7c` likewise trailed `C` (`57.1%` vs `96.4%` in-scope; `61.1%` vs `94.4%` All-GT).

### 2. Actionability & Token Cost (`node-express-boilerplate`, `django-oauth-toolkit`, `FiloSottile/age`; `n=2`, blind)

| Condition | Input Tokens (Avg) | Output Tokens (Avg) | Time (Avg) | Actionability (0–4, Fair / Strict) | False Alarms | Overclaiming | Report Lines |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **A** (no skill, Stage 1.5 blind) | 203.1k | 23.5k | 165.0s | ~2.33\* / — | 1–3 in 5/6 runs | 1 | — |
| **C** (rules only) | 84.7k | 9.4k | 113.8s | 3.17 / 2.50 | 0 | 0 | 76.5 |
| **D** (rules + `replacements.md`) | 87.0k | 9.3k | 101.3s | 3.50 / — | 0 | 0 | 89.8 |
| **B(2a)** (full report) | 65.8k | 7.3k | 76.7s | 4.00 / — | 0 | 0 | 97.0 |
| **B_7c** (7-block default) | 64.1k | 6.5k | 65.2s | 3.17 / 2.83 | 0 | 0 | 22.5 |
| **B_7c + expand DO NOW** (2-turn) | 69.4k | 8.3k | 74.0s | 3.83 / — | 0 | 0 | 22.5 (default) |

\* `A`'s actionability is estimated from the Stage 1.5 0–5 blind score; `A` was not part of the 36-run 0–4 re-score.

- **Scanner precision/recall:** Fresh un-tuned runs on `go-jose` (`4/4 = 100%` recall, `19/23 = 82.6%` precision) and `terraform-aws-cloudfront-s3-cdn` (`2/2 = 100%` recall, `4/4 = 100%` precision); `age` `src` precision remains **`9/13 = 69.2%` (a miss against the `80%` target)**.
- **Slash-command live testing:** All slash commands are **docs-verified, not live-tested** (Claude Code `/pqc-scan` and Gemini CLI `/pqc:scan` were not live-invoked; Antigravity argument interpolation is unverified).

---

## License

MIT License — see [LICENSE](LICENSE).
