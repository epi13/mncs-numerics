# mncs-numerics

<!-- MNCS:generated:begin -->
## Project entry

Foundational numerical computing in MNCS, built to be depended upon — and built in a way that pressures the language into revealing what it cannot yet express.

```bash
bin/mncs-numerics scalar-int --backend mncs-research-bytecode --output-dir target/conformance/scalar_int/mncs-research-bytecode
```

```bash
bin/mncs-numerics contract-float
```

```bash
bin/mncs-numerics contract-int
```

Declared capabilities (declarations do not establish execution health):

- `numeric-algorithms/1` — mncs-library (experimental)
- `numeric-primitives/1` — mncs-library (experimental)

Semantic sources and ownership: `.mncs/projections.json`.
<!-- MNCS:generated:end -->

Foundational numerical computing in MNCS, built to be depended upon —
and built in a way that pressures the language into revealing what it
cannot yet express.

`mncs-numerics` is a real numerical library written in MNCS (scalars,
generic reductions, guarded/masked reductions, elementwise kernels,
rotation, small and generic matrices, stability showcases) together
with the adversarial harness that executes it: a deterministic
Python oracle in the reference studies generates 418 execution cases.
The project's manifest runs each corpus on all five compiler backends.
Two Profile 0.18 native suites exercise the Profile 0.16 library through
`mncs test`. When the
language cannot express a reasonable API, the gap is filed as a
pressure report with a minimal reproducer
(`docs/LANGUAGE_PRESSURES.md`, `repros/`), worked around narrowly,
and never hidden.

Numeric owns foundational representation-level contracts (integer
intents, the float trap rule, conversions, bounds, reductions,
construction, matrix representation); higher-level mathematics
lives in `mncs-math`. See `docs/NUMERIC_MATH_BOUNDARY.md`.

## Layout

- `src/numerics/` — the library (`.mncs` only, no host numerics)
- `tests/corpora/` — committed deterministic execution corpora
- `tests/native/` — in-language contracts via `mncs test` (21 int + 36 float `test` declarations)
- `tests/drivers/` — nullary property programs (P-002 multi-param seeding wrappers retired)
- `examples/` — consumer-integration programs (also executed)
- `benches/` — eight kernels with exact binary64 benchmark corpora
- `.mncs/project.json` — 75 conformance commands, two contract suites and 40 benchmark commands
- `repros/` — minimal pressure reproducers
- `docs/` — architecture, numerical semantics, pressure ledger, benchmarks, Numeric/Math boundary, RFC

## Quick start

Use `mncs-gen10` on PATH with sibling Test and Stdlib checkouts.
Generic rotation requires the compiler's `generic-span.patch` from
`707a89f` or a compatible build. CI applies it alongside the static proofs.
The project entry
runs the integer corpus on bytecode and both native suites. Each test
in `.mncs/project.json` supplies an exact argument vector for one suite
and backend. CI checks all five backends with a compiler built from pinned source
and retains the result envelopes. For example, run the float reductions
from the repository root with

```bash
bin/mncs-numerics vec-float-reduce --backend mncs-c11 --output-dir target/conformance/vec_float_reduce/mncs-c11
```

The [independent oracle](https://github.com/epi13/mncs-reference-studies/tree/942c3e49f3a8a61d36b2477685fc7eb7da305bc1/experimental/native-oracles/mncs-numerics)
regenerates the 418 conformance cases outside this checkout. We verified the
entire directory byte for byte. CI checks [frozen hashes](docs/corpora.sha256)
for these inputs and eight benchmarks before running all five backends.
Regenerate independently and review any differences before changing hashes.

For non-sibling layouts set `MNCS_TEST_ROOT` and `MNCS_STDLIB_ROOT` to the
checkout roots and `MNCS_LIBRARY_PATH` to the Stdlib library directory.
On Windows run `mncs.exe run-launcher bin/mncs-numerics contract-int`
and repeat with `contract-float`. Linux CI uses a locked release build of
Gen-10 on x86-64. The checks require exact typed results and trap statuses.
An UNKNOWN proof status remains visible in receipts and never excuses a mismatch.

## Verification paths

| Path | Runner | What it proves |
|------|--------|----------------|
| Corpus bit-exactness | `mncs experiment run` | 418 committed cases green on all five backends; every trap pinned as `runtime_failure` |
| Native contracts | `mncs test` | 57 in-language `test` declarations (boundaries, enums, conversions, operator semantics, generative properties) via `mncs test` |

A `test` declaration cannot express an expected trap, so trap
coverage stays in the corpora by design; bit-level float checks
(signed zeros, NaN policy) stay there too, since the assertion
vocabulary is i64/bool. The native suites instead pin behaviors the
corpora never covered: shift semantics, negative division
truncation, remainder signs, the 2^53 conversion boundary, and
min/max duality properties.

## Status

v1 library: integer + float scalars, generic int/float reductions,
guarded (masked) reductions, elementwise construction, rotation,
2x2/3x3 + generic MxN matrices, four examples — 418 committed cases
green on all five backends with no refusal pins, plus 57 native
contract tests green via `mncs test`. Nineteen language pressures
filed. P-001 (float construction on LLVM/WASM), P-002 (host
multi-param seeding), and P-006 (Cranelift arity crash) are
repaired; the P-002 driver wrappers are retired. Earlier additions:
`vec_float_mask` (lazy-match guarded kernels), `rotate_left`,
generic-argument inference at ~35 call sites, the P-015 migration to
two generic `copy_span` calls, and pressures P-016 (generic `checked_index` backend
panic), P-017 (no `exp`/`log`), P-018 (inference through view
bounds). New in this campaign: the native contract suites, pressure
P-019 (Nat inference from literals), and `docs/NUMERIC_MATH_BOUNDARY.md`.

See `docs/ARCHITECTURE.md`, `docs/NUMERICAL_SEMANTICS.md`,
`docs/LANGUAGE_PRESSURES.md`, `docs/BENCHMARKS.md`,
`docs/NUMERIC_MATH_BOUNDARY.md`.
