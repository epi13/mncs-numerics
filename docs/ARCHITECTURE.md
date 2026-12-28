# Architecture

`mncs-numerics` is two things that reinforce each other: a real
numerical library written in MNCS (the workload), and the adversarial
harness that executes it across backends (the pressure instrument).
The library exists so the pressures are discovered by building, not
by brainstorming; the harness exists so every claim about the library
is machine-checked on every backend.

## Layers

1. **Scalar primitives** (`src/numerics/scalar_int.mncs`,
   `scalar_float.mncs`) — total functions with explicit overflow,
   trap, and domain contracts. No dependencies.
2. **Sequence reductions** (`vec_int.mncs`, `vec_float_reduce.mncs`)
   — generic `N`-parameterized traversals over exact sequences and
   views. `vec_float_reduce` imports layer 1 (`sqrt_value`, `fabs`).
   Constructs nothing: the all-backend envelope.
3. **Sequence construction** (`vec_float_build.mncs`) — `replace`-based
   elementwise kernels returning new sequences. Narrower backend
   envelope (pressure P-001); split from layer 2 so one lowering bug
   cannot poison reductions on LLVM.
4. **Small matrices** (`mat_float_small.mncs`) — concrete 2x2/3x3 over
   flat row-major sequences. Literal construction: all backends.
5. **Generic matrix reductions** (`mat_float.mncs`) — `trace`,
   `frobenius`, `sum`, `max` over nested `[[f64; N]; M]`. No
   construction: all backends.
6. **Generic matrix construction** (`mat_float_build.mncs`) —
   seeded `matvec`/`matmul`/`transpose`/`diag` (pressures P-001,
   P-003). All backends; multi-parameter entry is named directly
   from the corpus with `type_arguments` (P-002 repaired; the
   in-language driver wrappers are retired).
7. **Guarded reductions** (`vec_float_mask.mncs`) — masked
   sum/dot, reciprocal sums, live-lane counts, and masked means
   over `[bool; N]` masks through the Profile 0.13 lazy-`match`
   idiom. Dead lanes are fully inert (NaN on a dead lane does not
   trap — pinned); the taken-trap escape (`recip_sum` over zero
   dead lanes) is inexpressible with eager `select`. Generic
   gather/permute via `checked_index` is deliberately absent: it
   panics four backends (pressure P-016).
7. **Algorithms** — `quadratic` (stable form), Neumaier summation,
   two-pass variance, Newton square root live inside their layers,
   not in a separate algorithms package: each is small enough to
   carry its own stability argument next to its code.
8. **Consumers** (`examples/`) — statistics, trapezoid integration,
   solve-and-verify, logistic trajectories. Each imports library
   modules through `use` and is executed by the harness: examples
   are integration tests, not documentation ornaments.

## Supporting structure

- `tests/corpora/*.json` — committed deterministic execution corpora
  (418 cases), regenerated in the reference studies by an
  independent Python oracle. Committed files must match generator
  output byte-for-byte; the runner never edits them.
- `tests/native/*.mncs` — in-language contracts: Profile 0.18
  `test` declarations over the 0.16 library, executed through the
  canonical `mncs test` entrypoint (21 int + 36 float tests). This is
  the mncs-test verification path: compiler-owned declaration
  inventory, stable test-case identities, JSON evidence with
  run/inventory identity. Trap coverage stays in the corpora by
  design (a `test` cannot express an expected trap); the native
  suites pin what the corpora never covered (shifts, negative
  division/modulo, the 2^53 boundary, enum arms, generative
  properties). Cross-module same-name functions (`min` over
  `[i64; N]` vs `[f64; N]`) do not overload, so int and float
  contracts live in separate files (MNE131).
- `tests/drivers/*.mncs` — nullary property programs (fixed
  adversarial instances of universal claims). The former
  multi-parameter seeding wrappers retired with the P-002 repair:
  corpora now name `mat_float`/`mat_float_build` instantiations
  directly with `type_arguments`.
- Generic call sites use 0.13 argument inference (`sum(xs)`,
  `matmul_into(a, b, seed)`); the single site inference cannot
  reach — `sum_view(view)` through an `up_to` bound (MNE220) —
  keeps explicit `<N>`, labeled in-source (pressure P-018).
