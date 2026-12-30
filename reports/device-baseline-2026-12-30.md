# Device access baseline — 2026-12-30

## Device identity

| Field | Observed value |
|---|---|
| ProductType | iPhone13,2 |
| Hardware model | D53gAP |
| CPU architecture | arm64e |
| iOS version | 27.0 |
| Build | 24A5355q |
| Kernel string | Darwin 24A5355q |
| Active pwnsh method | hotd0g |
| Reported access context | /var/mobile |
| Shell user | mobile |

## Read/access observations

### Public system metadata

Path: `/System/Library/CoreServices/SystemVersion.plist`

- `stat` succeeded.
- Reported owner/group: `root:wheel`.
- Reported mode: `0444`.
- File size: 620 bytes.

### Protected diagnostics directory

Path: `/private/var/db/diagnostics`

- `stat` succeeded and returned directory metadata.
- Reported owner/group: `_logd:_logd` (UID/GID 272).
- Reported mode: `0751`.
- Directory listing failed with `Operation not permitted`.

## Interpretation

The observations show that pwnsh can inspect selected system metadata while access to the protected diagnostics directory contents is denied. This is consistent with the currently reported `/var/mobile` access context.

These results do **not** demonstrate root access, kernel memory read, kernel memory write, or a working KRW primitive. No protected files were modified.

## Next validation

Continue with non-invasive capability and filesystem-boundary checks. Record command, exact output, device/build, and timestamp for each observation. Treat unknown or ambiguous results as UNKNOWN rather than PASS.
