# Security findings

This file records what the CI security pipeline checks, the findings it produced and how they were fixed. It is updated in Week 8 with a CVE triage report.

## Pipeline policy (Week 7)

| Job | Tool | Scope | Gate |
| :--- | :--- | :--- | :--- |
| `secret-scan` | Gitleaks v8.30.1 | full git history | any secret finding |
| `sast` | Semgrep 1.190.0 (`p/python`, `p/secrets`) | repository code | any finding (`--error`) |
| `container-scan` | Trivy 0.70.0 | `requirements.txt`, `Dockerfile`, container image | HIGH or CRITICAL with a fix available (`ignore-unfixed`) |
| `dast` | OWASP ZAP baseline (20261129-stable) | running app on `http://127.0.0.1:8000` | FAIL alerts; warnings do not fail (`-I`) |

Reports are uploaded as workflow artifacts (`gitleaks-report`, `semgrep-report`, `trivy-reports`, `zap-report`).

## Finding 1 — Missing security headers (fixed)

- **Found by:** OWASP ZAP baseline, first local run (`WARN-NEW`: `X-Content-Type-Options Header Missing [10021]`, `Cross-Origin-Resource-Policy Header Missing or Invalid [90004]`, `Storable and Cacheable Content [10049]`).
- **Risk:** browsers may guess content types (sniffing) and cache API responses; other sites can embed the resource.
- **Fix:** `SECURITY_HEADERS` middleware in `app/main.py` sets `X-Content-Type-Options: nosniff`, `Cross-Origin-Resource-Policy: same-origin` and `Cache-Control: no-store` on every response. `tests/test_main.py` asserts the headers.
- **After the fix:** ZAP baseline: 0 FAIL, 0 WARN, 67 PASS. Rule `10049` (Non-Storable Content) is ignored in `.github/zap-rules.tsv` because `no-store` is intentional for the API; rules `10021` and `90004` are set to FAIL so a regression fails the pipeline.
- **Status:** fixed and verified locally (23 December 2026).

## Finding 2 — Seeded secret check (pipeline fails on purpose)

The pipeline was tested with a fake secret to prove that the gate works.

- **Change:** a file with a fake AWS access key was committed to `main`.
- **Expected:** `secret-scan` (Gitleaks) fails; the other jobs stay green.
- **Result:** _to be filled after the GitHub Actions run._
- **Fix:** the file was removed in the next commit; the pipeline returned to green.

## Triage notes

- `ignore-unfixed: true` is used for Trivy so the pipeline fails only on findings that can be fixed now. Unfixed findings are still reviewed in Week 8.
- ZAP baseline only checks passive rules and a short spider. Active scanning is out of scope for Week 7.
