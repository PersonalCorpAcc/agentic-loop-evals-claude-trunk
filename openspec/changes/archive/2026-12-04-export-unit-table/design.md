## Context

See proposal.md - Why. `UNITS` already exists as a private `const` in `src/duration.mjs`;
this only changes its visibility and mutability, not its values or any public function's
behavior.

## Goals / Non-Goals

**Goals:**
- Expose `UNITS` as a named export that cannot be mutated by consumers.

**Non-Goals:**
- Changing the unit table's keys or values.
- Changing `parse` or `format` behavior.

## Decisions

- Use `Object.freeze(UNITS)` at the point of declaration rather than freezing a copy, so the
  single exported reference is what `parse` and `format` already use internally - no risk of
  the internal and exported tables drifting apart.

## Risks / Trade-offs

- [Freezing is shallow] -> not a concern here, since every value in `UNITS` is a primitive
  number.
