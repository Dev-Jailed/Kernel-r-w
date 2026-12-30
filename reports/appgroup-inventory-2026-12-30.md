# App Group inventory — 2026-12-30

## Observed output
- `containers | grep -i AppGroup` returned paths under `/var/mobile/Containers/Shared/AppGroup/`.
- `containers | grep -i Shared` returned the same set because `Shared` is part of the `Shared/AppGroup` path. These are duplicate views of the same inventory, not two separate inventories.
- The earlier `containers` summary reported 188 Shared/AppGroup entries.
- Container display names were `<unknown>`; app/group ownership could not be established from this output.

## Interpretation
The command demonstrates that pwnsh's container inventory can enumerate Shared/AppGroup path identifiers. It does not demonstrate permission to read or list the contents of those groups, nor does it identify which app owns each group. No group contents were opened or modified for this report.

## Safe next validation
Inspect pwnsh's own app metadata and declared entitlements, then restrict any further App Group access checks to a group explicitly declared by pwnsh itself. Do not enumerate or read unrelated apps' shared-container contents.

## Result
- Inventory visibility: `PASS`
- Ownership mapping: `UNKNOWN`
- Content access: `NOT TESTED`
- Kernel read/write: `NOT ESTABLISHED`
