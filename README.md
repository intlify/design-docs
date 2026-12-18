# Intlify design documents

This repository holds the design documents of Intlify, the compiler-based
localization toolchain developed in
[intlify/intlify](https://github.com/intlify/intlify).

## What is here

| Path                                                                 | What it is                                                                                                               | Kept up to date |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | --------------- |
| [`000-intlify-overview-design.md`](./000-intlify-overview-design.md) | The overview design: the purpose, the principles, the terms, and the architecture areas with the boundaries between them | Yes             |
| [`archive/`](./archive/README.md)                                    | The detailed designs 001 to 036, the appendix, and the linter rules, as they stood on 2026-12-18                         | No. Frozen      |

## Where the specification is

The implementation is the specification: the code, tests, schemas, and
conformance cases of intlify/intlify, which its CI checks. When a document
here and the implementation disagree, the document is out of date.

## How the documents change

- The overview changes only when a statement at its level changes: a
  principle, a term, an architecture area or a boundary between areas, or an
  invariant that would be costly to rework. Such a change is merged here
  before the code that depends on it.
- The overview does not describe the current state of the implementation, a
  roadmap, names, formats, or algorithms. It still carries sections from
  before this rule (its status, the current foundation, the roadmap, and the
  traceability table). They are due to be revised.
- The archive does not change. It is reading material for the time when work
  reaches an area it covers.

## History

Until 2026-12-18 the documents were kept under `design/` in intlify/intlify.
Their history was carried over from there. A pull request number in an older
commit message, such as `intlify/intlify#650`, refers to that repository.
