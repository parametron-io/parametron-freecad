# Parametron FreeCAD Agent Guide

Cross-repository boundaries, commit messages, phase definitions, and workflow
rules are owned by the `parametron-ecosystem` skill and the canonical
[parametron-docs](https://github.com/parametron-io/parametron-docs) repository.
Read them before cross-repository work. This file covers only
repository-local `parametron-freecad` rules.

## Repository scope

`parametron-freecad` is the FreeCAD runtime adapter for Parametron. Its
implemented scope includes headless FreeCAD execution, working-copy document
handling and native document persistence, parameter and target mutation,
recompute, supported artifact export, structured result and failure
output, requested runtime observation, deterministic reference traversal, and
versioned runtime, manifest, observation, and traversal contracts.

FreeCAD owns CAD-native execution, document persistence, export behavior,
application-specific observation, reference traversal, and raw CAD evidence. It
does not own Engine planning, runtime request construction, verification
decisions, normalized engineering records, or higher-level orchestration.

Before changing behavior, inspect the relevant source, tests, and permanent
documentation. Do not describe unsupported behavior as implemented.

## Repository boundaries

Keep FreeCAD-native behavior inside this repository and Engine-owned behavior
outside it:

```text
parametron-engine
      |
      v
Engine-owned runtime contract
      |
      v
parametron-freecad
      |
      v
FreeCAD API / document execution
```

Ownership rules:

* this repository owns actual FreeCAD API interaction
* this repository owns native document mutation, recompute, save, export, and
  runtime observation
* this repository owns raw reference traversal evidence
* Engine owns planning and runtime request construction
* Engine owns verification decisions
* Engine owns normalized record interpretation

Do not move Engine planning, normalized record generation, or verification
policy into this repository merely for convenience.

Do not implement Engine responsibilities locally to avoid an external dependency.
If a required change belongs to `parametron-engine`, report it as a repository
boundary instead.

Canonical descriptions of this boundary live in
[parametron-docs](https://github.com/parametron-io/parametron-docs/blob/main/docs/architecture/repo-boundaries.md),
including the
[system overview](https://github.com/parametron-io/parametron-docs/blob/main/docs/engine/architecture/system-overview.md)
and
[FreeCAD adapter documentation](https://github.com/parametron-io/parametron-docs/tree/main/docs/engine/adapters/freecad).

## Local environment and verification

The repository provides `flake.nix` with a default devShell containing
FreeCAD, Python, pytest, and the `parametron-freecad` launcher. When a
`flake.nix` / Nix devShell is available in the local environment, run
validation, tests, and wrapper builds inside it for determinism:

```bash
nix develop --command parametron-freecad smoke
nix develop --command python -m compileall parametron_freecad scripts tests
nix develop --command python -m pytest
```

The underlying project-native commands remain the canonical validation
interface:

```bash
parametron-freecad smoke
python -m compileall parametron_freecad scripts tests
python -m pytest
```

Prefer the narrowest relevant test while iterating, then run broader validation
before closure when a change can affect shared runtime behavior.

Real-FreeCAD tests may depend on an installed FreeCAD runtime and may remain
opt-in. Do not make real FreeCAD availability a requirement for the default test
suite unless a task explicitly changes that policy.

Failure behavior is part of the contract: invalid inputs should fail
deterministically, at the correct boundary, with stable classification where the
repository defines one. Never claim determinism without repeatable evidence.

See [testing strategy](docs/test-matrix.md) and
[test environment notes](tests/README.md) for repository-local validation
details.

## Determinism

Determinism is part of the runtime contract.

When changing manifests, traversal, observation, result writing, path handling,
or structured runtime output:

* preserve canonical ordering where defined
* preserve stable serialization where defined
* avoid dependence on filesystem discovery order or incidental object iteration
* preserve exact contract-relative identities
* preserve working-copy confinement and path validation
* verify repeated equivalent execution when determinism is part of the claim

Raw runtime evidence may intentionally contain run-specific paths, timestamps,
or host details. Do not confuse raw evidence with Engine-owned normalized record
determinism.

## Naming

Use explicit, descriptive names and established Parametron terminology. Prefer
clarity over brevity. Do not introduce synonyms when a canonical term already
exists.

In this repository:

* `execution` means CAD-runtime execution
* `observation` means captured runtime state
* `verification` means Engine-owned expected-versus-observed decisions
* `validation` means syntax, schema, semantic, or contract checking
* `adapter` means runtime-specific CAD integration
* `raw evidence` means runtime-produced evidence that has not become an
  Engine-normalized record
* `record` means an Engine-owned normalized representation; runtime output is
  raw evidence, not a normalized record
* `reference traversal` means the FreeCAD-owned runtime process that discovers
  CAD references and emits raw traversal evidence
* `reference record` means an Engine-owned normalized representation derived
  from accepted traversal evidence

Do not use `reference graph` as a synonym for FreeCAD reference traversal. Use
it only when the surrounding contract explicitly describes graph-level
relationships or structure.

Use lowercase hyphenated names for multi-word documentation files. Versioned
JSON contracts should follow established repository naming and schema
conventions; do not invent parallel formats casually.

## Runtime contracts and evidence

This repository owns runtime-native behavior and raw evidence, not normalized
Engine records.

When changing runtime contracts:

* preserve versioned schema boundaries
* preserve working-copy confinement: open and mutate only Engine-prepared working
  copies, validate path containment, and never save or write outside the
  attempt working copy or confined output directory
* preserve source-document protection and structured success and failure
  behavior
* preserve atomic or deterministic file-writing guarantees where defined
* keep observation and traversal outputs as raw runtime evidence
* do not embed Engine verification decisions into runtime output

Existing runtime evidence should remain interpretable by Engine-owned contracts.
If a change would require a cross-repository contract update, make that boundary
explicit rather than silently changing one side.

## Compatibility and legacy surfaces

Do not preserve or expand compatibility behavior merely because tests exist for
it. First determine whether the behavior is part of the current public contract.
Likewise, do not remove a runtime or contract boundary merely because it has few
callers.

When encountering apparently legacy code: identify current callers, inspect
tests and current documentation, determine whether the behavior is contractual,
transitional, or dead, and report ambiguity before deleting or redesigning it.
Do not reintroduce retired wrappers, parallel result formats, or obsolete
runtime paths without an explicit task requiring them.

## Documentation

Current public FreeCAD adapter architecture, runtime, and contract documentation
is maintained in `parametron-docs`. This repository documents implementation,
schemas and validators, tests, fixtures, and repository-local
development and testing guidance.

Public documentation describes the current implemented FreeCAD runtime. When
source, tests, and documentation disagree, investigate the discrepancy instead
of choosing whichever version is convenient.

Start from [the test matrix](docs/test-matrix.md) and
[test environment notes](tests/README.md) for repository-local validation
coverage. Documentation commands stay project-native; when running them locally
in a Nix devShell, invoke the underlying `parametron-freecad`, `python`, and
`pytest` commands through `nix develop --command ...`.

## Agent behavior

Keep changes narrow. Do not modify unrelated files or silently expand scope.
Treat source and tests as authoritative evidence for implemented behavior, and
permanent documentation as the public contract surface. If they disagree,
investigate and report the inconsistency instead of guessing.

Do not infer that unused code is obsolete solely from caller count. Preserve
backward compatibility and versioned contracts when they are current public
contracts unless the task explicitly requires a breaking change. Do not invent
future architecture, product behavior, or roadmap commitments to fill gaps in
the current implementation.

Before finishing: review the complete diff, confirm changed paths match the
requested scope, and run relevant focused validation and broader validation when
warranted.
