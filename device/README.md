# Target device profile

## Declared test target

| Field | Value |
|---|---|
| Device identifier | `iPhone13,2` |
| Marketing name | iPhone 12 |
| SoC | Apple A14 |
| CPU architecture | arm64e |
| OS version | iOS 27.0 |
| Build | `24A5355q` |

These are the current project target values. Reconfirm them on the actual test device before interpreting any result.

## Required evidence

Capture the following as plain diagnostic output where available:

- ProductType / hardware model identifier
- ProductVersion and ProductBuildVersion
- Kernel version string
- CPU family / subtype and page size, if exposed through supported interfaces
- App execution environment and sandbox status

Do not collect secrets, personal files, credentials, or unrelated device data.

## Compatibility rule

A result for another iPhone model, SoC, or build must not be treated as evidence for this target. Unknown combinations remain **unknown**, not implicitly supported.
