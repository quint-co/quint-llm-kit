# Quint scalability triage and controls

Use this reference when a Quint corpus, root module, simulation, verification job, or trace set is becoming
slow or memory-heavy, or when designing CI for a growing collection of models.

## Diagnose the layer before optimizing

Measure these independently. They have different causes and remedies:

| Layer | Evidence to capture | Typical control |
|---|---|---|
| Parse/typecheck/flatten | elapsed time, peak RSS, definition count, dependency depth, selected root's used import closure, compiled JSON bytes | shallow call structure, smaller executable roots, simpler generated expressions |
| Random simulation | samples, max steps, seed partitions, backend, worker count, elapsed time, peak RSS, witness counts | Rust backend, measured worker count, deterministic batches |
| Formal state space | constants/bounds, distinct/generated states, depth, checker, property set | semantic abstraction, smaller domains, independent roots, checker selection |
| Checker startup/encoding | cold/warm state, elapsed time per root/property profile | batch compatible properties; avoid micro-job fragmentation |
| Trace/MBT retention | trace count, steps, files, bytes, peak RSS | chunk, cap, compress, retain failures plus a small success sample |

Do not infer state-space health from wall time alone. JVM/checker startup can hide exponential growth in
small models. Record state counts and memory where the backend exposes them.

Benchmark on the actual CI runner class with exact Quint, evaluator, Apalache/TLC, Node, and Java versions.
Use at least three repetitions and medians for short stable commands; retain raw results and failure output.
Bound every exploratory checker run with a timeout.

## Source size, dependency depth, and flattening

Quint flattens the selected root module and embeds imported definitions that are transitively used. Source
files are an organizational boundary, not necessarily a compile or verification boundary.

Consequences:

- A shared corpus can contain many source modules without becoming one verification project.
- Independent `--main` roots create useful isolation only when their used import closures and state are
  actually separate.
- A convenience root that imports and uses every domain defeats file-level splitting.
- Deep chains of definitions can stress recursive flattening even when typechecking succeeds.
- Very wide generated expressions can avoid a recursion failure yet still make typechecking and IR emission
  superlinear and memory-heavy.

Quint 0.32.0 has been observed to typecheck a synthetic chain of 2,000 pure definitions and then fail during
`compile` with `RangeError: Maximum call stack size exceeded` in `Flattener.enterApp`; a 1,000-deep chain
compiled. Treat this as a regression shape, not a universal definition limit. Structure, compiler version,
and host matter.

Prefer shallow pure helpers and domain-focused runnable roots. For every root, budget both dependency depth
and transitive used closure. Keep a representative deep-chain canary if the project could generate such
structure.

## Split by executable roots, not arbitrary files

Good boundaries usually follow independently meaningful state machines or proof questions:

- one root for each protocol/domain behavior;
- separate roots for properties needing different constants, bounds, fairness, backends, or timeouts;
- a small number of integration roots for cross-domain behavior; and
- a composed root only in a wider nightly/release tier when its state product is intentional.

Avoid splitting one tightly coupled state machine merely to reduce line count. That can duplicate behavior
or conceal cross-module invariants without reducing the selected root's flattened closure.

Two smaller explicit-state roots may have more sequential startup cost than one small combined root. The
benefit is bounded state products, parallel scheduling, narrower failure attribution, and lower worst-case
memory—not guaranteed speed for micro-models.

## Reduce state semantically

State-space growth is usually dominated by the product of independent choices and variable domains. Before
raising timeouts or buying larger runners:

- reduce constant/domain bounds while preserving a documented coverage profile;
- remove transport, queue, retry, or per-message bookkeeping that is irrelevant to the property;
- represent knowledge, threshold, or quorum facts directly when intermediate mechanics are out of scope;
- factor independent behaviors into separate roots; and
- retain a deliberately small composed root for interaction checks.

An abstraction is a semantic change. Require an independent oracle before accepting it:

