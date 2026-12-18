# Intlify Compiler-Based Localization Overview Design

## Status

**Accepted** (2026-12-18)

This is the one design document of Intlify that is kept up to date. It records what would be costly to change later: the purpose of the product, its principles and terms, its architecture areas and the boundaries between them, and the invariants that every implementation keeps.

The implementation in [intlify/intlify](https://github.com/intlify/intlify) is the specification: its code, tests, schemas, and conformance cases, which its CI checks. When this document and the implementation disagree, this document is out of date and is corrected. When work changes a statement at the level of this document, the change to this document is merged before the code that depends on it.

The detailed designs that refined this overview until 2026-12-18 are frozen under [archive](./archive/README.md). They are not normative. They are reading material for areas that the implementation has not reached yet.

This document does not describe the current state of the implementation, a roadmap, names, formats, or algorithms. In particular, it does not fix:

- the authoring API of any host language, such as the JavaScript `intent()` signature or a tagged template;
- the rules by which a producer recognizes UI text automatically;
- the wire schemas of shared artifacts;
- the user-facing configuration syntax or the resolved project configuration;
- the encoding of the persistent identity registry or its reconciliation protocol;
- the Translation Store protocol;
- Provider, TMS, review, or approval APIs;
- command names;
- generated-code or runtime ABIs; or
- package, crate, binding, plugin, or adapter names.

No dormant field, package, command, API, wire tag, or format name is reserved merely by appearing as a candidate in this overview.

### Readers

| Reader | What they need from this document | Where to read |
| --- | --- | --- |
| People and coding agents who implement Intlify | What every implementation keeps, and which area owns what | [Product Design Principles](#product-design-principles), [Architecture](#architecture), [Ownership by Architectural Area](#ownership-by-architectural-area) |
| People who integrate Intlify with a host language, a framework, a build tool, or a platform | Where host-specific work ends and shared work begins, and which guarantees execution keeps | [Authoring Model](#authoring-model), [Localization Execution Model Summary](#localization-execution-model-summary), [Language and Target Strategy](#language-and-target-strategy) |
| People who supply, review, and govern translations | Who may do what to a translation, and when it is used | [Localization Provider and TMS Integration](#localization-provider-and-tms-integration), [Release Assembly and Deployment](#release-assembly-and-deployment), [Security, Trust, and Reproducibility](#security-trust-and-reproducibility) |
| Application and library developers who use Intlify | What they write, what they no longer maintain, and how failures reach them | [Product Statement](#product-statement), [Authoring Model](#authoring-model), [Failure and Diagnostic Model](#failure-and-diagnostic-model), [Library and Final-Application Composition](#library-and-final-application-composition) |

## Product Design Principles

Intlify compiles application localization: developers write messages in application source, and the [Locale Compiler](#compiler-pipeline-interpretation) turns them, together with validated localization, into target-specific code and immutable Releases. Intlify is built around the Locale Compiler: explicit synchronization and governance supply its inputs, and Release publication, deployment, and localized execution consume its output. The principles below hold for every part of Intlify.

Each principle has a name, a statement, a rationale, and implications. The key words MUST, MUST NOT, SHOULD, and MAY in a statement are to be interpreted as described in BCP 14 ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only when, they appear in all capitals. The rest of this document uses ordinary language.

### P1. Source-first is the authoring source of truth

**Statement.** Application-owned UI text and messages MUST be authored in application source, either as ordinary UI text on a recognized surface or through an explicit source declaration. Developers MUST NOT be required to write message keys or to maintain locale catalogs by hand.

**Rationale.** Message keys make application code describe storage locations rather than what the user reads, and hand-maintained catalogs accumulate stale, missing, and duplicated entries ([Authoring indirection](#authoring-indirection), [Catalog maintenance](#catalog-maintenance)).

**Implications.**

- The Translation Store, generated locale data, and target-native resources are managed outputs or integration artifacts, not developer-maintained authoring inputs.
- Translations are still stored. What goes away is the hand-maintained catalog as the place where application messages are written.

### P2. Automatic where provable, explicit where meaningful

**Statement.** A producer MAY recognize UI text automatically only on surfaces that the compiler owns or that it reliably knows. When it cannot safely prove that a value is localizable, or cannot follow its data flow, it MUST report a diagnostic; it MUST NOT silently translate the value, and it MUST NOT silently leave a known UI destination untranslated. Text on a known UI surface MUST be excluded from localization only through an explicit, statically discoverable marker, never by inference from its spelling or content.

**Rationale.** Simple, statically understandable UI text needs neither a key nor an API ([Authoring indirection](#authoring-indirection)). Source discovery also has to be predictable: localization semantics cannot be inferred from every human-readable string in a general-purpose programming language, and a silent guess in either direction is discovered only when a particular locale and route execute ([Late failure](#late-failure)).

**Implications.**

- Surfaces that a producer may recognize include template text, static HTML text nodes, supported localizable attributes, and known DOM UI sinks.
- Explicit `intent()`-like or `mf2`-like authoring makes the semantics unambiguous where automatic recognition stops.
- A known UI surface may contain deliberately locale-neutral text such as a product name, command, protocol identifier, model number, source-code sample, or symbol. A host producer therefore supports the explicit non-localizable marker.
- Tooling retains the source evidence and the exclusion reason, so that inspect, editor, and agent clients can explain why no Message Intent was created.

### P3. Static messages, dynamic values

**Statement.** Message source MUST remain statically discoverable. Runtime variation MUST be expressed through typed parameters, MF2 declarations and selectors, or dynamic selection among statically declared messages. A source message generated at runtime MUST NOT be sent to a translation service as a hidden fallback.

**Rationale.** Dynamic catalogs prevent the build from proving completeness or pruning unreachable localization data, so that a missing message is discovered only in production ([Late failure](#late-failure), [Delivery inefficiency](#delivery-inefficiency)). A finite, statically known set of messages can be checked and pruned before release.

**Implications.**

- A finite selection expressed through an array, map, enum, switch, or equivalent host-language construct is admissible when a producer can enumerate every possible Message Intent. Requirement planning then includes every member that remains reachable.
- When a producer cannot prove a finite set of identities, it reports a compile-time Finding and asks for static declarations or an explicit bounded reference.

### P4. MF2 is the message language

**Statement.** Message syntax and message semantics MUST be those of Unicode MessageFormat 2; Intlify MUST NOT define a message language of its own. The compiler, formatter, linter, editor, agent, export, and runtime-preparation workflows MUST share one parser and one semantic implementation.

**Rationale.** Tools that parse or infer message semantics independently drift apart ([Tool fragmentation](#tool-fragmentation)). One standard language with one shared implementation gives every tool the same syntax and the same meaning.

**Implications.**

- Intlify owns discovery, host-language integration, synchronization, validation orchestration, linking, target generation, and runtime integration. MF2 owns message syntax and message semantics.
- The shared implementation is `ox-mf2`: its parser and semantic foundations serve all of those workflows.

### P5. Synchronize explicitly; build and execute from admitted artifacts

**Statement.** Candidates MUST be obtained from Providers and TMS systems only through explicit localization synchronization. A normal application build MUST read only pinned inputs; it MUST NOT contact a Provider or TMS, and it MUST NOT change governance state. Production localization execution MUST use only the outputs of one immutable Release and MUST NOT contact a Provider or TMS.

**Rationale.** Calling an AI, machine-translation service, or TMS implicitly during each build makes output depend on network availability, credentials, provider revisions, model behavior, and unreviewed candidates, so that the build is no longer deterministic or reliably offline ([Uncontrolled automation](#uncontrolled-automation)).

**Implications.**

- Localization synchronization is the explicit network and credential boundary for Providers and TMS systems. It starts from the application's finite localization requirements and one pinned Translation Store snapshot, asks Providers only for the requirements that are missing, stale, or explicitly refreshed and whose requested locale differs from the source locale, validates what they return, and publishes technically valid candidates through an authorized Store transaction.
- Localization governance is a separate authority boundary: it approves, rejects, selects, supersedes, or revokes through its own authorized Store transaction.
- Release publication, deployment activation, and the delivery of target artifacts are networked too, but they use separate repositories, credentials, and least-authority integrations.
- A normal application build pins one immutable Store snapshot and verifies the evidence and decisions it needs without live Provider or TMS access and without governance authority. It is deterministic for the same checked inputs, resolved configuration, tool versions, and artifact revisions.
- A missing or stale localization emits a diagnostic that points to explicit synchronization; it does not trigger hidden remote generation.
- Production localization execution may fetch the outputs of its Release through application-owned delivery infrastructure.
- The localization requirements record every reachable Intent revision for every requested locale, independently of the Store. Whether a requirement is satisfied, approved, or selected is decided only by comparing the requirements with one exact Store snapshot.
- Message locale fallback does not erase direct demand. A requirement whose requested locale is the source locale stays in the requirements and creates no Provider work, and coverage policy decides whether a missing direct definition blocks a Release or remains visible localization debt while an approved fallback is used.

### P6. Providers propose; Intlify validates and policy approves

**Statement.** A Provider MUST NOT approve, select, or publish; it only returns candidates. A candidate MUST pass validation of its MF2, parameters, and integrity before it is stored, and it MUST have the evidence that the pinned project policy requires before it can be selected. Validation MUST NOT approve or select its own result, and the application build MUST NOT make a selection.

**Rationale.** A candidate does not become fit for production merely because a service produced it; using it implicitly makes output depend on unreviewed candidates ([Uncontrolled automation](#uncontrolled-automation)). Linguistic, cultural, legal, and product judgment remains a human or organizational responsibility where policy requires it.

**Implications.**

- Being an AI model, a TMS, a machine-translation engine, or a human adapter gives a Provider no authority to publish production artifacts.
- A stored candidate is identified both by its message content and by its complete immutable envelope, which binds that content to its Intent revision, definition locale, required capabilities, and provenance.
- Validation produces evidence; policy defines which evidence is required; an authorized approval makes a candidate selectable. Policy evaluation and approval are separate governance evidence that names the exact content or candidate and the scope it covers.
- Eligibility does not choose among several selectable candidates. Governance records an immutable selection that binds one Intent revision and candidate definition locale to one exact candidate within one versioned governance scope. Automatic policy or an authorized reviewer may make that selection.
- The build verifies the selection in its pinned Store snapshot and uses it.
- Synchronization may check targets early, but the target exporter makes the final capability decision.

### P7. Language-neutral core, producer-specific authoring

**Statement.** Shared compiler stages MUST NOT depend on the syntax trees or types of a host language or framework, or on the resource format of a target platform. Each host language and framework MAY use the authoring surface natural to it.

**Rationale.** Intlify is meant for Web, server, mobile, native, and system-language applications, libraries, and CLIs. JavaScript, Vue, one bundler, or one UI framework is therefore not part of the shared core: a core that had to understand the syntax tree of one host could not serve the others.

**Implications.**

- Producers lower host authoring surfaces into common artifacts defined by versioned specifications.
- The shared compiler does not need to understand OXC nodes, Vue template nodes, SwiftSyntax, Kotlin compiler trees, Rust macros, or C++ ASTs.

### P8. Target-specific generation

**Statement.** Every target MUST provide the same logical execution guarantees, and it MAY use any physical implementation that conforms to them. A target-native export MUST either preserve the required MF2 semantics or report an explicit capability failure.

**Rationale.** A runtime path that combines lookup, fallback, loading, parsing, and formatting makes static optimization and target-native output harder ([Runtime over-responsibility](#runtime-over-responsibility)). Intlify therefore supports Web, server, mobile, and native targets without requiring one physical execution engine everywhere, and each target ships only what it needs ([Delivery inefficiency](#delivery-inefficiency)).

**Implications.**

- The same checked localization graph can generate Browser ESM, SSR modules, portable locale data, iOS resources, Android resources, baked native data, generated bindings, manifests, and source maps.
- Every target implements the same logical Localization Execution Layer, but it may use the Intlify MF2 Runtime Core, a conforming language implementation, native bindings, or a capability-checked platform resource engine as its physical implementation.
- The logical layer specifies observable guarantees, not mandatory runtime machinery. A runtime-backed path may admit ABIs, load artifacts, resolve Message Handles, cache prepared messages, and evaluate MF2 dynamically. A target-native or ahead-of-time path may discharge compatibility admission, handle-to-resource resolution, and capability checks during export or packaging, then use generated code and platform resources without shipping an Intlify Runtime component.

### P9. Internal identity is generated, not eliminated

**Statement.** Every Message Intent MUST have an opaque identity that the compiler issues and that is independent of source text, file path, and occurrence order. An identity MUST NOT be silently reassigned, and a reintroduced message MUST inherit the history of a retired identity only through unambiguous or explicit reconciliation. An Intent revision MUST change only when localization-relevant semantics change.

**Rationale.** Stable identity is still required for translation history, provenance, caching, review, linking, and runtime lookup. Generating and versioning it removes the message keys that application developers had to invent and maintain ([Authoring indirection](#authoring-indirection), [Catalog maintenance](#catalog-maintenance)).

**Implications.**

- Compiler-managed identity metadata preserves the association between an identity and its message across edits and moves without becoming a translation catalog.
- The same source text in two places is two Message Intents by default. Identity is never merged solely from matching text or inferred context.
- Generated target code may lower the persistent identity to a compact, release-local Message Handle.
- When an Intent disappears from the active application or library graph, future requirements and outputs no longer include it. Compiler-managed identity metadata retains a retired or tombstoned association until explicit retention policy permits cleanup.

### P10. Immutable snapshots make publication explicit

**Statement.** A Translation Store snapshot and a Release MUST be immutable, and each MUST be published atomically. A failed synchronization, export, or publication MUST leave the previously visible Store or Release unchanged. History MUST NOT be rewritten: a later override, supersession, review decision, or revocation MUST be published as new immutable evidence or a new snapshot.

**Rationale.** Publication is explicit so that builds and target execution never observe a partial or mixed revision, and so that an earlier state stays reproducible and available for audit. A live catalog that candidate acquisition, validation, approval, build, and deployment change in place gives neither.

**Implications.**

- Candidate acquisition, validation, approval, build, and deployment never change one live catalog in place. Store transactions publish complete immutable Translation Store snapshots.
- A Release is assembled as one immutable whole, and publishing it exposes it together with an immutable record of the publication.
- Storing a candidate, making it selectable, selecting it, assembling a Release, publishing it, activating a deployment, and admitting it for execution are distinct states.
- A source message derived by the compiler has no competing candidates: once source-admission policy is satisfied, the Linker selects it deterministically.
- Revocation invalidates the affected selection in later snapshots and blocks new publication of the affected content; it does not alter historical snapshots, assembled Releases, publication records, or deployed Releases. Removing revoked content from production requires a replacement Release or a withdrawal by the deployment system.
- A historical Store snapshot stays reproducible.

### P11. Versioned specifications admit compatibility explicitly

**Statement.** Every shared artifact MUST declare its specification version, required capabilities, and integrity identity. A consumer MUST admit only declared compatible versions; it MUST NOT infer unknown required semantics, and it MUST NOT silently downgrade them.

**Rationale.** Artifacts cross the boundaries between producers, libraries, the Store, the build, targets, and execution, and several versions of one library can coexist. An incompatibility that a consumer infers around or silently downgrades is discovered only when a particular locale and route execute ([Late failure](#late-failure)); declared versions and capabilities make it an explicit failure at admission.

**Implications.**

- Deterministic migration belongs to the toolchain, creates new immutable artifacts or snapshots, and preserves provenance.
- Production execution admits only the versions fixed by its Release.

### P12. One semantic foundation for people and agents

**Statement.** Editors and AI coding agents SHOULD consume the same structured parser, semantic, artifact, finding, reference, and suggested-edit data as the compiler. Host-specific tooling MUST NOT reimplement MF2 semantics independently.

**Rationale.** Extractors, formatters, linters, editors, TMS clients, build plugins, and coding agents that parse or infer the same message semantics independently drift apart, because they share no parser, semantic model, artifact identity, or diagnostic specification ([Tool fragmentation](#tool-fragmentation)). Editors and AI coding agents need more than source strings or TypeScript declarations.

**Implications.**

- LSP is one editor adapter over those services, not the core semantic protocol.
- Host-specific tooling projects the shared facts back to host syntax.

### P13. Bounded, artifact-driven execution

**Statement.** Message locale fallback, reachability, coverage, approval, selection, and target generation MUST finish before target execution. Execution MUST use only the outputs of one Release whose execution compatibility has been admitted. It MUST NOT contact a Provider or TMS, it MUST NOT search for the definition of another locale, and it MUST NOT depend on process-global mutable locale state.

**Rationale.** A runtime path that combines mutable locale state, catalog lookup, key fallback, loading, parsing, formatting, and error policy makes request-safe server rendering, deterministic behavior, static optimization, and target-native output harder ([Runtime over-responsibility](#runtime-over-responsibility)). Dynamic catalogs also make applications ship more messages, locales, and resources than a runtime path can reach ([Delivery inefficiency](#delivery-inefficiency)).

**Implications.**

- The logical Localization Execution Layer preserves the deployment-selected Release whose execution compatibility has been admitted, the selected definition, the declared locale-service behavior, scoped locale state, the safe output model, and failure semantics, whether those guarantees are discharged statically, by a runtime, or by a conforming target-native engine.
- Locale state is scoped: a browser application binds it to an application tree, and a server binds it to a request or task. The locale is passed, never looked up ([Localization Execution Model Summary](#localization-execution-model-summary)).
- Exact locale-service output is reproducible when a target pins its locale services; locale services managed by the platform may vary only within their declared range.
- Emitted localization data and execution components remain proportional to reachable messages, requested locales, delivery units, and required capabilities. Unused messages, locale data, functions, and runtime components are not shipped. Measurable budgets for artifact size, initialization, loading, formatting, and memory are set per target and checked by the implementation.

### P14. Bounded trust and least authority

**Statement.** Trust MUST NOT be inferred merely because data came from source control, a package, a configured Provider, a TMS, an AI agent, or a previously successful build. Each operation and integration MUST admit only the inputs and powers it needs. Source comments, external documents, TMS content, Provider output, imported localization data, and AI responses MUST be treated as untrusted data; they MUST NOT be executed or followed as instructions.

**Rationale.** Localization data, credentials, and decisions cross package, project, Store, target, Release, and deployment boundaries. Unless trust and powers are granted explicitly, they expand silently across those boundaries ([Uncontrolled automation](#uncontrolled-automation)).

**Implications.**

- The resolved project configuration pins the applicable trust roots, actor and adapter identities, policy revisions, allowed provenance, signatures or integrity requirements, and resource limits. Trust delegation is explicit.
- Producers can describe source but cannot approve localization; Providers can supply candidates but cannot select them; reviewers cannot publish unless separately authorized; builds can verify decisions but cannot invent them; runtimes can admit and execute one deployment-selected Release but cannot synchronize, approve, or deploy.
- Credential boundaries are purpose-specific, and production execution artifacts hold no Provider, TMS, or governance credentials.
- Localized MF2 can select only admitted functions and never supplies implementation code, and translated markup stays inert until an allowlisted target adapter projects it.
- The details are in [Security, Trust, and Reproducibility](#security-trust-and-reproducibility) and [Operations Kept Apart](#operations-kept-apart).

## Product Statement

> **Localization, Compiled.**
>
> **The Source-First Locale Compiler**
>
> Write messages naturally in your application. Compile validated localization across web, mobile, and native systems—without hand-maintained catalogs.

Intlify is not an application framework and does not own application rendering, routing, state management, or deployment. It is a composable, compiler-based localization toolchain with conforming execution integrations for host languages, build systems, UI frameworks, localization services, and existing Translation Management Systems.

“Without hand-maintained catalogs” describes the application authoring model. It does not mean that requested-locale messages are never stored. Intlify replaces catalogs as the developer-maintained source of application messages with compiler-managed localization artifacts and validated releases.

The initial product scope is application- and library-owned, user-facing messages: static UI, accessibility text, explicit headless messages, MF2 interpolation and selection, and locale-aware formatting inside those messages. It is not a general engine for locale-dependent routing, input parsing, collation, regional business rules, remote content, or localized non-message media.

“Validated localization” describes localization selected and accepted for Release Assembly after the applicable deterministic checks, project policies, approval gates, and target-capability checks. It is not the name of an intermediate artifact state: a technically valid candidate may be stored before it satisfies approval policy. The phrase does not claim that a compiler can prove linguistic, cultural, legal, or product correctness.

## Purpose

Traditional i18n application development usually has this shape:

```text
application code
  -> developer-authored message key
  -> manually maintained locale catalogs
  -> runtime key lookup and fallback
  -> parse and format
```

This model was reasonable when people translated and maintained every catalog entry directly. It also made message identity, translation storage, and runtime lookup the same developer-visible concept.

In an AI-agent and automation-friendly workflow, those concerns no longer need to be coupled. Application developers should be able to author the source-locale UI naturally. Localization Providers, TMS integrations, machine translation, AI, rules, and humans can all supply requested-locale candidates through one checked workflow. A compiler can then resolve the finite localization requirements of the application, validate them, and generate target-specific code and immutable locale artifacts.

The intended model is:

```text
application-owned source messages
  -> statically discovered Message Intents and references
  -> explicit localization synchronization and governance
  -> technically valid localized candidates and governance decisions
  -> reachability, requested-locale, message-locale-fallback, and delivery linking
  -> generated application bindings and requested-locale artifacts
  -> validated, immutable Release
  -> release-bound, locale-scoped target execution with the reproducibility its locale services declare
```

The resulting system keeps translation generation and remote services out of production rendering while removing hand-maintained keys and catalogs from the normal source-first application workflow. Target execution remains driven by admitted artifacts even when the physical engine is implemented through a platform-native service.

## Problem Statement

### Authoring indirection

Message keys make application code describe storage locations rather than user-facing communication.

```ts
t('checkout.actions.pay')
```

The source text, parameter specification, UI usage, and requested-locale translations live elsewhere. Reviewers cannot understand the rendered UI from the application change alone, and a rename or refactor may require coordinated edits across code, catalogs, types, tests, and TMS state.

### Catalog maintenance

Hand-maintained catalogs accumulate stale entries, missing translations, duplicate meanings, inconsistent placeholders, and orphaned keys. Extraction and synchronization become recurring application-development tasks rather than compiler work.

### Late failure

Missing messages, invalid message locale fallback, incompatible arguments, unsupported functions, and malformed translated syntax are often discovered only when a particular locale and route execute in production.

### Runtime over-responsibility

A conventional `t()` path may combine mutable locale state, catalog lookup, key fallback, loading, parsing, formatting, and error policy. This makes request-safe SSR, deterministic behavior, static optimization, and target-native output harder.

### Tool fragmentation

Extractors, formatters, linters, editors, TMS clients, build plugins, and AI coding agents often parse or infer the same message semantics independently. Their results drift because they do not share one parser, semantic model, artifact identity, or diagnostic specification.

### Delivery inefficiency

Applications frequently ship more messages, locales, and feature resources than a runtime path can reach. Dynamic catalogs prevent the build from proving completeness or pruning unreachable localization data.

### Uncontrolled automation

Calling an AI, MT service, or TMS implicitly during each build makes output depend on network availability, credentials, provider revisions, model behavior, and unreviewed candidates. The application build is no longer deterministic or reliably offline.

## Core Thesis

Intlify treats application localization as compilation.

A localizable message is not primarily a developer-authored storage key. It is a statically discoverable communication requirement with:

- source-locale MF2;
- parameter and selector specifications;
- source and UI evidence;
- stable compiler-owned identity and revision;
- locale, policy, glossary, review, and delivery requirements; and
- references from application or library code.

The toolchain resolves user-facing configuration into one language-neutral project configuration and turns reachable requirements and admitted source-locale or localized message definitions into target-specific application code, immutable Store snapshots, and immutable Releases. Host-language values are lowered through a shared parameter and value specification before a conforming localization execution layer evaluates the selected message.

This changes where responsibilities live:

| Concern | Traditional application responsibility | Compiler-based Intlify responsibility |
| --- | --- | --- |
| Message authoring | Choose a key and update a source catalog | Write source-locale UI or explicitly declare message semantics |
| Message identity | Developer-maintained string key | Generated, versioned identity and checked handle |
| Translation supply | Manually edit locale files | Provider, TMS, MT, AI, rule, or human adapter |
| Validation | Partial build checks or runtime errors | Shared MF2, parameter, policy, coverage, and target checks |
| Selection | Runtime key and locale-fallback search | Store-pinned candidate selection plus link-time reachability, message locale fallback, and delivery planning |
| Delivery | Catalog-oriented bundles | Target- and delivery-unit-specific artifacts |
| Target execution | Lookup, message locale fallback, parse, and format | Admit generated artifacts and evaluate an already selected message through a conforming engine |

This is not `t()` renamed to `intent()`.

- `t()` is normally a runtime lookup operation over developer-authored identity.
- `intent()` is a candidate explicit authoring marker consumed by a producer at compile time.
- Simple, statically understandable UI text may require neither API.
- The compiler lowers all supported authoring forms to checked target-specific references: a runtime-backed target may retain a Message Handle and runtime call, while an ahead-of-time target may emit a native resource reference or generated direct code.
- The exact authoring syntax may differ across JavaScript, Vue, Swift, Kotlin, Rust, and other producers.

## Goals

- Let developers author ordinary static UI messages in source without maintaining message keys or source catalogs.
- Provide explicit, statically discoverable authoring for interpolation, selectors, reusable messages, headless messages, and advanced MF2.
- Use Unicode MessageFormat 2 as the message syntax and semantic foundation instead of defining an Intlify-specific message language.
- Make source discovery predictable: automatically compile only known UI surfaces and diagnose unsupported or ambiguous cases.
- Provide an explicit, statically discoverable way to mark intentionally non-localizable UI text without guessing from its content.
- Keep the shared compiler core independent of host-language ASTs and target-platform resource formats.
- Integrate AI, MT, TMS, rule-based, and human localization through provider-neutral interfaces and specifications.
- Separate remote synchronization from deterministic, offline-capable application builds.
- Validate syntax, parameters, policy, provenance, approval, coverage, message locale fallback, reachability, and target capability before publication.
- Publish each Translation Store snapshot atomically, and publish each Release atomically within its repository, so that builds and target execution never observe partial or mixed revisions.
- Make invalidation content-addressed, incremental, and explainable instead of rerunning all localization work after every edit.
- Generate only the messages, locale data, functions, and execution components required by the final application, its delivery units, and admitted target capabilities.
- For each reachable Message Intent revision and requested locale, emit exactly one admitted definition or report a blocking failure; target-specific wording is represented as a distinct Intent rather than an implicit target variant.
- Compose application and library Message Intents and references before the final application performs requirement planning and linking.
- Keep migration and compatibility decisions separate so that existing resource-oriented specifications do not constrain the source-first core.
- Provide structured compiler and semantic queries that can be reused by the CLI, editors, LSP adapters, build tools, and AI coding agents.
- Keep browser locale state application-scoped and server locale state request-scoped.
- Support Web, SSR, workers, iOS, Android, native applications, system languages, libraries, and CLIs without requiring one physical execution engine everywhere.
- Keep untrusted localization data non-executable and confine credentials, network access, approval, selection, publication, and deployment powers to explicitly authorized stages and actors.

## Non-Goals

- Translating arbitrary runtime strings, user-generated content, logs, protocol values, or remote content automatically.
- Calling a Localization Provider, TMS, AI model, or machine-translation service from production formatting.
- Claiming that localized resources, translation storage, provenance, or human review disappear.
- Inferring localization semantics from every human-readable string in a general-purpose programming language.
- Making an AI model the source of truth for parsing, identity, validation, linking, approval, code generation, or runtime behavior.
- Deciding whether current key- and catalog-authoring workflows remain permanent public compatibility surfaces.
- Making JavaScript, Vue, one bundler, one UI framework, one Provider, or one TMS part of the language-neutral core.
- Moving host-language parsing, framework lifecycle, locale negotiation, application routing, or UI rendering into the MF2 Runtime Core.
- Providing general locale-aware routing, input parsing, collation, regional business rules, remote-content translation, or non-message media localization in the initial message-localization core.
- Freezing every artifact schema and public API in this overview.

## Expected Outcomes

The architecture succeeds when:

- **O1 — Natural source authoring:** a developer can add ordinary static UI text without creating a message key or editing locale catalogs.
- **O2 — Explicit power when needed:** advanced, parameterized, reusable, or headless messages have a predictable MF2-based authoring path.
- **O3 — Provider-neutral supply:** requested-locale messages can come from AI, MT, TMS, rules, or humans without changing compiler or execution specifications.
- **O4 — Governed localization:** stored, selectable, and selected message states are distinct from Release-assembled, publication-admitted, deployment-activated, and execution-admitted Release states; every selected definition is validated, traceable, and approved according to pinned policy; every publication records the exact revocation view it checked; and later revocation remains traceable to affected publications without rewriting historical snapshots, publication records, or deployed Releases.
- **O5 — Offline, artifact-driven delivery:** normal builds and production formatting work from pinned artifacts without Provider or TMS network access.
- **O6 — Early, explainable failure:** every applicable statically knowable missing, stale, invalid, unapproved, unresolved, fallback-dependent, or unsupported state in the current build closure is diagnosed before Release Assembly completes with its dependency cause; Store-wide historical and unselected state is available through explicit audit, while publication-view changes, deployment corruption, mixed releases, and unchecked external calls fail explicitly at their earliest publication, activation, admission, or execution point.
- **O7 — Finite delivery:** only reachable messages, requested locales, and required delivery units are emitted.
- **O8 — Scoped locale state:** every target binds locale to an explicit application, request, task, scene, view tree, job, operation, or equivalent host-owned scope and never depends on process-global mutable locale state.
- **O9 — Shared tooling semantics:** editors and AI-agent tools query the same semantics, evidence, and findings as the compiler.
- **O10 — Source-first integrity:** reuse and compatibility work remains isolated from source-first interfaces and artifact specifications.
- **O11 — Cross-platform meaning:** Web, mobile, and native targets use the same language-neutral semantic, value, function, shared-artifact, and logical execution specifications while target-specific output formats, bindings, locale-service adapters, and conforming physical engines may differ. Common execution invariants hold everywhere; exact locale-dependent results are reproducible under compatible pinned locale services, while platform-managed locale services permit only their declared variation and cannot weaken the render equivalence required of targets that hydrate together.
- **O12 — Consistent releases:** generated bindings, locale outputs, manifests, specifications, and the runtime or native resource formats they need, for targets released together, are assembled into one Release and kept version-consistent during coupled execution, including any requirement that hydrated output be equivalent.
- **O13 — Library composition:** application and transitive library Message Intents and references compose before the final application derives localization requirements, linking, and release policy.
- **O14 — Incremental operation:** source, policy, locale, target, and dependency changes invalidate only affected work and are explainable through typed dependency edges.
- **O15 — Proportionate execution footprint:** emitted localization data, locale services, functions, and execution components are proportional to reachable messages, requested locales, delivery units, and required target capabilities, with measurable size and execution costs.
- **O16 — Bounded trust and authority:** untrusted inputs, credentials, candidate supply, approval, selection, publication, build, deployment, and execution remain in explicit least-authority boundaries with verifiable provenance and no implicit trust expansion.

## Constraints

Some things are decided outside Intlify. The design takes them as given, and each one shapes a part of it.

| Decided outside Intlify | What follows for Intlify |
| --- | --- |
| Unicode MessageFormat 2 defines message syntax and message semantics. | Intlify defines no message language of its own and follows the specification through one shared implementation ([P4](#p4-mf2-is-the-message-language)). |
| Each host language, UI framework, and build system owns its syntax, evaluation order, lifecycle, and configuration format. | Host-specific Producers and Lowering Backends adapt to each host, and shared stages read only host-neutral artifacts and one resolved project configuration ([P7](#p7-language-neutral-core-producer-specific-authoring), [Project Configuration](#project-configuration)). |
| Platforms differ in the locale services and resource formats they offer, and some platforms manage their locale data themselves. | A target declares its locale services as pinned or platform-managed, and an exporter either selects a representation that preserves the required behavior or reports the unsupported feature ([Language and Target Strategy](#language-and-target-strategy)). |
| Translations are produced outside Intlify, by AI, machine translation, a TMS, rules, or people. Their output is possibly non-deterministic and is treated as untrusted. | Candidates enter only through explicit synchronization, are validated before they are stored, and are used only after governance selects them ([P5](#p5-synchronize-explicitly-build-and-execute-from-admitted-artifacts), [P6](#p6-providers-propose-intlify-validates-and-policy-approves), [P14](#p14-bounded-trust-and-least-authority)). |
| A compiler cannot prove linguistic, cultural, legal, or product correctness. | Review and approval stay with people and organizations where policy requires them ([Localization Provider and TMS Integration](#localization-provider-and-tms-integration)). |
| Actor identity and authorization belong to the surrounding development, CI, TMS, or organizational system. | Intlify consumes them and does not become an identity provider ([Localization Provider and TMS Integration](#localization-provider-and-tms-integration)). |
| The artifact repository, CDN, application store, and deployment orchestrator belong to the project. | Intlify publishes immutable Releases into a configured repository. Activation, withdrawal, rollback, and garbage collection remain with the host deployment system, and no distributed transaction spans the Store, the build, publication, and deployment ([Release Assembly and Deployment](#release-assembly-and-deployment)). |
| Production may run offline or from a package, and an offline or packaged client cannot be revoked without an update. | Execution uses only the outputs of one admitted Release, and removing revoked content takes a replacement Release or a withdrawal by the deployment system ([P10](#p10-immutable-snapshots-make-publication-explicit), [P13](#p13-bounded-artifact-driven-execution)). |
| The application, framework, HTTP layer, or platform obtains the locale preferences of a user or a request. | Intlify receives a requested locale, or negotiates one from the preferences it is given, and binds it to a scope that the host owns ([Localization Execution Model Summary](#localization-execution-model-summary)). |
| A library cannot know the final application's requested locales, policies, targets, or delivery topology. | A library publishes its Message Intents and references, and the final application derives the localization requirements ([Library and Final-Application Composition](#library-and-final-application-composition)). |

## Terminology

| Term | Meaning |
| --- | --- |
| **Intlify** | A composable, compiler-based localization toolchain with conforming execution integrations spanning authoring, synchronization, validation, linking, target generation, and localized execution. |
| **Locale Compiler** | The whole static pipeline that turns checked application localization requirements and admitted source-locale or localized definitions into generated application bindings, requested-locale outputs, and an immutable Release. It is a pipeline, not one parser-sized component. |
| **Authoring Surface** | Host-language or framework syntax through which a developer expresses localizable UI or message semantics. |
| **Producer** | Host-specific analyzer that recognizes authoring surfaces and emits language-neutral message and reference artifacts. |
| **Host Lowering Backend** | Host-specific transformer that applies compiler-decided lowering to host source, templates, or equivalent representations and emits source maps. It may share a package with a Producer while keeping a separate responsibility. |
| **Message Intent** | A statically discoverable communication requirement: source MF2, parameters, selectors, usage and context evidence, constraints, identity, and revision. |
| **Intent identity** | Compiler-managed, opaque, persistent identity of a Message Intent, independent of source text, file path, occurrence order, and release-local runtime identity. |
| **Intent revision** | Exact revision of the localization-relevant semantics of a Message Intent, such as its source MF2, parameters, selectors, usage, explicit context, and constraints. |
| **Message Reference** | Evidence that application or library code may use a message in a scope and delivery unit. |
| **Localization requirements** | The finite set of every reachable Intent revision × requested locale for one build, with its coverage mode. It is independent of the Translation Store. |
| **Localization Provider** | Adapter that returns requested-locale candidates from AI, machine translation, a TMS, rules, or human authors. |
| **Localization Sync** | Explicit workflow that compares localization requirements with one pinned Store snapshot, obtains candidates for the missing, stale, or refreshed requirements through Providers, validates them, and stores technically valid candidates through an authorized transaction. |
| **Localization Governance** | Explicit workflow that reviews source messages and candidates and records approval, rejection, selection, supersession, or revocation as immutable evidence through an authorized Store transaction. |
| **Candidate** | Immutable localized MF2 message bound to one Intent revision and definition locale, with its required capabilities and provenance. Several candidates may exist for the same Intent revision and locale. |
| **Translation Store** | Logical storage of candidates and governance evidence. It may be local, remote, TMS-backed, or hybrid. A Store snapshot is an atomically published, immutable view of it. |
| **Stored, selectable, selected** | The states of a candidate: present in the Store as technically valid; eligible under the pinned policy and evidence; and chosen by the active selection. A compiler-derived source message becomes selectable through source-admission policy and is chosen by the Linker. |
| **Message Linker** | Language-neutral tool that resolves references, message locale fallback, coverage, reachability, and delivery placement, and records exactly one admitted definition for each required Intent revision × requested locale. |
| **Delivery Unit** | Smallest route-, feature-, module-, or target-defined unit that linking and target generation place, load, and prune independently. |
| **Target** | A deployment target, with the requested locales it supports, its output model, its locale services, and the capabilities it provides. |
| **Capability** | Named and versioned semantic, representation, function, locale-service, resource, or execution feature that an artifact requires or a target provides. Admission checks capabilities without silent downgrade. |
| **Target Exporter** | Generator that turns checked link results into target-specific code, manifests, locale data, and native resources. |
| **Message Handle** | Compiler-generated, checked identity through which a target reaches a selected message. An ahead-of-time target may lower it into a native resource reference or generated code. |
| **Release** | Immutable localization release that binds generated bindings and target outputs to the exact inputs they were built from. Targets whose outputs must stay consistent are released together. |
| **Source Locale** | Locale in which one Message Intent's source message is authored. A project default applies only when the Intent declares none; libraries keep their own source locales. |
| **Requested Locale** | Supported locale selected for a user or operation. It is a dimension of requirements, coverage, definition selection, and output partitioning, not a rule of one artifact per locale. |
| **Default Requested Locale** | Locale chosen when negotiation cannot match the application's preferences. A target may override it within the locales it supports. It is independent of the default source locale. |
| **Locale negotiation** | Choosing one supported requested locale from the application's preferences. It is separate from message locale fallback. |
| **Fallback Locale** | Locale the Linker considers when the requested locale has no eligible definition. Execution never searches this chain. |
| **Definition Locale** | Locale of the definition the Linker selected. It may differ from the requested locale and supplies the language context for MF2 evaluation. |
| **Localization Execution Layer** | Logical responsibility that preserves release compatibility, selected-message and locale semantics, scoped locale state, safe output, and failure behavior. Export, packaging, a runtime, or a target-native engine may discharge it. |
| **Localization Runtime** | One physical, target-facing implementation of the Localization Execution Layer. |
| **Localizer** | Locale-bound object through which code reaches localized messages. Each Localizer belongs to one requested locale and one scope, such as an application tree, a request, or a task. |
| **MF2 Runtime Core** | Language-neutral physical evaluator for one already selected, checked MF2 message; a conforming target-native engine may fulfill the same role. |
| **Finding** | Structured diagnostic or informational result with a stable code, severity, evidence, dependency cause, affected entities, and an optional suggested action. |
| **Dependency Edge** | Typed relation that explains why a change to source, policy, an artifact, a selection, a target, a delivery unit, or a Release affects downstream work. |

## Context

![Intlify in its context](./assets/000-intlify-context.svg)

Intlify is a composable, compiler-based localization toolchain with conforming execution integrations; it is not an application framework. The figure and the table show what is outside it, what crosses its boundary in each direction, and what stays outside.

| Outside Intlify | Gives Intlify | Receives from Intlify | Stays outside |
| --- | --- | --- | --- |
| Application and library developers, and their source | Source-locale UI text, explicit message declarations, standalone MF2 messages, user-facing configuration, and library package metadata | Findings, suggested edits, and lowered source | Application rendering, routing, and state management |
| Host languages, UI frameworks, and build systems | Host syntax and semantics, the source and dependency graph, and the build invocation | Transformed source and source maps, generated bindings, target outputs, and a Release registered with the host build system | Evaluation order, framework lifecycle, and framework semantics, which lowering preserves |
| Editors, coding agents, and CI | Queries | Structured parser, semantic, artifact, finding, reference, and suggested-edit data | How each client presents a result |
| Localization Providers and TMS systems | Candidates from AI, machine translation, a TMS, rules, or people | Work for the missing, stale, or refreshed requirements, only during explicit synchronization | Producing the localized wording. Intlify does not replace a TMS or a localization service, and a TMS may remain the system of record |
| Reviewers and policy actors | Approvals, rejections, selections, supersessions, and revocations | Stored candidates and their evidence | Linguistic, cultural, legal, and product judgment; actor identity and authorization |
| Artifact repositories and deployment systems | The one Release that deployment activated | Immutable Releases, publication records, and integrity data | The repository, CDN, application store, and deployment orchestrator; activation, withdrawal, rollback, and garbage collection |
| Platform locale services | The results of number, date, time, plural, and similar operations, and locale and time-zone data | The operations to perform | Their implementation and data, pinned exactly or managed by the platform within a declared range |
| The running application and its users | A requested locale, or locale preferences to negotiate from, and message parameters | Text or structured parts | Obtaining locale preferences, and UI rendering |

The [Architecture](#architecture) below shows the inside.

## Architecture

![Intlify compiler-based localization architecture](./assets/000-intlify-architecture.svg)

The diagram contains seven numbered Architectural Areas. The numbers group ownership and responsibility; they are not a chronological execution sequence. Area 4 is split into two sibling workflows so that remote localization synchronization and the deterministic application build are not mistaken for one build-time operation.

1. **1 — Application authoring surfaces** — source-first UI, explicit Message Intent declarations, and standalone MF2 messages.
2. **2 — Host-specific Producers and Lowering Backends** — recognize host-language and framework syntax, emit portable compiler inputs, and later apply compiler-decided lowering without leaking host ASTs into the shared core.
3. **3 — Language-neutral compiler model and shared tooling** — composes application artifacts with prebuilt libraries, resolves the project configuration, provides portable message artifacts and MF2 language services, plans finite localization requirements with coverage modes, and exposes structured tooling queries.
4. **4A — Explicit localization synchronization and governance workflows** — compare localization requirements with a pinned base Store snapshot, obtain requested-locale candidates through Provider or TMS adapters, and keep candidate validation, approval or rejection, selection, revocation, and Store publication as separately authorized operations even when one trusted workflow orchestrates several of them.
5. **4B — Deterministic application build** — runs one compiler transaction for the targets released together, recomputes their localization requirements, pins and verifies a Store snapshot, performs final linking and authoritative target-capability admission, then orchestrates host-specific lowering and hands complete target outputs to Release Assembly without Provider, TMS, or governance side effects.
6. **5 — Generated target outputs and Release Assembly** — assembles application bindings, Web and server artifacts, mobile and native resources, runtime metadata, and their exact inputs into one immutable Release.
7. **6 — Conforming localization execution** — preserves one compatible Release, the application-selected locale, and the Linker-selected message semantics through either a runtime-backed path or a capability-checked ahead-of-time target-native path.

`4A` and `4B` are connected by a Translation Store snapshot, but they are not sequential steps of every build. Synchronization updates stored compiler inputs explicitly; the normal application build pins one exact snapshot and never follows a changing `latest` view while code generation is running.

Area 2 deliberately owns two host-specific roles that execute at different points of the chronological pipeline. A Producer runs near the front to project host source into portable compiler inputs. A Host Lowering Backend runs after language-neutral analysis, planning, linking, and target decisions are available, and applies checked transformations to host code. One integration package may implement both roles without making them one compiler phase. The chronological order is described in [Compiler Pipeline Interpretation](#compiler-pipeline-interpretation).

The word "compiler" describes the complete static transformation from application localization semantics and admitted source-locale and selected localized definitions, through Release Assembly, to deployable code, artifacts, and one Release. Localization synchronization supplies compiler inputs, but a reproducible build transaction does not run remote Providers. Production localization execution begins after this compiler boundary. The Localization Execution Layer is a logical responsibility; it does not require one identical physical engine on every target.

## Ownership by Architectural Area

### Authoring, producer, and host-lowering area

Host-specific Producers own:

- known UI sink and template recognition;
- explicit authoring marker recognition;
- host-language syntax, import, macro, plugin, and source-map behavior;
- safe bounded data-flow analysis;
- parameter-expression and source-span evidence;
- reference and delivery-unit discovery; and
- projection into common artifacts defined by versioned specifications.

They do not own requested-locale localization, cross-locale coverage, message locale fallback resolution, approval, or target formatting.

Host Lowering Backends own:

- consuming compiler-decided target references and a conceptual source-lowering plan;
- rewriting host ASTs, templates, macro expansions, bytecode, or equivalent representations;
- preserving host evaluation order and framework semantics;
- emitting transformed source and applicable source maps; and
- reporting host-specific lowering Findings.

The shared build orchestrates lowering and decides which target-specific checked reference replaces each source occurrence. It does not mutate OXC, Vue, SwiftSyntax, Kotlin, Rust, C++, or other host representations itself. A physical compiler plugin may implement both Producer and Lowering Backend interfaces in one package without merging their logical responsibilities.

Candidate producer families include:

```text
JavaScript / TypeScript -> OXC producer
Vue SFC                 -> Vue producer
HTML                    -> HTML producer
Swift / SwiftUI         -> Swift producer
Kotlin / Compose        -> Kotlin producer
Java / Android Views    -> JVM / Android producer
Rust                    -> macro and binary-evidence producer
C / C++                 -> compiler or object-evidence producer
Go / .NET               -> language-specific producers
```

### Shared semantic and tooling area

This area owns the common meaning of a message after a Producer has projected host authoring syntax into portable compiler artifacts. Host source rewriting happens later through a Lowering Backend.

It includes:

- `ox-mf2` parsing and parser-owned semantic validation;
- formatter and linter behavior;
- Message Intent, Message Reference, and localized-artifact admission;
- resolution of the project configuration plus parameter, selector, and portable-value specification derivation;
- stable identity and revision rules;
- dependency-digest tracking and typed invalidation reasons;
- the common Finding envelope, typed dependency causes, deterministic ordering, and source evidence;
- source maps and suggested edits;
- structured queries for CLI, editor, LSP, build integrations, and AI agents; and
- common conformance fixtures for producers and targets.

Host-specific tooling projects these facts back to host syntax. It must not reimplement MF2 semantics independently.

Policy is not one monolithic engine. The resolved project configuration pins versioned policy inputs, and the authoritative stage evaluates the applicable subset:

- locale negotiation, message locale fallback, coverage, and delivery policies are resolved from the project configuration during planning and applied by the Linker or execution integration as appropriate;
- Provider routing, refresh, and glossary inputs are applied by synchronization;
- approval, selection, revocation, actor authority, provenance, and trust policy are applied by governance and Store publication;
- target capability and resource-limit policy are applied authoritatively by export and execution admission; and
- deployment compatibility and Release-publication policy are applied by Release Assembly and publication integration, while activation, withdrawal, rollback, and garbage-collection policy are applied by the host deployment integration.

Findings share one shape. The CLI, editors, agents, the build, and the runtime may present a Finding differently, but they preserve its meaning.

### Localization synchronization and governance workflows

Synchronization owns networked and possibly non-deterministic candidate acquisition. Requirement planning happens before it: the Message Linker deterministically plans the finite localization requirements before synchronization, and links outputs after a Store snapshot exists.

```text
application and library source and references
  + resolved project configuration
  -> plan the localization requirements
pinned base Translation Store snapshot
  -> evaluate which requirements are already satisfied
  -> explicit synchronization of the missing, stale, or refreshed work
  -> Provider or TMS adapter
  -> validate MF2, parameters, integrity, provenance, and checkable constraints
  -> publish technically valid candidates through an authorized Store transaction
  -> separate governance: approve, reject, select, supersede, or revoke
  -> every Store transaction publishes a new immutable snapshot
```

A development tool may offer synchronization as an explicit, opt-in convenience, but it keeps the same validation rules and independent governance authority checks. Normal development, test, and build workflows never invoke Provider or TMS services or perform governance mutations unexpectedly.

Synchronization derives Provider work only from the planned requirements and one pinned base snapshot. It does not choose message locale fallback, widen the reachable application graph, or create target-specific wording for the same Intent revision and requested locale. A requirement whose requested locale is the source locale creates no Provider work. A stale plan never triggers synchronization implicitly. Synchronization keeps seeking direct localization even when policy allows a fallback, and direct-required demand remains a blocking build requirement.

Technically valid candidates may be stored before human approval so that review can be asynchronous. Validation cannot approve or select its own result. Storing makes a candidate visible, evidence makes it selectable, and a separate governance decision selects it. Automatic policy may perform several of these steps together only when its actor independently holds each required authority. A later review, override, supersession, or revocation produces a new immutable snapshot.

### Deterministic build, link, and export area

The normal application build owns:

- the inventory of source and dependencies;
- running Producers or consuming their artifacts;
- reading the resolved project configuration and one pinned Translation Store snapshot;
- recomputing the localization requirements and checking that they are fresh;
- checking for stale, missing, incompatible, or unapproved definitions, and verifying source admission and selections;
- resolving message references and definitions, materializing message locale fallback, and computing reachability and placement;
- MF2 export validation and authoritative target-capability admission;
- orchestrating source lowering to checked target-specific references, and generating target code, locale data, runtime metadata, loaders, and bindings; and
- handing complete target outputs to Release Assembly and registering the resulting Release with the host build system.

Normal build Findings are scoped to the current source and library graph, the targets being built, their localization requirements, the pinned Store snapshot, the selected or fallback definitions, and the reachable delivery units. Missing direct localization remains a coverage-debt Finding when policy permits an approved fallback. Retired Intents, unselected historical candidates, and artifacts that apply only to another project, scope, target, or delivery path do not become build Findings merely because they remain in the immutable Store; explicit inspection and audit report them separately.

One Locale Compiler transaction builds the targets that are released together and produces one set of localization requirements, one link result, and one Release for them. A host build may run several independent transactions, but Intlify gives them no shared atomic Release boundary. Synchronization may combine compatible requirements from the same project and Store to avoid duplicate Provider work, while keeping the target and delivery applicability of each requirement.

The build is deterministic for the same checked inputs, resolved configuration, tool versions, and artifact revisions. A missing or stale localization emits a diagnostic that points to the explicit synchronization workflow; it does not trigger hidden remote generation.

### Localization execution area

The logical Localization Execution Layer owns observable guarantees rather than one mandatory runtime mechanism:

- exact use of content admitted by one compatible Release;
- requested-locale binding after application-owned or optional Intlify locale negotiation;
- use of the Linker-selected definition without production message locale fallback;
- declared MF2, parameter, locale-service, parts, and failure semantics;
- application-, request-, scene-, task-, or operation-scoped locale state;
- plain text or safe structured-parts output;
- bounded resource behavior; and
- no Provider/TMS connection and no localization-supply, governance, selection, or publication credential.

A runtime-backed physical path may perform artifact and ABI admission, delivery-unit loading, generated Message Handle lookup, prepared-message caching, MF2 evaluation, and typed runtime diagnostics after deployment. A target-native or ahead-of-time path may instead perform compatibility admission, capability checking, and handle-to-resource resolution during export or packaging, then execute generated code or platform resources without an Intlify Runtime component. Package composition may enforce release consistency where no active runtime admission step exists.

Browser applications bind locale to an application tree. Servers bind locale to a request or task. Mobile and native adapters bind locale to an application, scene, view tree, job, or explicit operation.

## Project Configuration

User-facing configuration may be JavaScript, TOML, YAML, framework configuration, workspace metadata, or another host-specific format. Before shared compilation begins, host tooling resolves it into one language-neutral project configuration. Shared compiler stages consume only that resolved configuration, never host configuration objects.

The resolved configuration identifies the project, its requested locales, the default source and requested locales, the targets and the locales each supports, and the policies for locale negotiation, message locale fallback, coverage, Provider routing, approval, glossary, delivery, trust, and resource limits, each by explicit revision. It never carries Provider credentials into a normal build or into production execution.

Each Message Intent has one source locale. The project default source locale applies only when authoring omits it, and a library keeps the source locale of each published Intent. The requested locale is a dimension of the localization requirements, coverage, definition selection, and output partitioning; it is not a rule of one artifact per locale. The Linker still records exactly one admitted definition for each required Intent revision × requested locale and chooses its definition locale through message locale fallback. The default requested locale belongs to locale negotiation and is independent of the default source locale.

Each target supports a subset of the project's requested locales and may override the default requested locale with one of the locales it supports. Excluding a locale from a target creates no missing-localization debt for that target. Targets that hydrate together, such as server rendering and the client's first render, must resolve the same effective locale and selected definition and produce the same logical text or parts; Release Assembly admits them together only when their locale services can guarantee that.

## Authoring Model

### Ordinary static UI

A supported producer may recognize simple UI text without requiring an Intlify API.

```js
const button = document.querySelector('#pay')

button.textContent = 'Pay now'
```

The source message remains readable in application code. The producer proves that the assignment targets a supported UI sink, creates or references a Message Intent, and lets a Host Lowering Backend lower the expression to a checked target-specific reference.

Conceptually:

```js
button.textContent = __intlify_message(messageHandles.payNow)
```

This generated runtime call is one possible Web lowering. Other targets may emit a compact Message Handle, a generated typed function, a native resource identifier, or direct ahead-of-time code. None of these generated forms is a proposed public authoring API.

Automatic recognition is intentionally bounded. A producer can support:

- static template or markup text;
- statically known localizable attributes;
- known framework text expressions;
- known DOM or native UI setters; and
- values whose origin it can safely and predictably follow.

If a known UI destination receives a value the producer cannot understand, the preferred behavior is a diagnostic with an explicit-authoring suggestion.

### Explicitly non-localizable source

Applications also contain intentionally literal UI: product names, protocol tokens, test fixtures, user-authored content, or values localized by another subsystem. A supported producer must offer a static, explicit way to mark such a source occurrence or UI destination as non-localizable.

The marker is semantic author input, not a content heuristic. The producer records it as inspectable source evidence, excludes the occurrence from Message Intent and localization-requirement generation, and lets editor, lint, and agent clients explain why it was excluded. Its host-language syntax is not fixed here, and this overview does not reserve an API name.

### UI context and disambiguation

Automatic authoring does not make identical source text one shared message. Two occurrences of `Open` are distinct Message Intents by default, even if translation memory or a Provider can reuse one as a suggestion. Identity is never merged solely from matching text or inferred context.

Producer context has three layers:

1. **Source evidence** — file, span, syntax node, component, and producer information used for diagnostics and navigation.
2. **Derived UI usage** — a bounded classification such as button label, heading, accessibility label, placeholder, notification, or headless output, plus the applicable element role, attribute, component, and nearby static text.
3. **Explicit semantic context** — source-authored information such as developer note, audience, tone, subject, character limit, terminology domain, or accessibility purpose.

Source evidence such as a file path or span does not by itself change the Intent revision. Derived usage that changes the communication purpose, explicit semantic context, and localization constraints do change the revision. A coding agent may propose structured context, but that proposal becomes authoritative only after it is represented explicitly in source and recompiled.

### Explicit programmable messages

Interpolation, selectors, advanced MF2, non-UI output, reuse, or an ambiguous host-language location requires explicit semantics.

Conceptual JavaScript examples are:

```js
intent('Hello {$name}!', { name })
```

```js
const inboxMessage = mf2`
  .input {$count :number}
  .match $count
  one {{You have one message}}
  * {{You have {$count} messages}}
`
```

`intent()` already establishes a localizable context, so requiring `intent(mf2\`...\`)`for the same message would be redundant. A standalone`mf2` tagged template remains useful for reusable, headless, multiline, or advanced messages.

The exact API and multiline-whitespace behavior remain open. Both forms must use the same MF2 parser, semantic checks, parameter model, source mapping, and tooling.

Other languages may use macros, compiler plugins, annotations, compiler-recognized declarations, or generated typed functions instead of JavaScript-shaped APIs.

### Static and bounded selection instead of dynamic source

This is supported conceptually:

```js
const current = pending ? messages.loading : messages.done
```

Both messages are statically declared; runtime chooses between checked handles. A finite selection expressed through an array, map, enum, switch, or equivalent host-language construct is also admissible when a producer can enumerate every possible Message Intent. Requirement planning conservatively includes all members that remain reachable for the selected build and targets.

This is not a source-first compiler input:

```js
intent(createMessageAtRuntime())
```

An arbitrary dynamic source prevents extraction, translation coverage, parameter validation, AOT generation, and editor reasoning. If a producer cannot prove a finite identity set, it reports a compile-time Finding and requires either static declarations or an explicit bounded-reference declaration defined by the source-authoring specification. It never silently invokes runtime translation.

## End-to-End Workflows

### Source-first synchronization

```text
application and library source
  -> host-specific producers
  -> Message Intents and references
  -> compiler-derived source-locale messages
  + resolved project configuration
  -> localization requirements for every reachable Intent revision × requested locale
pinned base Translation Store snapshot
  -> evaluate which requirements are satisfied
  -> derive the Provider work: missing, stale, or refreshed, never the source locale
  -> explicit synchronization through Provider or TMS adapters
  -> validate MF2, parameters, and integrity
  -> store technically valid candidates, before approval when policy permits
  -> new immutable Store snapshot

Store snapshot + authorized reviewer or policy actor
  -> separate governance: review or deterministic policy
  -> approval, rejection, selection, supersession, or revocation evidence
  -> new immutable Store snapshot
```

The localization requirements are independent of the Store and keep every reachable Intent revision × requested locale, including those met by the source message. Synchronization compares them with one pinned base snapshot and asks Providers only for missing, changed, stale, explicitly refreshed, or policy-invalid direct demand.

A technically valid candidate may be stored before approval. It becomes selectable only when the pinned governance rules find the required evidence, and selected only through an explicit selection. Demand that may fall back remains visible coverage debt until a direct candidate is selected.

Localized candidates supplied by a library do not form a second authority. An explicit import or synchronization validates them under application trust policy and stores them in the application's Translation Store, and governance supplies any approval and selection. Source messages of a library compose directly under the application's source trust and admission rules.

### Normal application build

```text
source, reference, and source-locale artifacts
  + admitted library artifacts
  + resolved project configuration
  + pinned Translation Store snapshot
  -> recompute and verify the localization requirements
  -> verify source admission or the selection for every chosen definition
  -> final reference, message locale fallback, reachability, and delivery linking
  -> MF2 export preparation
  -> host lowering and authoritative target-capability admission
  -> generated application bindings and target outputs
  -> Release Assembly
  -> one immutable Release
```

The build does not contact a Provider or TMS. It either produces a complete compatible artifact set or fails without publishing a valid-looking partial release.

### Production localization execution

```text
generated bindings or target-native references
  + one deployment-selected Release whose execution compatibility has been admitted
  -> application preference resolution
  -> optional Locale Negotiator or directly selected supported locale
  -> application-, request-, or operation-scoped localization context
  -> resolution of the Release's artifact references for the required delivery units
  -> runtime Message Handle or ahead-of-time native-resource resolution
  -> already selected message
  -> conforming Localization Execution Layer
  -> string or structured parts
```

Target execution does not rediscover source, synchronize translations, repeat message locale fallback, or invent missing requested-locale messages. An Intlify MF2 Runtime Core is one conforming physical path, not a mandatory binary component on every target.

## Compiler Pipeline Interpretation

The Locale Compiler is the whole static pipeline, not a box named “Intent Compiler.”

The closest programming-language analogy is:

| Compiler phase | Intlify responsibility |
| --- | --- |
| Host-language frontend | Recognize UI sinks, templates, explicit markers, macros, and application references |
| Parsing and semantic analysis | Parse MF2; derive parameters and selectors; validate Message Intents, localized messages, policies, and source evidence |
| Program analysis | Build localization requirements; resolve identity, scope, locales, coverage, and stale revisions |
| Linking | Resolve references, message locale fallback selections, reachability, delivery units, and final bundle plans |
| Optimization | Prune unreachable messages, split locales and delivery units, reuse approved artifacts, and prepare target representations |
| Code generation | Ask Host Lowering Backends to lower host expressions; emit handles, bindings, manifests, locale data, ESM, and native resources |

The static Locale Compiler ends when Release Assembly produces one immutable Release and its complete target outputs. Release publication, deployment activation, execution admission, and production localization execution are downstream consumers of that assembled release, even when an ahead-of-time exporter has discharged most execution responsibilities during compilation.

Localization Provider execution is not lexical or semantic compilation. It is an explicit supply workflow that produces technically valid candidates and governance inputs consumed by deterministic compiler transactions.

## Artifact and Identity Model

Producers, the compiler, synchronization, governance, the build, and the exporters exchange versioned artifacts: Message Intents and references, compiler-derived source messages, library packages, localization requirements, candidates, governance evidence, Store snapshots, link results, generated handles and references, locale data, runtime metadata, and Releases. Their exact forms are the implementation's. Every shared artifact and its specification is:

- explicitly versioned;
- language-neutral where shared;
- deterministic in canonical encoding and ordering;
- bounded and fail-complete on admission;
- admitted only through declared specification and capability compatibility, without silent downgrade;
- linked to the exact source, Intent, policy, Provider, and approval revisions it depends on; and
- testable through conformance fixtures for producers, Stores, linkers, exporters, and runtimes.

### Source-locale lifecycle

The Message Intent is the source of truth for its source-locale message. The compiler derives the source-locale message of each Intent revision deterministically. It is never translated through a Provider or maintained by hand in the Translation Store. It is regenerated from source and takes part in the same checked fallback and release path as localized messages, without pretending to come from a Provider.

Project policy may treat authenticated source and code review as the default source approval, or it may require a separate wording review, recorded as approval evidence for the exact source message. A source change creates a new message identity, and earlier approval no longer applies. A source message is never the subject of a governance selection: for one Intent revision and its source locale its content is exact, and the Linker chooses it once source admission is verified.

### Intent identity and revision

Intent identity is opaque, persistent identity for history and references; an Intent revision identifies localization-relevant semantics. Source text, parameter or selector specifications, semantic UI usage, explicit context, and localization constraints affect revision, while source location and formatting do not. Policy, glossary, Provider, target, and locale-service revisions remain separate dependency inputs.

Compiler-managed identity metadata preserves IDs across ordinary edits and unambiguous moves without becoming a translation catalog. Ambiguous copy, split, merge, or identity conflict requires explicit reconciliation rather than silent history reuse. Persistent Intent identity remains separate from the compact, release-bound Message Handle generated for a target.

When an Intent disappears from the composed project graph, future localization requirements, link results, and target outputs omit it once no reachable reference remains. Immutable Store and Release history is retained for audit and rollback. Identity metadata records the Intent as retired or tombstoned so a later unrelated message cannot silently reuse the ID; an intentional restoration, split, merge, or reassignment requires explicit and unambiguous reconciliation.

### Dependency and stale-state model

Generated artifacts retain typed dependency identities and digests so source, semantic, policy, approval, reachability, target, and runtime changes invalidate only affected work. Invalidation never deletes immutable history or calls a Provider; it makes an old artifact or evidence item ineligible until the applicable explicit workflow supplies a replacement.

## Localization Provider and TMS Integration

Intlify does not replace every TMS or localization service. It provides a checked interoperability layer around them.

### Provider-neutral candidate acquisition

Candidate sources may include:

- AI localization;
- managed machine translation;
- an existing TMS;
- human-authored translations;
- deterministic rules or terminology templates; and
- previously approved local or remote artifacts.

Projects may select different Providers by locale, message surface, semantic context, risk, or policy. Provider routing does not create different target-specific wording for the same Intent revision and requested locale; a target-specific communication requirement is authored as a distinct Message Intent. AI is optional and is never implied by the name “Locale Compiler.”

### Translation Store topologies

The logical Translation Store may be implemented as:

1. local generated artifacts checked into or cached beside the project;
2. a local materialized snapshot pulled from a TMS;
3. a remote artifact store with an integrity-pinned local build input;
4. a TMS as system of record plus an Intlify validation/provenance layer; or
5. a hybrid with sparse human overrides over generated or machine-provided candidates.

The build must consume a stable, complete snapshot. It must not rely on eventually consistent remote reads during code generation.

### Atomic Store publication

Each authorized synchronization or governance transaction publishes one immutable Translation Store snapshot atomically. A failed publication leaves the previously visible snapshot unchanged, and a build pins one exact snapshot rather than following a changing view. Local, remote, and TMS-backed Stores may use different protocols as long as readers never observe a partial snapshot or a silent last-write-wins result.

A snapshot may contain unapproved candidates and several historical or competing candidates for the same Intent revision and definition locale. They are kept for inspection and review but are not used until the required evidence exists, and at most one of them is selected for an Intent revision and definition locale within one governance scope.

### Human review

Human-authored translations use the same candidate and validation path as every other source of translations. Review outcomes, approvals and rejections, are separate immutable evidence bound to exact content and scope; they never change the message itself. An authorized reviewer can approve content and, when separately authorized, change the selection. A later policy change can make earlier review evidence stale without pretending that the message or its Intent changed.

Revocation is also new immutable evidence. In the next Store snapshot the affected candidate or evidence is no longer eligible, and any selection that depends on it is invalid. Old evidence, decisions, and snapshots remain for audit. A revocation known before a publication blocks it; a revocation after a publication is traced to the publications it affects.

### Authority and permissions

Candidate supply, deterministic validation, approval or rejection, candidate selection, Store publication, Release Assembly, Release publication, deployment activation, execution admission, and deployment withdrawal or rollback are separate powers. A Provider cannot approve or select merely by supplying a candidate, and an AI agent acts only with the permissions of its authenticated automation identity. Policy may allow low-risk automatic approval and selection and require a distinct human reviewer for high-risk content. Release publication makes immutable artifacts visible in a configured repository; activation, withdrawal, rollback, and garbage collection remain powers of the host deployment system.

Intlify consumes actor identity and authorization from the surrounding development, CI, TMS, or organizational system rather than becoming an identity provider. Store adapters enforce approval, selection, revocation, and publication authority; builds verify applicable evidence and decisions; and the production Localization Execution Layer receives neither credentials nor governance power.

## Release Assembly and Deployment

Each target exporter produces a complete, capability-admitted output set for one target. The build then assembles one immutable Release over its pinned inputs: the project configuration, the Store snapshot, the source messages, the selected definitions, the generated bindings, the target outputs, and the specifications they depend on. Targets whose outputs must stay consistent with each other, such as server and client output that hydrate together, are assembled into one Release; independently built applications may use separate Releases.

The Release lifecycle has distinct operations with distinct owners:

- **assembly**: the build creates the immutable Release;
- **publication**: an authorized publisher makes the complete Release visible in a configured repository, together with an immutable record of what was published and which revocations were checked;
- **deployment activation**: the host deployment system verifies the publication and activates the Release;
- **execution admission**: the runtime, or an ahead-of-time packaging step, verifies compatibility and integrity before execution; and
- **withdrawal, rollback, and garbage collection**: the host deployment system deactivates, replaces, and eventually removes Releases.

Store publication and Release publication are each atomic within their own repository: readers observe either the complete previous state or the complete new one. Intlify does not require a distributed transaction across the Store, the build, artifact upload, Release publication, revocation, and deployment. A failure in a later step never rolls back or changes an already published Store snapshot.

Handles, native references, manifests, and locale data from different Releases are never combined; runtime admission or checked package composition prevents it. Intlify does not own a project's CDN, application store, artifact repository, or deployment orchestrator. It provides publication integrations, immutable artifact naming, integrity data, compatibility admission, and the Release needed for a consistent rollout.

A localization-only Release is possible when a target's generated code is unchanged: the build recomputes planning, linking, and admission for the changed locale data and assembles a new immutable Release. It never overwrites locale data inside an existing Release. Revocation is handled by publishing new evidence and a replacement Release, or by a withdrawal owned by the deployment system; offline or packaged clients cannot be revoked without an update.

## Developer, Editor, and AI-Agent Tooling

The toolchain exposes structured facts instead of forcing every client to scrape diagnostics or understand every host grammar.

Potential shared capabilities include:

- MF2 completion and syntax diagnostics;
- parameter, selector, function, and markup information;
- missing and unexpected argument diagnostics;
- definition, reference, rename, and source mapping;
- Intent identity and stale-localization explanation;
- coverage, message locale fallback, reachability, and delivery findings;
- Provider sync previews and approval status;
- target capability explanations;
- deterministic suggested edits; and
- machine-readable project and artifact inspection.

The same core queries can be adapted to:

- CLI text and JSON output;
- an LSP server;
- editor-native extensions;
- build-plugin diagnostics;
- CI reports;
- TMS review interfaces; and
- AI coding-agent tools.

Public names should communicate semantics clearly to both developers and coding agents. That consideration supports an explicit name such as `intent`, but naming alone is not a substitute for structured interfaces, specifications, and documentation.

### Development workflow

Normal development remains remote-side-effect free. The Linker derives development-mode link results and development findings from the current source and pinned Store snapshot:

- an admitted source locale renders from the compiler-derived source-locale artifact;
- when explicit source approval is required but still missing, the normal development preview may render that exact source artifact under a clearly marked development-only admission while emitting a typed unapproved-source Finding;
- a valid approved target artifact renders normally;
- missing, stale, or unapproved requested-locale data renders a Linker-selected approved fallback definition or source artifact and emits a typed development diagnostic;
- a UI adapter may highlight the affected surface and link it to source, status, and the applicable synchronization action; and
- headless, SSR, CLI, notification, and email paths expose the same status through terminal, editor, or structured diagnostics.

Development does not call a Provider. An explicit, opt-in development command may run synchronization through a trusted development server, keeping credentials out of browser code and applying the same validation policy. It may also orchestrate automatic governance only when its authenticated actor holds the separate approval, selection, and Store publication powers required by policy. Development-only source admission never creates Release-assembled or publication-admitted content. A strict development mode uses production source-approval, coverage, and freshness rules: Release Assembly fails closed when required source approval is absent, and publication admission fails if its independent verification finds that evidence invalid.

Stale requested-locale text is not presented as current by default. Tooling may offer an explicitly labeled stale-candidate preview without changing production message-locale-fallback semantics.

### Incremental and explainable processing

Parser, producer, planning, synchronization, validation, linking, and export caches use complete typed dependency digests. Editing one Intent invalidates only that Intent's affected locale requirements and dependent delivery units. Adding a locale creates only the newly required Intent × locale work. A Provider revision does not invalidate an already approved artifact unless policy explicitly requires regeneration or review.

An inspect or explain query reports the dependency path responsible for work, for example source semantic change → new Intent revision → stale Japanese approval → affected checkout delivery unit. Cache presence, concurrency, and execution order cannot change the selected artifacts or findings.

## Portable Parameter, Value, and Function Model

Host types are not the cross-platform semantic model. Generated bindings lower host-language values into a versioned, language-neutral model of message values and parameter specifications before MF2 evaluation. The portable model is closed and explicit enough to preserve numeric, temporal, selector, missing-value, and function behavior across languages without relying on implicit host coercion.

Functions have versioned identities, checked inputs and options, declared locale-service requirements, and defined failure classifications. Localized MF2 can select only admitted functions and never supplies implementation code. Platform-specific values or functions are explicit target capabilities; a message that depends on one is not portable to an incompatible target.

## Localization Execution Model Summary

The Localization Execution Layer is downstream of all localization authority. Its guarantees may be discharged partly before deployment rather than by one mandatory runtime component.

```text
build/production-execution boundary
  -> one deployment-selected Release whose execution compatibility has been admitted
  -> immutable target artifacts
  -> application-selected locale or optional locale negotiation
  -> conforming Localization Execution Layer
     -> runtime-backed handle lookup and MF2 evaluation
        or
     -> ahead-of-time native-resource reference and platform execution
  -> text or structured parts
```

Required invariants are:

- no production Provider, TMS, model, prompt, or localization-supply/governance credential connection;
- no process-global mutable current locale;
- locale negotiation is separate from message locale fallback and single-message evaluation;
- browser localization is application-scoped;
- server localization is request- or task-scoped;
- linker-materialized message locale fallback is authoritative;
- translated markup remains inert until an allowlisted adapter projects it;
- missing or incompatible deployed data is an explicit artifact/integration failure;
- runtime-backed paths may share immutable artifacts and compatible prepared messages, load asynchronously, and format synchronously after readiness; and
- ahead-of-time paths may satisfy compatibility, reference resolution, and release consistency through exporter and package admission without shipping an Intlify Runtime.

The application, framework, HTTP layer, or platform obtains user or request locale preferences. It may select a supported requested locale directly or pass those preferences to optional Intlify locale negotiation. Negotiation chooses one requested locale before formatting; it is independent of the source locale, the Linker-selected definition locale, and message locale fallback policy.

The locale is passed, never looked up. The code that creates a Localizer for a scope, such as an application's entry point, a framework integration, or a server's request handler, is the only code that hands it on. Nothing reads a current locale from a global or module-level variable. When modules that use localized messages import one another, the build arranges for each of them to use the Localizer of the scope that uses it, so two Localizers in one process never share locale state. A framework integration wraps this entry with its own mechanism, such as dependency injection, a component context, or a server request, without changing what generated code may assume.

A Release maps each requested locale, target, and delivery unit to the exact artifacts it needs. Once a locale is selected, generated bindings and Message Handles identify the required delivery units, and execution loads or reuses only their artifacts. One requested locale may therefore use several feature, route, shared, or fallback artifacts; execution is not defined as loading one monolithic locale artifact. Ahead-of-time paths encode the same bindings into generated code, native resource identifiers, data sections, or package metadata. In either path, each selected definition keeps its definition locale for language-sensitive evaluation, and production execution never searches another locale's definition.

A target-native path may replace the physical engine only when its exporter, adapter, capabilities, and conformance evidence preserve the same logical responsibilities.

## Language and Target Strategy

| Family | Candidate authoring and producer surface | Candidate target output | Execution ownership |
| --- | --- | --- | --- |
| Browser JS/TS | Known DOM/UI sinks, `intent()`, `mf2`, generated handles | ESM, locale data, manifest, source lowering | Application-scoped Localizer and Web adapter |
| Vue and Web frameworks | Template extraction, compiler plugin, explicit script authoring | Client and SSR modules, generated render bindings | Framework context over a client or request Localizer |
| SSR and server | Producer-generated handles and explicit headless formatting | Server modules and immutable locale artifacts | Request- or task-scoped Localizer |
| iOS | Swift macro or compiler plugin, SwiftUI/UIKit sink analysis | Portable locale data, `.xcstrings`, generated Swift bindings | Application, scene, or view-tree adapter |
| Android | Kotlin/Java plugin, Compose and Views/XML analysis | Portable locale data, `strings.xml`, generated Kotlin/Java bindings | Application, activity, composition, or task adapter |
| Rust and native | Macros, build integration, object or final-binary evidence | Baked Rust, portable locale data, native data, C ABI bindings | Explicit Localizer or application adapter |
| C/C++, Go, .NET, JVM services | Language- or compiler-specific producers | Generated bindings, native artifacts, portable locale data | Conforming binding or target-native execution |

Every target provides the same logical Intlify semantics and conformance rules for MF2 declarations and structural evaluation, parameter validation, MF2 fallback values, markup safety and parts ordering, bidi isolation, failure classification, the meaning of diagnostics and evidence, resource limits, handle and artifact compatibility, and the output model. Definition selection, parameter validation, result shapes, failure classifications, safety and bidi requirements, and compatibility admission are the same on every conforming target. The physical code and platform services need not be identical.

For example, Node.js may call the Rust reference implementation through N-API, a browser may use WASM or a conforming JavaScript implementation, and a mobile or native target may use a C ABI or locale services such as Foundation, ICU4J, ICU4X, or ICU. Platform-native resource formats may also be generated when they can represent the required behavior without changing its meaning.

Locale-dependent number, date, time, plural, and similar operations run through declared locale services. A target declares which services it uses, the functions and capabilities they provide, and how reproducible their output is:

- **pinned** locale services fix the exact implementation and the locale and time-zone data, and produce the same selection, parts, results, and diagnostics for the same complete input; and
- **platform-managed** locale services fix only a platform family, a compatible range, the required capabilities, and a declared range of variation. They still preserve definition selection, parameter validation, MF2 structure, result shapes, failure classification, safety, and compatibility admission; only number, date, time, and plural results, and the text that depends on them, may vary within the declared range.

A project that requires exact output across targets chooses compatible pinned services. Targets that hydrate together normally use compatible pinned services; platform-managed services are admissible there only when evidence guarantees the same effective locale, MF2 variant, and initial text or parts on both sides. Otherwise they are limited to output that is not hydrated or is produced after hydration.

If a target runtime or native resource format cannot preserve a required Intlify or MF2 feature, the target exporter selects a compatible representation or reports the unsupported feature instead of silently changing the result. Each physical implementation passes the applicable conformance tests and reports its capabilities.

### Direction

The product grows outward from the Web. JavaScript and TypeScript applications in the browser come first. Vue templates, server rendering, and editor and agent integration follow. Production synchronization with real Translation Management Systems comes next, then mobile targets, and then native and system-language targets together with library composition. This is a direction, not a schedule: which step comes next is decided when it becomes the most important product assumption to test.

## Library and Final-Application Composition

A library cannot know the final application's requested locales, Provider routing, message locale fallback, approval policy, targets, or delivery topology. A source-first library therefore publishes versioned, language-neutral package metadata: its package identity, Message Intents, source-locale messages, references, exported message entry points, and declared semantic or capability needs. It may include localized candidates, but it does not publish localization requirements or precompute the final application's link result.

The final application composes direct and transitive library Intents and references with its own, computes final reachability, and then derives the authoritative localization requirements for the targets it builds. The library owns its source message semantics; the application owns requested locales, message locale fallback, coverage, Provider routing, trust, final reachability, and release approval. Application policy decides whether the provenance and approval of a library-supplied candidate are admissible, and whether package provenance or a signature is enough to admit a library's source messages.

Localized candidates from a library are supply, not an additional Store. They become authoritative for a build only after an explicit import or synchronization validates them, applies application trust and governance, and publishes them into the application's pinned Store snapshot. A deterministic build never searches a package and the Translation Store as competing localization authorities.

Package and Intent identity prevent collisions when several versions of a library coexist, and each library Intent keeps its own source locale. The final application admits supported specification versions and never silently rewrites incompatible semantics. The initial final-application compilation closes over a build-known, static application and library graph; admitting modules unknown at build time is a separate, later decision.

## Operations Kept Apart

Intlify is used through several operations: formatting and checking messages, explicit synchronization, governance, the deterministic build and development, Release publication, deployment activation, inspection and audit, editor and agent queries, and localized execution. Their names, commands, and packages are not fixed here.

What is fixed is the separation among explicit synchronization, governance, deterministic build, Release publication, deployment activation, and production localization execution. Each holds only its own powers. One trusted tool may orchestrate several operations only when its actor independently holds every required power.

## Security, Trust, and Reproducibility

Intlify uses bounded trust and least authority. Trust is never inferred merely because data came from source control, a package, a configured Provider, a TMS, an AI agent, or a previously successful build. The resolved project configuration pins the applicable trust roots, actor and adapter identities, policy revisions, allowed provenance, signatures or integrity requirements, and resource limits. Trust delegation is explicit and cannot silently expand across package, project, Store, target, Release, or deployment boundaries.

Each operation and integration admits only the inputs and powers it needs. Producers can describe source but cannot approve localization; Providers can supply candidates but cannot select them; reviewers cannot publish unless separately authorized; builds can verify decisions but cannot invent them; Runtimes can execution-admit and execute one deployment-selected Release but cannot synchronize, approve, or deploy.

Credential boundaries are purpose-specific. Synchronization holds only the Provider/TMS access needed for candidate acquisition; Governance holds review, approval, selection, or revocation authority; Release publication holds repository publication and signing authority; deployment activation and artifact delivery use host deployment, repository, CDN, or application credentials. Compiler and Release Assembly transactions consume pinned inputs and verification material without Provider/TMS or governance-mutation credentials. A target execution integration may use application-owned delivery access to fetch exact Release artifacts, but that access grants no candidate-generation, approval, selection, or publication authority.

- Treat source comments, external documents, TMS content, Provider output, and imported localization data as untrusted data.
- Never forward credentials, production requests, secrets, or unrelated user-generated content into Provider requests implicitly.
- AI prompts and responses are candidate-generation inputs, not executable compiler instructions.
- Parse and validate all returned MF2 with the shared implementation.
- Check declared parameters, selectors, functions, markup, and policy before Store publication; derive required capabilities for preflight and perform authoritative target-capability admission before target or Release publication.
- Bind provenance, approval, selection, and revocation to the exact revisions and the exact content or candidate they cover, as independently identified evidence, rather than treating one identity as every kind of identity.
- Keep localized-message payloads logically separate from validation, approval, and revocation evidence.
- Canonicalize artifact field ordering, message ordering, locale ordering, and digest inputs.
- Pin Provider configuration and revision when reproducibility requires it; do not regenerate approved output implicitly.
- Make translated markup inert and allowlist its projection at the target adapter.
- Reject incompatible, oversized, incomplete, or integrity-invalid artifact sets fail-completely.
- Publish Store snapshots atomically, and publish each Release together with its publication record atomically within its repository; reject concurrent publication conflicts rather than silently overwriting them, and do not treat Release publication as deployment activation.
- Give source authors, synchronization operators, Providers, reviewers, publishers, builders, deployers, and runtimes only their required powers.
- Keep Provider/TMS networks, localization-supply and governance credentials, Provider SDKs, and model clients outside production execution artifacts; host artifact-delivery access remains separate and least-authority.

## Failure and Diagnostic Model

Intlify makes localization failures early and actionable.

| Situation | Required behavior |
| --- | --- |
| Known UI sink with an unanalyzable value | Compile diagnostic with an explicit-authoring suggestion |
| Dynamic message identity outside a provable finite set | Compile Finding that asks for static declarations or an explicit bounded reference; no hidden runtime translation |
| Message definition unreachable from the application or a library export | Prune it; an optional lint may report unused authoring, but unreachability alone blocks nothing |
| Reachable reference with no resolvable message definition | Blocking build Finding with the reference and its dependency cause |
| Invalid source or translated MF2 | Parser or semantic Finding with mapped source or artifact evidence |
| Missing or unexpected parameter | Compile or export diagnostic where provable; a typed runtime failure only for unchecked external calls |
| Missing direct translation | Blocking build Finding when direct translation is required; otherwise an approved fallback with an explicit coverage-debt Finding |
| Missing requested-locale definition with configured message locale fallback | The Linker materializes the selected definition and keeps its definition locale |
| Missing, stale, unapproved, or revoked selection | Build diagnostic that names the candidate, the decision, and the synchronization or review action |
| Required source approval missing | Development may preview the exact source message under a clearly marked development-only admission with a Finding; strict development and Release Assembly fail |
| Store or Release publication conflict, or an incomplete transaction | Keep the previous state visible and require retry, replanning, or an explicit merge |
| Unsupported target feature | Export capability error before any partial output is published |
| Outputs that hydrate together cannot guarantee the same initial result | Release Assembly error that names the incompatible target, locale, or capability |
| Mixed-release handle, reference, manifest, or locale data | Execution or package admission failure; Releases are never combined |
| Missing deployed handle or incompatible artifact | Target integration failure; no Provider call and no invented fallback |

Diagnostics explain not only what failed but which producer, Intent revision, locale requirement, candidate, policy or governance decision, dependency, fallback decision, target capability, snapshot, or Release caused it.

Every problem knowable from the current source and library graph, the localization requirements, the pinned Store snapshot, the selected definitions, the selected targets, and the generated outputs blocks or is reported before Release Assembly completes, according to its configured severity. Store history outside that scope is available to explicit inspection and audit instead of becoming build noise. Problems that appear only later, such as a newer revocation, missing publication evidence, deployment corruption, mixed Release data, unavailable external artifacts, or unchecked external calls, fail or are reported at the earliest point where they can be detected. They never trigger hidden Provider access, implicit fallback, or silent semantic downgrade.
