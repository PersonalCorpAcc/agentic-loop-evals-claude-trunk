## Why

Other modules want the unit sizes `parse` and `format` use internally, but `UNITS` is a
module-private `const` in `src/duration.mjs` with no way to read it from outside.

## What Changes

- Export `UNITS` from `src/duration.mjs`, frozen with `Object.freeze` so consumers cannot
  mutate the shared table.
- Add a test asserting `UNITS` is frozen and that `UNITS.h` is `3_600_000`.
- No change to `parse` or `format` behavior.

## Capabilities

No spec-level behavior changes: `parse` and `format` keep their existing contracts. This
only exposes an existing internal table as a read-only export, so `skip_specs: true` is set
in `.openspec.yaml`.

### New Capabilities

(none)

### Modified Capabilities

(none)

## Impact

- `src/duration.mjs`: `UNITS` becomes a named export and is frozen.
- `test/duration.test.mjs`: one new test covering the frozen export.
