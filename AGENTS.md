# Agent and contributor contract

- Treat surprising numerical differences as findings to explain, not noise to suppress.
- Prefer minimal reproductions and independently trustworthy reference results.
- Record compiler flags, backend, hardware class, precision mode and tolerance policy with results.
- Implement harness code in `mncs-language` where feasible so the harness pressures the language itself.
- Implement numerical functionality in `.mncs` first. Host code (Python/Rust) is
  oracle and tooling only; never move library semantics into it to dodge a
  language inconvenience — file a pressure instead.
- Never broaden tolerances merely to make a test green without scientific justification.
- Committed corpora assert exact bits. The pinned study in
  `mncs-reference-studies/experimental/native-oracles/mncs-numerics`
  mirrors operation order and checks residuals and closed forms. Compare
  all files byte for byte before accepting a change. Never derive expected
  results from the implementation under test.
- Separate language semantics, optimization bugs, backend differences
  and conditioning. Record compiler gaps and runnable reproducers in
  `docs/LANGUAGE_PRESSURES.md` and `repros/`. Recheck pressure status
  against the current toolchain before closing it.
- Run the commands in `.mncs/project.json`. Every backend must satisfy
  the expected values and statuses, including traps. No refusals are
  currently expected. Record a new refusal separately from passes and
  flag unexpected recovery.
