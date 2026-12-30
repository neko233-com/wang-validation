---
name: wang-validation
description: "Input shape checks with structured field errors."
---

# wang-validation

- Main development manifest 0.2.0, entry src/Validation.wang, alias Validation. Verify exact current commit and retain the lock; historical tags remain immutable.
- Read wang.toml, src/Validation.wang, README and AGENTS before use.
- Consumer dependency: Validation = { git = "https://github.com/neko233-com/wang-validation", branch = "main" }; import Validation;. No dependencies; no legacy aliases.

## API and boundaries

Input shape checks with structured field errors. Numeric input needs at least one digit; email/URL reject embedded ASCII whitespace. Basic email/HTTP(S) shape validators are not RFC parsers, identity or endpoint trust. ErrorsNew creates an owned accumulator; use its AddResult, AddCheck, Ok, Count and FirstMessage methods.

## Targeted local verification

```sh
wang check .
wang test tests/Validation.test.wang --strict -j 1
wang test tests/Validation.test.wang --strict --wbc -j 1
wang test tests/Validation.test.wang --strict --native -j 1
```

Mac arm64, CWANG=0, exact strict Wang compiler SHA256 19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55: 7/7 each on source VM, complete WBC (no fallback), and stock native AOT. Use bounded synthetic fixtures, reuse valid caches, remove owned scratch, avoid unrelated processes/network or GitHub Actions. No cross-platform/production claim beyond actual receipts.
