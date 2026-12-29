# Contributing to blood-heck

Thanks for your interest in contributing! Issues and pull
requests are welcome.

## Getting started

Pick an open issue (the `good first issue` label is a friendly
starting point), or open one describing what you want to change.
A star is appreciated if this package helped you, but it is
never required to contribute.

## Before you push

- Keep all example and test data obviously fake. Never commit
  real personal data.
- Run the full check suite and make sure it is green:

  ```sh
  blood check && blood lint && blood test
  blood run heck.examples.convert_identifiers.main
  ```

- Behaviour must keep matching Rust `heck` 0.5.0 semantics,
  including edge cases. If you change behaviour, add or update
  tests (prefer the Rust crate's own vectors) and note it in
  `CHANGELOG.md`.
- `src/tables.blood` is generated — regenerate with
  `python3 tools/generate_tables.py` (needs `rustc`) instead of
  editing it by hand.
- Blood is pre-alpha: pin versions and expect breakage. This
  package is pinned to Blood 0.0.26 and declares `caps: []` —
  keep it that way; no host access.
- Write examples, tests and docs in English so everyone can
  follow.
