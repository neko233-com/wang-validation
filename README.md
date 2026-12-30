# wang-validation

English | [简体中文](README-CN.md)

Input shape checks with structured field errors. Numeric input needs at least one digit; email/URL reject embedded ASCII whitespace. Basic email/HTTP(S) shape validators are not RFC parsers, identity or endpoint trust. ErrorsNew creates an owned accumulator; use its AddResult, AddCheck, Ok, Count and FirstMessage methods.

## Canonical Wang main

Module alias Validation, source entry src/Validation.wang, manifest 0.2.0 development source. Historical v0.1.0 tags remain immutable; use a canonical Wang compiler. This main update does not create a new release tag.

```toml
[dependencies]
Validation = { git = "https://github.com/neko233-com/wang-validation", branch = "main" }
```

```wang
import Validation;
```

Resolve an exact commit and retain its lock; do not silently update existing consumer locks.

```sh
wang check .
wang test tests/Validation.test.wang --strict -j 1
wang test tests/Validation.test.wang --strict --wbc -j 1
wang test tests/Validation.test.wang --strict --native -j 1
```

Mac arm64, CWANG=0, exact strict Wang compiler SHA256 19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55: 7/7 each on source VM, complete WBC (no fallback), and stock native AOT.
