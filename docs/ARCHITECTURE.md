# Initial architecture

## Layers

```
Device identity
      |
Safe diagnostics
      |
Evidence and integrity reports
      |
KRW interface specification
      |
Future backend review (not implemented)
```

## Separation of concerns

- Device identity is recorded independently from capability claims.
- Diagnostics gather only information available through supported, non-invasive interfaces.
- Reports preserve enough context to reproduce a result.
- The KRW interface remains a specification until there is independently reviewed evidence for a compatible and safe implementation.

## Non-goals for this stage

- Building a jailbreak.
- Bypassing iOS security controls.
- Guessing kernel offsets or applying offsets from other builds.
- Arbitrary kernel memory modification.
- Claiming a working KRW primitive without reproducible evidence.
