# Postmortem: first CI run failed on tests and SAST

- **ID:** PM-003
- **Date:** 2026-12-23
- **Severity:** low (pipeline blocked on `main`, no production impact)
- **Status:** closed
- **Related workflow:** `.github/workflows/ci.yml`
- **Related docs:** `docs/security-findings.md`

## Summary

The first GitHub Actions run of the security pipeline (`19831a5`) passed 3 of 5 jobs. `Unit tests` failed with `ModuleNotFoundError: No module named 'app'`, and `SAST (Semgrep)` failed with `Permission denied: 'reports/semgrep.sarif'`. The local checks had passed because they used different commands and a different Semgrep image. A fix commit (`7652012`) added `pytest.ini` and switched Semgrep to the root image. The next run passed 5/5 in 1 min 39 s.

## Impact

- The push to `main` had a red pipeline for the time between the two runs.
- No security gate was skipped: Gitleaks, Trivy and ZAP still ran and passed.
- No users or deployed service were affected.

## Timeline

| Time | Event |
| :--- | :--- |
| Push `19831a5` | Run #1 starts: 3/5 jobs green, 2 red |
| Same session | Failure logs read: pytest import error and Semgrep report write error |
| Fix commit `7652012` | `pytest.ini` (`pythonpath = .`, `testpaths = tests`) added; Semgrep image changed from `semgrep/semgrep:1.190.0-nonroot` to `semgrep/semgrep:1.190.0` |
| Push `7652012` | Run #2: 5/5 green, 1 min 39 s |

## Root cause

1. **Unit tests:** locally the tests ran with `python -m pytest`, which adds the current directory to `sys.path`. In CI the workflow calls the `pytest` console script, which does not. The `app` package could not be imported.
2. **SAST:** the `-nonroot` Semgrep image runs as an unprivileged user. The workflow mounts `reports/` from the runner into the container, and that directory is owned by the runner user, so the container could not write `reports/semgrep.sarif`.

Both problems were environment differences between the local commands and the CI steps.

## Detection

The `Unit tests` and `SAST (Semgrep)` jobs failed on the first run and showed the errors in the job logs.

## Resolution

- Added `pytest.ini` with `pythonpath = .` and verified with the `pytest` console command locally: 6 passed.
- Switched the Semgrep container to the root image (`semgrep/semgrep:1.190.0`) so it can write the report into the mounted `reports/` directory.
- Commit `7652012` pushed to `main`; run #2 green.

## Action items

| Action | Status |
| :--- | :--- |
| Run tests locally with the same command as CI (`pytest`, not only `python -m pytest`) | done |
| Keep scanner images pinned to a fixed version | done |
| Use the same Semgrep image locally and in CI (README local commands match the workflow) | done |

## Lessons learned

- Running the tool is not enough; run it the same way CI runs it (same command, same image, same user).
- A red pipeline is a finding too: record the cause and fix in the postmortem, not only in the chat.
- The later seeded-secret check showed the secret gate works; this incident did not involve a missed secret.
