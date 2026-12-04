## 1. Export the unit table

- [x] 1.1 Export `UNITS` from `src/duration.mjs`, frozen with `Object.freeze` <!-- agent: (none: no specialist engineer templates are configured in this repo's .opencode/agents/), depends_on: [], touches: [src/duration.mjs] -->
- [x] 1.2 Add a test asserting `UNITS` is frozen and `UNITS.h === 3_600_000` <!-- agent: (none: no specialist engineer templates are configured in this repo's .opencode/agents/), depends_on: [1.1], touches: [test/duration.test.mjs] -->