- The pinned Numerics study in `mncs-reference-studies` encodes values
  and checks residuals, libm agreement and exact bits independently.
- `.mncs/project.json` declares each experiment and contract test. Each
  call emits an independent result with its status and case identities.
  Every refusal fails the matrix.
- `benches/corpora/` gives each kernel an exact expected result. CI times
  each process and retains result envelopes including execution steps.
- `repros/P-*/` — minimal standalone reproducers for every pressure,
  runnable without the rest of the repository.
- `docs/LANGUAGE_PRESSURES.md` — the pressure ledger.
- `docs/NUMERICAL_SEMANTICS.md` — the numerical contract.
- `docs/BENCHMARKS.md` — baseline numbers and what they mean.
- `docs/rfcs/0001-foundation.md` — the founding RFC (adversarial
  framing; this document extends it with the library framing).

## Design decisions

- **Library stays on source profile 0.16.** The 0.16 library
  verifies cleanly on the current toolchain, and no 0.17/0.18
  language feature is needed inside `src/`; bumping headers would
  be version-string churn with zero semantic change. Only the
  native contract suites declare 0.18 (the `test` declaration
  needs 0.17+), and they import the 0.16 library unchanged —
  cross-profile imports are supported. Revisit the bump when the
  library needs a newer-profile feature. Doctor's `version-drift`
  infos on the 0.16 files are acknowledged, not actioned.
- **Numeric/Math boundary is registry-backed.** `mncs-numerics`
  owns exclusive `numeric-primitives`; `numeric-algorithms` is
  shared with `mncs-math` building over primitives. The full
  boundary record is `docs/NUMERIC_MATH_BOUNDARY.md`.
- **Self-contained, no upstream imports.** `src/numerics/*` imports
  only each other (plus nothing from `mncs-language/library`). A
  numerical foundation that drags a versioned stdlib behind it is
  harder for `mncs-geometry`/`mncs-signal`/`mncs-physics` to vendor;
  the few duplicated helpers (`min/max/clamp`) are labeled in-source.
- **No host-language numerics.** All numerical semantics live in
  `.mncs`. Reference Studies computes the frozen expectations. The compiler never
  supplies the reference values.
- **Enums over traps for foreseeable domain edges** (empty views,
  zero divisors, singular systems), **traps for genuine faults**
  (overflow, non-finite data, out-of-contract shapes). The boundary
  is documented per function.
- **Exact-bit corpora, tolerance APIs.** Committed cases assert bits;
  `approx*` exists for consumers. No committed case was ever widened
  to pass (the `l1` oracle bug caught during this run was fixed in
  the oracle, and the former `fneg(+0.0)` deviation was pinned +
  reported until the `neg(x)` intrinsic repaired it — never rounded
  away).
- **Module split follows construction vs reduction shape.** It was
  load-bearing on LLVM under P-001 (whole-artifact poisoning); since
  the repair it is file organization over a unified backend
  envelope (every suite runs on all five backends).

## What is deliberately absent

- No `fma`/emulated-FMA (would lie about rounding; P-012).
- No higher-order `map`/`fold` with closures (no language support;
  concrete kernels instead; P-013).
- No pivoting solvers, decompositions, FFTs, or special functions
  beyond `sin`/`cos`: foundations first, and each needs the language
  features (closures, wider generics, `exp`/`log` intrinsics per
  P-017) that v1 proves missing.
- No gather/permute kernels: `checked_index` over symbolic bounds
  panics four backends (P-016), so data-dependent indexing stays
  out until the repair lands; only affine dynamic indexing
  (`rotate_left`) ships.
- No heap, no dynamic sizes: every bound is static (`N <= 1024`,
  two-level nesting, 1M work product). Benchmarks measure what fits.
- No strided or transposed VIEWS (zero-copy): `transpose_into` copies
  lane by lane, and a strided access pattern must be spelled with
  explicit index arithmetic (`reversed` shows the idiom). Views are
  contiguous spans; aliasing/borrowing questions for mutable views
  never arise because mutation is functional (`replace` returns a new
  sequence) — at the cost documented in P-001/P-014.
