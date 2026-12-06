# pqc-migration v0.1.0-beta.1 (Pre-release)

`pqc-migration` is a Python 3.8+ standard-library-only Agent Skill for post-quantum cryptography (PQC) readiness audits.

## What It Does
- **Static repository scanner (`pqc-migration/scripts/scan_repo.py`)**: Scans source code, TLS configs (NGINX, HAProxy, Envoy, Caddy, Kubernetes, Terraform), Dockerfiles, and dependency manifests for classical asymmetric cryptography (RSA, ECC, DH, Ed25519, PGP) and categorizes findings into `DO NOW`, `PLAN LATER`, `KEEP FLEXIBLE`, and `SKIP`.
- **Live TLS 1.3 probe (`pqc-migration/scripts/check_tls.py`)**: Uses local `openssl` (3.5+ required for PQ KEM tests) to test whether a live endpoint negotiates `X25519MLKEM768` (`UNTESTABLE_LOCALLY` if local `openssl` < 3.5.0).
- **7-block compact report (`pqc-migration/SKILL.md`)**: Outputs `VERDICT`, `DO NOW`, `PLAN LATER`, `KEEP FLEXIBLE`, `SKIPPED`, `VERIFY`, and `NOT CHECKED` (~25 lines default) with `expand <BLOCK>` support and `references/replacements.md` migration recipes.
- **Manual-only slash commands (`pqc-migration/commands/`, `pqc-migration/scripts/install_commands.py`)**: Sets `disable-model-invocation: true` in `SKILL.md` and `allow_implicit_invocation: false` in `agents/openai.yaml` to prevent auto-activation.

## Release Asset
- File: `pqc-migration.skill`
- SHA-256: `bd7501e2af49700e1dbe9d84b6a9929a7fd4fbe9d7a42519c0fb4cfa7372fe2c`

## Install Paths per Agent

Run `python pqc-migration/scripts/install_commands.py --agent <name> --dest <project_dir>` (or `--global` for user home, `--dry-run` to preview):

| Agent | Command | Project Path | Global Path |
| :--- | :--- | :--- | :--- |
| **Claude Code** | `/pqc-scan`, `/pqc-tls`, `/pqc-expand` | `.claude/commands/` | `~/.claude/commands/` |
| **Gemini CLI** | `/pqc:scan`, `/pqc:tls`, `/pqc:expand` | `.gemini/commands/pqc/` | `~/.gemini/commands/pqc/` |
| **Antigravity** | `/pqc-scan`, `/pqc-tls`, `/pqc-expand` | `.agent/workflows/` | `~/.gemini/config/global_workflows/` |
| **Codex CLI** | `$pqc-migration` | `.codex/skills/pqc-migration/` | `~/.codex/skills/pqc-migration/` |
| **Cursor** | `/pqc-scan`, `/pqc-tls`, `/pqc-expand` | `.cursor/commands/` | `~/.cursor/commands/` |
| **GitHub Copilot (VS Code)** | `/pqc-scan`, `/pqc-tls`, `/pqc-expand` | `.github/prompts/*.prompt.md` | IDE profile (unverified) |
| **Windsurf** | `/pqc-scan`, `/pqc-tls`, `/pqc-expand` | `.windsurf/workflows/` | `~/.codeium/windsurf/global_workflows/` |
| **Cline** | `/pqc-scan.md`, `/pqc-tls.md`, `/pqc-expand.md` | `.clinerules/workflows/` | `~/Documents/Cline/Workflows/` |
| **Roo Code** | `/pqc-scan`, `/pqc-tls`, `/pqc-expand` | `.roo/commands/` | `~/.roo/commands/` |
| **OpenCode** | `/pqc-scan`, `/pqc-tls`, `/pqc-expand` | `.opencode/commands/` | `~/.config/opencode/commands/` |

For **Claude.ai**, enable **Code execution and file creation** under **Settings > Capabilities**, upload `pqc-migration.skill` under **Settings > Capabilities > Skills**, and toggle the skill on.

## Known Limitations
- **Slash commands not live-invoked**: Claude Code (`/pqc-scan`) and Gemini CLI (`/pqc:scan`) slash commands (as well as Codex, Cursor, Copilot, Windsurf, Cline, Roo Code, and OpenCode) have only been verified against official documentation and `selftest.py` structural checks, not live-invoked.
- **Antigravity argument interpolation unverified**: The `.agent/workflows/pqc-*.md` command files are installed and path-verified, but argument interpolation for `/pqc-scan <path>` is unverified in a live Antigravity session.
- **Claude.ai `disable-model-invocation` unverified**: Official Claude docs document `disable-model-invocation: true` for Claude Code; whether the Claude.ai web `.zip`/`.skill` uploader honors or rejects this frontmatter field is unverified.
- **`age` scanner precision below target**: On `FiloSottile/age`, `src` precision is `9/13 = 69.2%` against the `80%` target (miss).
- **Benchmark scope**: Actionability benchmarks cover 3 primary repos (`node-express-boilerplate`, `django-oauth-toolkit`, `FiloSottile/age`) with `n=2` runs per condition; Condition `A` (no skill) actionability (`~2.33`) is estimated from the Stage 1.5 0–5 blind score rather than re-scored on the 36-run 0–4 pass. On 2 harder-recall fresh repos (`authelia`, `nginxinc/kubernetes-ingress`, `n=2` each, blind), `B_7c` scored `22/36 (61.1%)` recall vs `C`'s `34/36 (94.4%)` due to the ~25-line default summary cap.
- **Windows skips live handshake tests**: `selftest.py` skips the 4 live OpenSSL `s_server` PQ handshake tests on Windows when local `openssl` is `< 3.5.0` (`60` offline checks pass on Windows; all `64` checks pass on WSL with OpenSSL 3.5.0).
