## Why

Other modules want the unit sizes `parse` and `format` already use internally. There is no
way to get at them without duplicating the table, which would drift out of sync.

## What Changes

- Export the existing unit-size table from `src/duration.mjs` as `UNITS`, frozen with
  `Object.freeze` so consumers cannot mutate it.
- Add a test asserting `UNITS` is frozen and that `UNITS.h` is `3_600_000`.
- No change to `parse` or `format` behavior or signatures.

## Capabilities

### New Capabilities

(none — this is a pure internal refactor/export, no spec-level behavior change)

### Modified Capabilities

(none)

## Impact

- `src/duration.mjs`: `UNITS` becomes a named export, frozen at declaration.
- `test/duration.test.mjs`: one new test covering the export.
