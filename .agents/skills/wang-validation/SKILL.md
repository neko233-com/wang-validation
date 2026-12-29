---
name: wang-validation
description: "Use structured field-level input validation in Wang application handlers."
---

<!-- wang-library-agent-skill:v1 -->
# wang-validation

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-validation`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `982dfea6999de82c696b3684962e0e91a8699dd0` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `validation = { git = "https://github.com/neko233-com/wang-validation", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import validation;`. Do not silently update an existing lock.

## Choose the API

`IsEmail`, `IsIPv4`, `InRange`, `NonEmptyField`, `ErrorsNew`, `AddResult`

- Accumulate ValidationResult records, keep user error fields separate from internal errors, and validate before business mutation.

## Boundaries

- Validation helpers are not full RFC parser, identity proof, authorization or endpoint trust.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Validation.test.wang`.
- Example from repo root: `wang test tests/Validation.test.wang --strict -j 1` and `wang test tests/Validation.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
