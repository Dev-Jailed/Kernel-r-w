# Tests

Tests in this project begin with identity and integrity checks.

## Initial test groups

1. **Identity** — confirm the exact hardware identifier and OS build.
2. **Environment** — record process architecture and available documented interfaces.
3. **Boundary** — verify and record expected access-denied behavior without bypass attempts.
4. **Integrity** — hash reports and confirm that stored artifacts have not changed.

## Result labels

- `PASS`: the stated non-invasive check completed and matched its expected result.
- `FAIL`: the check ran and did not match its expected result.
- `BLOCKED`: the platform denied access or a prerequisite was unavailable.
- `UNKNOWN`: insufficient evidence to make a determination.

A passing diagnostic test does not establish kernel R/W.
