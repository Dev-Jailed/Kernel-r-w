# Diagnostics

This directory is for non-invasive checks that establish the device and execution environment.

## Allowed initial checks

- Read public OS version and build metadata.
- Read hardware model identifiers exposed to the current process.
- Record architecture and page-size information exposed by documented interfaces.
- Check whether a requested diagnostic file or API is accessible, without attempting to bypass access controls.
- Hash collected reports and verify report integrity.

## Report format

Each report should include:

- Test name and version
- Device identifier and exact OS build
- Timestamp and environment
- Steps performed
- Expected and observed result
- Error code, if any
- SHA-256 of the report

Do not include personal data or secrets.

## Boundary

A permission-denied result is recorded as a boundary observation. Do not attempt to defeat the restriction or convert a diagnostic into a kernel exploit.
