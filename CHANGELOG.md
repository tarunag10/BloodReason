# Changelog

## 1.0.0

- Toolchain upgraded from Blood 0.0.26 to 0.0.28 (package.lock refreshed to the v0.0.28 pins; no code changes required).
- CI install script pins the checksum-verified 0.0.28 archives; macOS verification timeout raised to absorb runner queue latency.
- Docs/README/AGENTS updated to 0.0.28; Dependabot config added for GitHub Actions.

## 0.3.0

Bounded exhaustive Boolean constraint solving (CNF), satisfiability, entailment, exact model counts and explicit counterexamples. At most 12 variables / 128 clauses / 24 literals per clause. An inconsistent model reports unsatisfiable rather than vacuously proving a legal conclusion.

- Native and WASI pro entry; local browser interface; SDK and MCP parity.
- Synthetic workflow regression tests, explicit fail-closed bounds and comparative benchmark harness.


## 0.2.0

- Explicit three-valued rules, conflict reporting, multiple scenario execution, checked integer arithmetic.
- Added native MCP stdio, advanced JSON command, fixtures and protocol smoke tests.

## 0.1.0 - initial preview

- Conjunctive rule engine (satisfied/not satisfied/unknown)
- Failed and unknown fact traces
- Contradictory eligible conclusions
- Duplicate fact/rule diagnostics

- Bounded finite-state reachability with witness paths and unknown transitions.
