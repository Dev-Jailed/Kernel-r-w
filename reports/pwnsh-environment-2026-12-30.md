# pwnsh environment diagnostics — 2026-12-30

## Device
- Product type: `iPhone13,2`
- Hardware model: `D53gAP`
- Architecture: `arm64e`
- iOS: `27.0`
- Build: `24A5355q`
- Reported kernel: `Darwin 24A5355q`

## Active access method
- Method: `hotd0g`
- Access level: `/var/mobile`
- User: `mobile`
- Shell: `pwnsh`
- `HOME` and `PWD`: same application-container path under `/var/mobile/Containers/Data/Application/`

## Available command surface
The pwnsh help output lists filesystem inspection, plist, Mach-O, app/container inventory, logs, environment, and snapshot/diff commands. `id`, `sw_vers`, and `sysctl` were not available as commands in this shell. `gestalt`, `fastfetch`, `uname`, `stat`, `containers`, and `env` returned diagnostic output.

## Observed access checks
- `/System/Library/CoreServices/SystemVersion.plist`: `stat` succeeded; regular file, owner `root:wheel`, mode `0444`.
- `/private/var/db/diagnostics`: directory metadata was visible (`_logd`, mode `0751`), but listing contents returned `Operation not permitted`.
- Current pwnsh working directory: inside the app's `Documents/Data/Application` container; `stat .` succeeded and reported owner `mobile` (UID 501), mode `0755`.
- `containers` reported 1,570 entries. This is an inventory count, not proof that all listed container contents are readable.

## Interpretation and limits
The active method reports `/var/mobile` access. These observations establish selected filesystem metadata/read access and a protected-directory boundary. They do **not** establish root, kernel memory read, kernel memory write, or a working KRW primitive. No exploit, bypass, kernel-memory operation, or filesystem modification was performed as part of these checks.

## Next validation
Continue with non-invasive, read-only checks of the current app container and documented container visibility. Record exact command output and classify each result as `PASS`, `FAIL`, `BLOCKED`, or `UNKNOWN`. Do not infer access from inventory visibility alone.