1. State which externally observable behaviors must be preserved.
2. Add anti-vacuity witnesses for success, refusal, expiry, rollback, and relevant concurrency outcomes.
3. Compare a bounded concrete slice with the abstract model or a separately authored black-box oracle.
4. Review changes in reachable-state counts alongside property results.

Quint's published “message soup” technique is a useful example of removing message-by-message bookkeeping,
but use it only when message transport mechanics are not themselves the subject of verification.

## Choose execution strategy deliberately

### Simulation

Prefer the Rust backend for large random-simulation campaigns unless a measured compatibility need requires
TypeScript. Use deterministic seeds and partition samples into bounded batches.

Benchmark a small worker matrix on each runner class. Do not assume the logical CPU count is optimal. Account
for nested parallelism: `roots × jobs × simulator workers` must fit the CPU and memory budget.

### TLC and Apalache

Use TLC when finite explicit-state enumeration and its generated/distinct-state counts are valuable. Use
Apalache for symbolic bounded checks, supported temporal properties, or inductive-invariant workflows. Test
both on representative models rather than declaring one universal winner.

Inductive invariants can replace an ever-growing trace bound with initialization and preservation obligations,
but they require appropriate strengthening and can stress different checker paths. Pin versions and impose a
hard timeout. Never interpret a timeout as proof, and retain a bounded fallback lane while a checker regression
is unresolved.

### Property batching

Combine named invariants when they share the same root, constants, bounds, checker, fairness, and timeout.
This amortizes translation and checker startup. Preserve per-property diagnostics.

Split a property when it needs a different profile or when independent failure attribution and retry policy
are more important than startup savings.

## Bound traces and MBT output

Samples multiplied by max steps can dominate memory even when the model is simple. `--mbt` adds metadata and
may materially increase the peak. Large ITF campaigns also create linear file and byte growth.

- Chunk sample/trace ranges into deterministic seed partitions.
- Set per-job time, RSS, file-count, and artifact-byte budgets.
- Retain counterexamples, failing seeds, and only a small sample of successful traces.
- Compress retained ITF and publish a compact manifest rather than unbounded console output.
- Treat missing, truncated, or unparsable output as failure.

Do not repeat a known crash-scale workload in every pull request. Keep it as a time-bounded nightly regression
probe and use smaller monotonic controls in the fast tier.

## Cache and CI evidence

A verification cache key must include at least:

- canonical source/candidate fingerprint and selected root;
- transitive dependency/compiled-contract identity;
- Quint, evaluator, checker, Node, and Java versions;
- constants, bounds, init/step, properties, fairness, and backend;
- seed range and worker count for simulation; and
- abstraction/profile version.

Never reuse a bare green result keyed only by filename or commit ancestry.

Use progressive CI tiers:

- **Pull request:** typecheck changed roots, closure/depth budgets, examples, anti-vacuity witnesses, bounded
  Rust simulations, and affected safety roots.
- **Main/nightly:** wider bounds/constants, composed roots, more seed partitions, TLC/Apalache cross-checks,
  and performance-regression tracking.
- **Release:** exact packaged candidate, full property/oracle manifest, selected inductive/liveness checks,
  mutation controls, hard budgets, and durable counterexamples.

Track elapsed time, peak RSS, closure/depth, generated/distinct states, sample/witness counts, and artifact
volume over time. Alert on both absolute ceilings and material regressions; do not turn one workstation's
numbers into universal thresholds.

## Primary upstream references

- [Quint transpiler architecture and flattening](https://github.com/quint-co/quint/blob/main/docs/content/docs/development-docs/architecture-decision-records/adr001-transpiler-architecture.md)
- [Message Soup abstraction](https://github.com/quint-co/quint/blob/main/docs/content/posts/soup.mdx)
- [Quint CLI modes](https://github.com/quint-co/quint/blob/main/docs/content/docs/quint.md)
- [Large MBT output issue](https://github.com/quint-co/quint/issues/1965)
- [Inductive-invariant hang report](https://github.com/quint-co/quint/issues/1989)
