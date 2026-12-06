<div align="center">
  <img src="docs/pqc-logo.svg" alt="PQC Migration Skill Logo" width="108" height="108" />
  <h1>pqc-migration</h1>
  <p><strong>Post-Quantum Cryptography Audit &amp; Migration Skill for Coding Agents</strong></p>
  <p>A Python 3.8+ standard-library-only Agent Skill that scans repositories for RSA, ECC, DH, and Ed25519 usages, probes live TLS 1.3 endpoints for <code>X25519MLKEM768</code>, and produces a prioritized migration plan.</p>
  <p>
    <a href="https://github.com/sujalmallick/pqc-migration-skill"><img src="https://img.shields.io/badge/Python-3.8%2B%20(stdlib%20only)-3776AB?logo=python&logoColor=white" alt="Python 3.8+" /></a>
    <a href="pqc-migration/SKILL.md"><img src="https://img.shields.io/badge/Manual--Only-Slash%20Commands-818CF8" alt="Manual-Only Slash Commands" /></a>
    <a href="pqc-migration/scripts/selftest.py"><img src="https://img.shields.io/badge/Self--Tests-Passing-22C55E" alt="Self-Tests" /></a>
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

## Agent Support: Docs-Verified vs. Live-Tested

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

## Benchmark Summary (Scoped)

- **Scope:** 3 pinned repos (`node-express-boilerplate`, `django-oauth-toolkit`, `FiloSottile/age`), `n=2` fresh runs per condition (`A` no skill, `B` full skill, `C` rules only, `D` rules + `replacements.md` without scripts), plus 2 fresh un-tuned scanner runs (`go-jose`, `terraform-aws-cloudfront-s3-cdn`).
- **A vs. B:** `B` had `0` false alarms (vs. `1–3` in 5/6 `A` runs), `3/3` bucket accuracy across all 6 runs, `0` overclaiming, and `4.0/4` actionability (`A` actionability estimated from 3/5 scale).
- **D vs. B(2a):** `replacements.md` accounted for most of the actionability gain (`3.83/4` for `D` vs. `4.0/4` for `B(2a)`). The Stage 2a scanner reduced input tokens by `27%–34%` on `django-oauth-toolkit` and `age`, and achieved `100%` recall on both fresh repos (`19/23 = 82.6%` precision on `go-jose`, `4/4 = 100%` on `terraform-aws-cloudfront-s3-cdn`; `9/13 = 69.2%` on `age` vs. the `80%` target).
