---
description: "Probe a live TLS server for hybrid post-quantum key exchange (X25519MLKEM768)"
agent: "agent"
argument-hint: "<host[:port] | https://host:port>"
---
Read `SKILL.md` and follow all `SKILL.md` rules (report UNTESTABLE_LOCALLY honestly; never claim "quantum-safe" from hybrid key exchange alone). Run `scripts/check_tls.py` on the requested target.
