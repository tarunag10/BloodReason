# Architecture

- `src/model.blood`: typed JSON input, domain records and result contract.
- `src/engine.blood`: pure deterministic domain calculations; no host services.
- `src/main.blood`: bounded file intake, parsing, CLI and serialisation.
- `src/*_tests.blood`: unit, edge-case and JSON interface tests.
- `examples/input.json`: synthetic end-to-end fixture.

Report schema version is 1. Keep stable identifiers; array order is input order and deterministic. The engine never modifies a document, contacts a remote service, makes a legal determination or executes a transaction. Findings report observable or explicitly supplied facts. Exact matches are not evidence of substantive correctness.

The initial algorithms favour simple auditable comparisons. Pairwise scans and reachability loops can cost quadratic or greater time; measure and improve against real workloads before increasing input limits. No hidden shared repository dependency. Domain adapters should be separate from the pure engine.

## Planned extensions
- Nested Boolean expressions and quantified constraints
- Versioned rule sets and decision tables
- State-machine model checking and scenarios
- Checked calculations and formal verification integrations

## v0.2 API

- `advanced`: Explicit three-valued rules, conflict reporting, multiple scenario execution, checked integer arithmetic.
- `mcp`: local stdio; no network server, no tool-side file access, no credentials.
- `package.lock`: release-pinned Blood library sources.

No unrestricted natural-language reasoning, theorem proving or arbitrary recursive expressions; rule assertions are model inputs, not verified facts.

## v0.3 architecture

Bounded exhaustive Boolean constraint solving (CNF), satisfiability, entailment, exact model counts and explicit counterexamples. At most 12 variables / 128 clauses / 24 literals per clause. An inconsistent model reports unsatisfiable rather than vacuously proving a legal conclusion.

Not unrestricted theorem proving, SMT, temporal or quantified logic, or natural-language interpretation. Results are true only in the supplied formal model.
