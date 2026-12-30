# KRW design

This directory contains architecture notes for a future kernel read/write research backend. It does **not** currently contain a working primitive.

## Interface goals

Any future backend must document:

- Supported device and exact OS build
- Initialization and failure states
- Whether read/write operations are genuinely available
- Range and alignment constraints
- Error handling and cleanup
- Independent evidence for every claimed capability

## Validation requirements

- Unknown device/build pairs fail closed.
- No offsets are inferred from nearby builds or sibling devices.
- No arbitrary writes to live kernel memory.
- A read capability and a write capability must be evaluated as separate claims.
- Tests must be reproducible and must not rely on a UI success message as proof.

## Current implementation status

Design/documentation only. No kernel primitive, exploit chain, offsets, or memory-write implementation is present.
