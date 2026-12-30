# Kernel R/W

Research workspace for understanding and validating kernel read/write capabilities on a specifically identified iOS device.

## Initial target

- Device: iPhone 12, identifier `iPhone13,2`
- SoC: Apple A14
- Architecture: arm64e
- OS: iOS 27.0
- Build: `24A5355q`

These values are the current test target, not proof that a kernel read/write primitive exists or is supported.

## Project layout

- `device/` — device and OS identity notes; only documented, non-invasive observations.
- `diagnostics/` — safe environment and capability diagnostics.
- `krw/` — design notes and interface requirements for a future, independently validated KRW backend.
- `tests/` — reproducible checks, expected results, and integrity validation.
- `docs/` — architecture, scope, and research notes.

## Current status

**Stage 0 — repository foundation.** Documentation and test boundaries are being established. No exploit, kernel primitive, offsets, payloads, or device modifications are included.

## Safety and validation rules

1. Never assume offsets or layouts from a different device or build apply to this target.
2. Keep diagnostics read-only and non-invasive unless a separately reviewed test explicitly establishes a safe environment.
3. Do not write to arbitrary kernel addresses or alter live kernel state.
4. Record exact device/build identity, test conditions, results, and integrity hashes.
5. A successful build or app launch is not evidence of kernel R/W.

## Milestones

- [x] Establish project scope and target profile.
- [ ] Record verified device identity and available diagnostic capabilities.
- [ ] Define a minimal KRW interface contract (without implementing a primitive).
- [ ] Add reproducible, non-invasive validation tests.
- [ ] Review evidence before considering any backend integration.
