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

## Finding 2 — Seeded secret check (pipeline fails on purpose, verified)

The pipeline was tested with a fake secret to prove that the gates work. The test ran on a separate branch and pull request, so `main` history never contained the secret.

- **Change:** branch `demo/seeded-secret` (pull request) added `demo/leaked_key.txt` with a fake GitHub token (`ghp_…`, not a real credential). Commit `b31646d`.
- **Expected:** `secret-scan` (Gitleaks) fails; the other jobs stay green.
- **Result (PR run, 23 December 2026):** failed as expected. 2 failing, 3 successful checks.
  - `Secret scan (Gitleaks)`: **failed** — 1 leak, rule `github-pat`, entropy 5.07, `demo/leaked_key.txt` line 1, exit code 1.
  - `Vulnerability scan (Trivy)`: **failed** — its secret scanner found the same token on the filesystem (exit code 1). A leaked secret trips two gates.
  - `Unit tests`, `SAST (Semgrep)` and `DAST (OWASP ZAP baseline)`: **passed**.
- **Cleanup:** the branch was deleted without merging; the pull request closed and no `main` commit contains the secret. `main` stayed green (run #2 on `7652012`, 5 of 5 jobs).
- **Lesson:** `secret-scan` reads the full git history, so a secret ever committed to `main` would keep the gate red. A throwaway branch + pull request proves the gate without polluting `main`.

## Triage notes

- `ignore-unfixed: true` is used for Trivy so the pipeline fails only on findings that can be fixed now. Unfixed findings are still reviewed in Week 8.
- ZAP baseline only checks passive rules and a short spider. Active scanning is out of scope for Week 7.
