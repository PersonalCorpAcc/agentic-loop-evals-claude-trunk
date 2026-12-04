## 1. Export the unit table

- [x] 1.1 In `src/duration.mjs`, export `UNITS` as a named export and freeze it with `Object.freeze` at its declaration.
- [x] 1.2 In `test/duration.test.mjs`, add a test importing `UNITS` that asserts `Object.isFrozen(UNITS)` and `UNITS.h === 3_600_000`.
