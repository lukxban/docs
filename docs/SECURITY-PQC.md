# Post-quantum cryptography (PQC) readiness

Repo-specific note for **lukxban/docs**, derived from the fleet PQC readiness audit (2026-12-05). **Docs only — no crypto code changes in this PR.**

## Allowlist (this pass)

Only these public-key algorithms are accepted:

| Algorithm | Status in this repo |
|-----------|---------------------|
| NIST **P-384** | Not observed |
| **RSA-3072** (explicit) | Not observed |
| **ML-KEM\*** | Not observed |
| **ML-DSA\*** | Not observed |

Anything else with evidence is a finding. HMAC/SHA-256, password hashes, and `openssl rand` are **not** public-key findings.

## Findings for this repository

| Category | Algorithm | Location | Severity | Notes |
|----------|-----------|----------|----------|-------|
| — | — | — | — | **No non-allowlisted public-key algorithms found** in paths scanned |

**Summary from evidence:** content/documentation site (Mintlify). Tree scan + spot checks found **0** flagged PK references and **0** allowlisted PK references. Content-only repos may still omit runtime TLS config (edge TLS is typically classical platform default elsewhere in the fleet).

## Evidence

- Fleet audit: project store `docs/pqc-readiness-audit.md`
- Per-repo evidence: `internal/pqc/repos/lukxban__docs.md`
- Inventory: `internal/pqc/repo-inventory.json`

## Next steps

1. Keep this doc updated when crypto, TLS, SSH, or signing config lands in-repo.
2. Prefer library/config upgrades over hand-rolled crypto; wait for explicit migration go-ahead before code changes.
3. When hosting/CDN offers TLS 1.3 hybrid KEX (`X25519MLKEM768`), document or enable it at the platform layer (not required for this docs-only tree today).
4. No in-repo migration PR is required until PK material appears.
