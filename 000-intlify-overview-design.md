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

## Product Statement

> **Localization, Compiled.**
>
> **The Source-First Localization Compiler**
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
  -> validated ReleaseSnapshot
  -> release-bound, locale-scoped target execution with reproducibility defined by the selected Locale Service Profile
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

The toolchain resolves user-facing configuration into one language-neutral project profile and turns reachable requirements and admitted source-locale or localized message definitions into target-specific application code and immutable Store and Release snapshots. Host-language values are lowered through a shared parameter and value specification before a conforming localization execution layer evaluates the selected message.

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
- Publish each Translation Store snapshot atomically, and stage exact Release artifacts before exposing their manifest and `ReleasePublicationRecord` atomically within the configured Release repository, so builds and target execution never observe partial or mixed revisions.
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

## Product Design Principles

### Source-first is the authoring source of truth

Application-owned UI and messages are authored in application source, either as ordinary UI text on a recognized surface or through an explicit source declaration. The Translation Store, Locale Capsules, and target-native resources are managed outputs or integration artifacts, not developer-maintained authoring inputs.

### Automatic where provable, explicit where meaningful

A producer may automatically recognize compiler-owned or reliably known UI surfaces such as template text, static HTML text nodes, supported localizable attributes, or known DOM UI sinks.

When the producer cannot safely prove that a value is localizable or cannot follow its data flow, it reports a diagnostic. It does not silently translate every string or silently leave a known UI destination untranslated. Explicit `intent()`-like or `mf2`-like authoring makes the semantics unambiguous.

A known UI surface may also contain deliberately locale-neutral text such as a product name, command, protocol identifier, model number, source-code sample, or symbol. A host producer therefore supports an explicit, statically discoverable non-localizable marker. It never infers exclusion from spelling or content. Tooling retains the source evidence and exclusion reason so inspect, editor, and agent clients can explain why no Message Intent was created.

### Static messages, dynamic values

Message source remains statically discoverable. Runtime variation is expressed through typed parameters, MF2 declarations and selectors, or dynamic selection among statically declared messages.

An arbitrary runtime-generated source message is not sent to a translation service as a hidden fallback.

### MF2 is the message language

Intlify owns discovery, host-language integration, synchronization, validation orchestration, linking, target generation, and runtime integration. MF2 owns message syntax and message semantics.

The `ox-mf2` parser and semantic foundations are shared across compiler, formatter, linter, editor, agent, export, and runtime-preparation workflows.

### Synchronize explicitly; build and execute from admitted artifacts

Localization synchronization is the explicit network and credential boundary for Providers and TMS systems. It starts from the application's finite localization requirements and one pinned Translation Store snapshot, asks Providers only for the requirements that are missing, stale, or explicitly refreshed and whose requested locale differs from the source locale, validates what they return, and publishes technically valid candidates through an authorized Store transaction. Localization governance is a separate authority boundary: it approves, rejects, selects, supersedes, or revokes through its own authorized Store transaction.

Release publication, deployment activation, and the delivery of target artifacts are networked too, but they use separate repositories, credentials, and least-authority integrations. A normal application build pins one immutable Store snapshot and verifies the evidence and decisions it needs without live Provider or TMS access and without governance authority. Production localization execution receives only the outputs of one immutable Release. It may fetch them through application-owned delivery infrastructure, but it never contacts a Provider or TMS while rendering.

The localization requirements record every reachable Intent revision for every requested locale, independently of the Store. Whether a requirement is satisfied, approved, or selected is decided only by comparing the requirements with one exact Store snapshot. Message locale fallback does not erase direct demand. A requirement whose requested locale is the source locale stays in the requirements and creates no Provider work, and coverage policy decides whether a missing direct definition blocks a Release or remains visible localization debt while an approved fallback is used.

### Providers propose; Intlify validates and policy approves

A Provider returns candidates. Being an AI model, a TMS, a machine-translation engine, or a human adapter gives it no authority to publish production artifacts.

Validation of MF2, parameters, and integrity decides whether a candidate is technically valid and can be stored. A stored candidate is identified both by its message content and by its complete immutable envelope, which binds that content to its Intent revision, definition locale, required capabilities, and provenance. Policy evaluation and approval are separate governance evidence that names the exact content or candidate and the scope it covers. Only a candidate with the evidence that the pinned project policy requires can be selected. Synchronization may check targets early, but the target exporter makes the final capability decision.

Validation produces evidence; policy defines which evidence is required; an authorized approval makes a candidate selectable. Linguistic, cultural, legal, and product judgment remains a human or organizational responsibility where policy requires it.

Eligibility does not choose among several selectable candidates. Governance records an immutable selection that binds one Intent revision and candidate definition locale to one exact candidate within one versioned governance scope. Automatic policy or an authorized reviewer may make that selection; a Provider and the application build may not. The build verifies the selection in its pinned Store snapshot and uses it.

### Language-neutral core, producer-specific authoring

Each host language and framework uses the authoring surface natural to it. Producers lower those surfaces into common artifacts defined by versioned specifications. The shared compiler does not need to understand OXC nodes, Vue template nodes, SwiftSyntax, Kotlin compiler trees, Rust macros, or C++ ASTs.

### Target-specific generation

The same checked localization graph can generate Browser ESM, SSR modules, Locale Capsules, iOS resources, Android resources, baked native data, generated bindings, manifests, and source maps.

Target-native export is allowed only when it can preserve the required MF2 semantics or report an explicit capability failure. Every target implements the same logical Localization Execution Layer, but it may use the Intlify MF2 Runtime Core, a conforming language implementation, native bindings, or a capability-checked platform resource engine as its physical implementation.

The logical layer specifies observable guarantees, not mandatory runtime machinery. A runtime-backed path may admit ABIs, load artifacts, resolve Message Handles, cache prepared messages, and evaluate MF2 dynamically. A target-native or ahead-of-time path may discharge compatibility admission, handle-to-resource resolution, and capability checks during export or packaging, then use generated code and platform resources without shipping an Intlify Runtime component.

### Internal identity is generated, not eliminated

Stable identity is still required for translation history, provenance, caching, review, linking, and runtime lookup. Intlify generates and versions that identity instead of requiring application developers to invent and maintain message keys.

A production `MessageIntentId` is opaque and independent of source text, file path, and occurrence order. Compiler-managed identity metadata, such as an `intent.lock`, preserves that association across edits and moves without becoming a translation catalog. An `IntentRevision` changes only when localization-relevant semantics change. Generated target code may lower the persistent identity to a compact, release-local Message Handle.

When an Intent disappears from the active application or library graph, future requirements and outputs no longer include it, but its identity is not silently reassigned. Compiler-managed identity metadata retains a retired or tombstoned association until explicit retention policy permits cleanup. Reintroduction inherits history only through unambiguous or explicit reconciliation.

### Immutable snapshots make publication explicit

Candidate acquisition, validation, approval, build, and deployment never change one live catalog in place. Store transactions publish complete immutable Translation Store snapshots. A Release is assembled as one immutable whole, and publishing it exposes it together with an immutable record of the publication. A failed synchronization, export, or publication leaves the previously visible Store or Release unchanged.

Storing a candidate, making it selectable, selecting it, assembling a Release, publishing it, activating a deployment, and admitting it for execution are distinct states. A source message derived by the compiler has no competing candidates: once source-admission policy is satisfied, the Linker selects it deterministically.

History is not rewritten. A later override, supersession, review decision, or revocation publishes new immutable evidence or snapshots. Revocation invalidates the affected selection in later snapshots and blocks new publication of the affected content; it does not alter historical snapshots, assembled Releases, publication records, or deployed Releases. Removing revoked content from production requires a replacement Release or a withdrawal by the deployment system. A historical Store snapshot stays reproducible.

### Versioned specifications admit compatibility explicitly

Every shared artifact declares its specification version, required capabilities, and integrity identity. Consumers admit only declared compatible versions and never infer unknown required semantics or silently downgrade them. Deterministic migration belongs to the toolchain, creates new immutable artifacts or snapshots, and preserves provenance; production execution admits only the versions fixed by its Release snapshot.

### One semantic foundation for people and agents

Editors and AI coding agents need more than source strings or TypeScript declarations. They should consume the same structured parser, semantic, artifact, finding, reference, and suggested-edit data as the compiler.

LSP is one editor adapter over those services, not the core semantic protocol.

### Bounded, artifact-driven execution

Message locale fallback, reachability, coverage, approval, selection, and target generation finish before target execution. The logical Localization Execution Layer preserves the deployment-selected Release whose execution compatibility has been admitted, selected definition, declared locale-service behavior, scoped locale state, safe output model, and failure semantics whether those guarantees are discharged statically, by a runtime, or by a conforming target-native engine.

No Provider, TMS, hidden message fallback, or process-global mutable locale is required. Exact locale-service output is reproducible under a pinned Locale Service Profile; a platform-managed profile permits only its explicitly declared locale-dependent variation.

Emitted localization data and execution components remain proportional to reachable messages, requested locales, delivery units, and required capabilities. Unused messages, locale data, functions, and runtime components are not shipped. Measurable budgets for artifact size, initialization, loading, formatting, and memory are set per target and checked by the implementation.

## Terminology

| Term | Meaning |
| --- | --- |
| **Intlify** | A composable, compiler-based localization toolchain with conforming execution integrations spanning authoring, synchronization, validation, linking, target generation, and localized execution. |
| **Locale Compiler** | The compiler-based toolchain that converts checked application localization requirements and their admitted source-locale or localized definitions into generated application bindings, requested-locale outputs, and an immutable Release Snapshot. It is a pipeline, not one parser-sized component. |
| **Authoring Surface** | Host-language or framework syntax through which a developer expresses localizable UI or message semantics. |
| **Intent Frontend / Producer** | Host-specific analyzer that recognizes authoring surfaces and emits language-neutral message and reference artifacts. |
| **Host Lowering Backend** | Host-specific transformer that applies a compiler-decided source-lowering plan to an AST, template, macro expansion, bytecode, or equivalent host representation and emits applicable source maps. It may share a package with a Producer while retaining a separate logical responsibility. |
| **Message Intent** | A statically discoverable communication requirement: source MF2, parameters, selectors, meaning or usage evidence, constraints, identity, and revision. |
| **MessageIntentId** | Compiler-managed opaque persistent identity independent of source text, file path, occurrence order, and release-local runtime identity. |
| **IntentRevision** | Exact revision of localization-relevant semantics such as source MF2, parameters, selectors, explicit context, usage, and constraints. |
| **Message Reference** | Evidence that application or library code may use a message in a scope and delivery unit. |
| **Library Manifest** | Versioned language-neutral package artifact containing package identity, source-first Intents, references, source definitions, exported entries, and declared needs for direct final-application graph composition. Optional localized candidates are supply inputs and require explicit application import and governance. |
| **Localization Project Profile** | Language-neutral, resolved project configuration consumed by shared compiler stages. It identifies the Selection Scope, project requested-locale set, Target Profiles, and one or more Deployment Compatibility Groups and references locale negotiation, message locale fallback, coverage, Provider-routing, approval, Glossary Set, delivery, trust, and resource-limit policies by explicit revision. |
| **Selection Scope** | Opaque, versioned governance namespace in which at most one Selection Decision is active for an Intent revision and definition locale. It is not a Target Profile, runtime platform, requested locale, or Deployment Compatibility Group, and no relationship to those dimensions may be inferred from its identifier. |
| **Glossary Set** | Versioned terminology constraints used as Provider context and, where machine-checkable, deterministic validation input. |
| **Delivery Unit** | Smallest route-, feature-, module-, or target-defined unit independently placed, loaded, and pruned by linking and target generation. |
| **Localization Requirement Plan** | Deterministic, Store-independent finite set of every reachable Intent revision × requested-locale requirement for one compiler transaction and one Deployment Compatibility Group, including target and delivery applicability, coverage mode, and its source-equal fulfillment path. It does not record current source admission or localized-artifact satisfaction and does not select the final definition locale; those are resolved against an exact Translation Store snapshot and applicable source evidence. A source-equal requirement remains in the plan and creates no Provider work even when separate source approval is required. |
| **Localization Provider** | Adapter that returns requested-locale candidates from AI, MT, TMS, rules, or human-authored sources. |
| **Localization Sync** | Explicit workflow that compares one or more compatible, group-scoped Requirement Plans from the same project and Selection Scope with one pinned base Store snapshot, derives finite missing, stale, or refreshed non-source-equal Provider work, obtains candidates through Providers or TMS systems, validates them, and stages technically valid artifacts for authorized Store publication. It may deduplicate equivalent demand without merging the plans or their Release authority, and may orchestrate automatic governance only when its actor independently holds each required power. |
| **Localization Governance** | Explicit workflow that reviews compiler-derived source artifacts and technically valid localized candidates and publishes immutable `ApprovalRecord`, `RejectionRecord`, `SelectionDecision`, supersession, or `RevocationRecord` evidence through an authorized Store transaction. It may be exposed through a CLI, API, CI policy actor, TMS review interface, or another authenticated integration. |
| **Source-Locale Message Artifact** | Compiler-derived source-locale message for an exact Intent revision. It is regenerated from application or library source rather than synchronized through a Provider, and has content and complete-artifact identities distinct from its source payload location. |
| **Localized Message Artifact** | Immutable localized MF2 candidate bound to one exact Intent revision and definition locale. It carries canonical message content, parameter specification, required capabilities, and a reference to immutable provenance evidence; its complete envelope has an `ArtifactDigest` distinct from its `ContentDigest`. Multiple candidate artifacts may exist for the same Intent revision and definition locale. |
| **Content Digest (`ContentDigest`)** | Identity of canonical message content used for change detection, comparison, and policy-controlled review reuse. It does not by itself identify the candidate's Intent, locale, capabilities, or provenance. |
| **Artifact Digest (`ArtifactDigest`)** | Identity of one complete immutable source or localized message-artifact envelope, binding its `ContentDigest`, Intent revision, definition locale, parameter and capability specifications, and applicable provenance-evidence reference. Store selection and Release binding name this identity. |
| **Governance Evidence** | Independently identified immutable approval, rejection, selection, supersession, or revocation evidence. Each item names its target identity, policy and actor scope, and applicable provenance conditions rather than relying on a bare content digest. |
| **Review Decision** | Conceptual umbrella for an authorized review outcome represented by an `ApprovalRecord` or `RejectionRecord`. It does not require one shared public artifact type. |
| **Approval Record** | Positive Governance Evidence that approves an exact source or localized artifact, or permits content-level review reuse within an explicit Intent, locale, policy, and provenance scope. Project policy decides which scope is admissible. |
| **Rejection Record** | Negative Governance Evidence that records why an exact source or localized artifact was rejected within an explicit policy and actor scope. It is immutable and does not mutate or delete the rejected payload. |
| **Revocation Record** | Governance Evidence that makes a named artifact or evidence item ineligible within an explicit scope without deleting its content or rewriting historical snapshots. |
| **Selection Decision** | Immutable Governance Evidence in one Store snapshot that binds a Selection Scope, Intent revision, and candidate definition locale to one exact selectable Localized Message Artifact `ArtifactDigest`. At most one decision is active for that triple in a snapshot. |
| **Translation Store** | Logical storage and query system for localized artifacts and decision evidence. It may be local, remote, TMS-backed, or hybrid. |
| **Translation Store Snapshot** | Atomically published immutable view of technically valid localized candidates, applicable evidence, and Selection Decisions. Evidence in the snapshot may also refer by `ArtifactDigest` to compiler-derived source artifacts stored outside the Translation Store. |
| **Stored / Selectable / Selected** | Message-artifact lifecycle: a localized candidate is present as a technically valid Store artifact; becomes eligible under pinned policy and approval evidence; and is named by `ArtifactDigest` in the active scoped Selection Decision. A compiler-derived source artifact bypasses `stored`, becomes selectable through source-admission policy, and is selected deterministically by the Linker rather than by a governance Selection Decision. |
| **Release-assembled / Publication-admitted / Deployment-activated / Execution-admitted** | Release lifecycle: Release Assembly creates an immutable `ReleaseSnapshot`; it becomes publication-admitted for one destination and exact revocation view when an authorized transaction creates a `ReleasePublicationRecord`; the host deployment system activates a compatible Release reference; and compatibility and integrity are admitted before execution, either dynamically at runtime load or statically during ahead-of-time export, packaging, or application admission. |
| **Message Linker** | Language-neutral tool that resolves references, message locale fallback, coverage, reachability, and delivery placement before export. |
| **Message Bundle Plan** | Deterministic Linker output for one compiler transaction and Deployment Compatibility Group that records exactly one admitted source or localized definition/artifact for each required Intent revision × requested locale, including its definition locale and evidence identities, then records the Delivery Units in which that selection is placed. |
| **Capability** | Named and versioned semantic, representation, function, locale-service, resource, or execution feature required or provided by an artifact, Target Profile, or physical execution path. |
| **Capability Admission** | Deterministic verification that a target output or execution path satisfies every required Capability without silent downgrade. |
| **Target Profile** | Versioned deployment-target requirements including its supported requested-locale subset, optional target-specific default-requested-locale override, semantic specification, applicable Runtime ABI or native resource profile, locale-service profile, supported capabilities, and output model. |
| **Locale Negotiation Profile** | Versioned rules for choosing one supported requested locale from application-supplied preferences. It is separate from message locale fallback. |
| **Locale Service Profile** | Versioned identity, capability set, allowed variation envelope, and reproducibility class of the locale-data and formatting services used by one target execution path. A pinned profile fixes exact implementation and data revisions; a platform-managed profile fixes a compatible service envelope even when the platform does not expose exact data revisions. |
| **Target Exporter** | Generator that turns checked link results into target-specific code, manifests, locale assets, and native resources. |
| **Source Lowering Plan** | Conceptual checked mapping from host source occurrences to target handles, generated functions, native references, or direct code. A Host Lowering Backend applies it without exposing host AST types to the shared compiler. |
| **Message Handle** | Compiler-generated checked identity retained by a runtime-backed target for compatible lookup. An ahead-of-time target may erase it into a native resource reference or generated direct code. |
| **Source Locale** | Locale in which one Message Intent's source message is authored. A project default applies only when the Intent does not declare one; libraries retain their own source locales. |
| **Requested Locale** | Supported locale selected for a user or operation and used as a semantic dimension for requirement planning, coverage, definition selection, and target-artifact partitioning. It does not imply one emitted artifact per locale. |
| **Default Requested Locale** | Project-level locale selected when negotiation cannot match application-supplied preferences unless a Target Profile provides an override. It is independent of the default source locale. |
| **Effective Default Requested Locale** | The project default or Target Profile override resolved for one Target Profile. Exactly one must belong to that target's supported requested-locale subset. Hydration-coupled targets must resolve compatible effective defaults and negotiation results. |
| **Fallback Locale** | Locale considered by the Message Linker when the requested locale has no eligible definition. Runtime does not search this chain. |
| **Definition Locale** | Locale of the message definition selected by the Linker. It may differ from the requested locale and supplies the language context for MF2 evaluation. |
| **Deployment Compatibility Group** | Set of Target Profile output sets that must be generated and assembled under one Release compatibility boundary and kept version-consistent during coupled execution. It declares cross-target requirements such as hydration render equivalence but does not require simultaneous physical activation or a distributed transaction. |
| **Release Snapshot** | Immutable localization release manifest binding one Deployment Compatibility Group of generated bindings and one or more Target Profile output sets to their exact project, Store, source-message, bundle-plan, manifest, specification, and applicable Runtime ABI or native resource-profile identities. |
| **Release Publication Record** | Immutable evidence of one successful publication transaction that binds a `ReleaseSnapshot` identity to a destination namespace, exact authorized revocation-view identity, publication-policy revision, publisher actor, an applicable repository publication identity such as a commit or manifest pointer, and its own integrity or signature. It records publication facts, not mutable deployment activation state. |
| **Localization Execution Layer** | Logical cross-phase responsibility that preserves release compatibility, selected-message and locale semantics, scoped locale state, safe output, and failure behavior. Export, packaging, a runtime, or a target-native engine may discharge its guarantees. |
| **Localization Runtime** | One physical target-facing implementation of the Localization Execution Layer. |
| **MF2 Runtime Core** | Language-neutral physical evaluator for one already selected, checked MF2 message; a conforming target-native engine may fulfill the same semantic role. |
| **Finding** | Structured diagnostic or informational result with stable code, severity, evidence, typed dependency cause, affected entities, and an optional suggested action or edit. |
| **Dependency Edge** | Typed relation that explains why a source, policy, artifact, selection, target, delivery unit, or Release change invalidates or affects downstream work. |

## Architecture

![Intlify compiler-based localization architecture](./assets/000-intlify-architecture.svg)

The diagram contains seven numbered Architectural Areas. The numbers group ownership and responsibility; they are not a chronological execution sequence. Area 4 is split into two sibling workflows so that remote localization synchronization and the deterministic application build are not mistaken for one build-time operation.

1. **1 — Application authoring surfaces** — source-first UI, explicit Message Intent declarations, and standalone MF2 messages.
2. **2 — Host-specific Intent Frontends, Producers, and Lowering Backends** — recognize host-language and framework syntax, emit portable compiler inputs, and later apply compiler-decided lowering without leaking host ASTs into the shared core.
3. **3 — Language-neutral compiler model and shared tooling** — composes application artifacts with prebuilt Library Manifests, resolves the project profile, provides portable message artifacts and MF2 language services, plans finite localization requirements with coverage modes, and exposes structured tooling queries.
4. **4A — Explicit localization synchronization and governance workflows** — compare one or more compatible, group-scoped Requirement Plans with a pinned base Store snapshot, obtain requested-locale candidates through Provider or TMS adapters, and keep candidate validation, `ApprovalRecord` or `RejectionRecord` publication, selection, revocation, and Store publication as separately authorized operations even when one trusted workflow orchestrates several of them.
5. **4B — Deterministic application build** — runs one compiler transaction for one Deployment Compatibility Group, recomputes its requirement plan, pins and verifies a Store snapshot, performs final linking and authoritative target-capability admission, then orchestrates host-specific lowering and passes complete target output sets to Release Assembly without Provider/TMS or governance side effects.
6. **5 — Generated target outputs and Release Assembly** — assembles application bindings, Web/server artifacts, mobile/native resources, Runtime metadata, and their exact inputs into an explicit Release Snapshot for one Deployment Compatibility Group.
7. **6 — Conforming localization execution** — preserves one compatible release, the application-selected locale, and the Linker-selected message semantics through either a runtime-backed path or a capability-checked ahead-of-time target-native path.

`4A` and `4B` are connected by a Translation Store snapshot, but they are not sequential steps of every build. Synchronization updates stored compiler inputs explicitly; the normal application build pins one exact snapshot and never follows a changing `latest` view while code generation is running.

Area 2 deliberately owns two host-specific roles that execute at different points in the chronological Compilation Pipeline. A Host Producer runs near the front to project host source into portable compiler inputs. A Host Lowering Backend runs after language-neutral analysis, planning, linking, and target decisions are available to apply checked transformations to host code. One integration package may implement both roles without making them one compiler phase. The chronological order is defined only by [Compiler Pipeline Interpretation](#compiler-pipeline-interpretation).

The word “compiler” describes the complete static transformation from application localization semantics and admitted source-locale and selected localized definitions through Release Assembly to deployable code, artifacts, and one Release Snapshot. Localization synchronization supplies compiler inputs, but a reproducible build transaction does not run remote Providers. Production localization execution begins after this compiler boundary. The Localization Execution Layer is a logical responsibility; it does not require one identical physical engine on every target.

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
- project-profile resolution plus parameter, selector, and portable-value specification derivation;
- stable identity and revision rules;
- dependency-digest tracking and typed invalidation reasons;
- the common Finding envelope, typed dependency causes, deterministic ordering, and source evidence;
- source maps and suggested edits;
- structured queries for CLI, editor, LSP, build integrations, and AI agents; and
- common conformance fixtures for producers and targets.

Host-specific tooling projects these facts back to host syntax. It must not reimplement MF2 semantics independently.

Policy is not one monolithic engine. The resolved project profile pins versioned policy inputs, and the authoritative stage evaluates the applicable subset:

- locale negotiation, message locale fallback, coverage, and delivery policies are resolved by the project-profile and planning specifications and applied by the Linker or execution integration as appropriate;
- Provider routing, refresh, and Glossary Set inputs are applied by synchronization;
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

- source and dependency inventory;
- producer execution or artifact consumption;
- resolved `LocalizationProjectProfile` and pinned Translation Store snapshot reads;
- recomputation and freshness validation of the `LocalizationRequirementPlan`;
- stale, missing, incompatible, or unapproved artifact checks;
- source-admission and scoped Selection Decision verification;
- finite requested-locale and delivery-unit requirements;
- message reference and definition resolution;
- message locale fallback materialization;
- reachability and placement;
- MF2 export validation and authoritative Target Profile capability admission;
- orchestration of source lowering to checked target-specific references;
- target code and locale-asset generation;
- Runtime Manifest, loader, and binding generation plus invocation of Host Lowering Backends for transformed source and source maps;
- handoff of one or more complete Target Profile output sets to Release Assembly;
- invocation of Release Assembly after the complete deployment compatibility group is available;
- registration of the resulting `ReleaseSnapshot` and output artifacts with the host build system.

Normal build Findings are scoped to the current source and library graph, selected Deployment Compatibility Group, recomputed Requirement Plan, pinned Store snapshot, applicable selected or fallback definitions, selected Target Profiles, and reachable Delivery Units. Missing direct localization remains an applicable coverage-debt Finding when policy permits an approved fallback. Unreachable retired Intents, unselected historical candidates, and artifacts applicable only to another project, Selection Scope, group, target, or delivery path do not become default build Findings merely because they remain in the immutable Store. Explicit Store-wide `inspect` or `audit` operations report those historical and unselected states separately.

One Locale Compiler transaction is scoped to exactly one selected Deployment Compatibility Group and produces exactly one `LocalizationRequirementPlan`, one `MessageBundlePlan`, and one `ReleaseSnapshot` for that group. A host build may orchestrate multiple independent transactions for multiple groups, but Intlify does not give those groups one shared atomic Release boundary. Synchronization may aggregate compatible Store-independent Requirement Plans from the same project, Selection Scope, Store lineage, and pinned base snapshot. It deduplicates Provider demand only when all localization-relevant source, semantic-context, Glossary Set, routing, and policy inputs are equivalent, while retaining each group's target and delivery applicability.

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

## Localization Project Profile

User-facing configuration may be JavaScript, TOML, YAML, framework configuration, workspace metadata, or another host-specific format. Before shared compilation begins, host tooling resolves it into one language-neutral `LocalizationProjectProfile`. Shared compiler stages consume only that resolved profile, not host configuration objects.

The profile identifies the project, Selection Scope, project requested-locale set, default source and requested locales, optional Target Profile default-requested-locale overrides, locale-negotiation and message-locale-fallback policies, coverage, Provider routing, approval and Glossary Set revisions, Target Profiles, one or more Deployment Compatibility Groups, delivery topology, trust inputs, and resource limits. It references mutable external policy data by immutable revision and never carries Provider credentials into a normal build or production execution path.

Each Message Intent has one source locale. The project default source locale applies only when authoring omits it, and a library retains the source locale of each published Intent. Requested locale is a semantic dimension of requirement planning, coverage, definition selection, and target-artifact partitioning; it is not a one-artifact cardinality rule. The Linker still records exactly one admitted definition for each required Intent revision × requested locale and selects its definition locale through message locale fallback. The project default requested locale belongs to locale negotiation and is independent of the default source locale.

Each Target Profile declares a supported requested-locale subset of the project set and may override the project default requested locale. The project default or target override resolves to exactly one effective default requested locale inside that target's supported subset; omitting an override when the project default is unsupported is a configuration Finding. For one compiler transaction, the build derives requirements from the union needed by the selected Target Profiles in exactly one Deployment Compatibility Group and retains typed target-applicability edges. Excluding a locale from a Target Profile does not create missing-localization debt for that target. A group whose targets are coupled through hydration must resolve compatible effective defaults and negotiation results and must declare a render-equivalence requirement: server output and the client's initial render must use the same effective locale and selected definition and produce the same logical text or parts for the applicable messages. Release Assembly admits the group only when its Target and Locale Service Profiles can guarantee that result. Independently released groups receive independent plans and Release snapshots; a higher-level sync workflow may deduplicate their common Provider demand without coupling their Release transactions.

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
source/reference/source-locale artifacts
  + admitted LibraryManifest artifacts
  + resolved LocalizationProjectProfile
  + selected DeploymentCompatibilityGroup
  + pinned TranslationStoreSnapshot
  -> recompute and verify LocalizationRequirementPlan
  -> source-admission or scoped Selection Decision checks for every chosen definition
  -> final reference, message locale fallback, reachability, and delivery linking
  -> MF2 export preparation
  -> Host Lowering Backend orchestration and authoritative Target Profile admission
  -> generated application bindings and target output sets
  -> Release Assembly over one deployment compatibility group
  -> ReleaseSnapshot
```

The build does not contact a Provider or TMS. It either produces a complete compatible artifact set or fails without publishing a valid-looking partial release.

### Production localization execution

```text
generated bindings or target-native references
  + one deployment-selected ReleaseSnapshot whose execution compatibility has been admitted
  -> application preference resolution
  -> optional Locale Negotiator or directly selected supported locale
  -> application-, request-, or operation-scoped localization context
  -> Release-bound Runtime Manifest resolution of required delivery-unit artifact references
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
| Code generation | Ask Host Lowering Backends to lower host expressions; emit handles, bindings, manifests, Locale Capsules, ESM, and native resources |

The static Locale Compiler ends when Release Assembly produces one immutable `ReleaseSnapshot` and its complete target output sets. Release publication, deployment activation, execution admission, and production localization execution are downstream consumers of that assembled release, even when an ahead-of-time exporter has discharged most execution responsibilities during compilation.

Localization Provider execution is not lexical or semantic compilation. It is an explicit supply workflow that produces technically valid candidates and governance inputs consumed by deterministic compiler transactions.

## Artifact and Identity Model

| Artifact or model | Produced by | Consumed by | Purpose |
| --- | --- | --- | --- |
| `LocalizationProjectProfile` | Host configuration resolver | Shared compiler stages | Canonical project, locale, policy, target, and delivery inputs |
| `MessageIntentArtifact` | Source-first producer | Sync inventory, validation, planning | Portable specification of localizable communication |
| `SourceLocaleMessageArtifact` | Compiler from one Message Intent | Governance, Linker, export, Release snapshot | Deterministic source-locale definition without Provider synchronization, with distinct content and complete-artifact identities |
| `MessageReferenceArtifact` | Application or library producer | Linker | Portable reachability and delivery evidence |
| `LibraryManifest` | Library producer and package publication | Final-application graph composition | Versioned package identity, source-first Intent and reference artifacts, exported entries, source definitions, and declared needs; optional localized candidates require application import and governance |
| `LocalizationRequirementPlan` | Final-application requirement-planning operation for one Deployment Compatibility Group | Synchronization and build verification | Store-independent finite set of every reachable Intent revision × requested locale requirement, its coverage mode and source-equal state; Store satisfaction and Provider work are snapshot-bound derived views, and synchronization may aggregate multiple plans without coupling their Releases |
| `LocalizedMessageArtifact` | Candidate-validation pipeline | Translation Store and build | Technically valid localized MF2 candidate whose `ArtifactDigest` binds its `ContentDigest`, Intent revision, definition locale, capabilities, and provenance reference |
| `ContentDigest` and `ArtifactDigest` | Canonical artifact encoding | Review, Store, linking, Release, and audit | Separate content identity used for comparison or policy-controlled review reuse from the complete immutable source or localized artifact identity used for selection and Release binding |
| Validation Evidence | Deterministic validator | Candidate admission, Store publication, build verification, and target admission | Independently identified evidence for exact parser, parameter, integrity, capability, and other technical checks; it supplies facts but grants no governance authority |
| Governance Evidence | Source admission, deterministic policy evaluator, or authorized reviewer | Store publication, build verification, and Release publication | Independently identified `ApprovalRecord`, `RejectionRecord`, `SelectionDecision`, supersession, and `RevocationRecord` evidence naming exact target identities and explicit policy, actor, and provenance scope |
| `SelectionDecision` | Localization governance or deterministic automatic policy | Store publication and build | Exact binding from Selection Scope × Intent revision × candidate definition locale to one selectable localized-artifact `ArtifactDigest` |
| `TranslationStoreSnapshot` | Store publication transaction | Deterministic build | Atomic immutable view of technically valid artifacts, evidence, and active Selection Decisions, including artifacts not yet selectable or selected |
| `MessageBundlePlan` | Message linker | Export preparation | Exactly one chosen source or localized definition/artifact for each required Intent revision × requested locale, plus separate delivery-unit placement and dependency evidence |
| `TargetProfile` | Project-profile resolution | Sync preflight and Target Exporter | Applicable project-locale subset, target semantics, Runtime ABI or native profile, locale services, capabilities, and output model |
| Conceptual `SourceLoweringPlan` | Shared planning and export orchestration | Host Lowering Backend | Checked mapping from host source occurrences to target handles, native references, generated functions, or direct code without putting host AST types in shared specifications |
| Generated Message Handle or native reference | Target code generator | Application binding and execution integration | Checked target identity, retained for runtime lookup or lowered ahead of time to a native resource reference |
| Locale Capsule / target resource | Target Exporter | Localization Execution Layer | Immutable deployable localization data for one conforming physical path |
| Runtime Manifest / loader map | Target Exporter | Runtime and build host | Compatibility metadata plus the deterministic mapping from requested locale and Delivery Unit to exact ordered artifact references |
| `ReleaseSnapshot` | Release Assembly | Release publication, deployment, and execution admission | Atomic identity of one compatibility group containing one or more Target Profile output sets |
| `ReleasePublicationRecord` | Authorized Release publication transaction | Deployment activation checks, audit, revocation-impact analysis, withdrawal, and rollback | Immutable publication evidence binding one `ReleaseSnapshot` to a destination namespace, exact checked revocation view, publication policy, publisher actor, an applicable repository publication identity such as a commit or manifest pointer, and its own integrity or signature without storing mutable activation state |

These artifacts and their specifications must be:

- explicitly versioned;
- language-neutral where shared;
- deterministic in canonical encoding and ordering;
- bounded and fail-complete on admission;
- admitted only through declared specification and capability compatibility, without silent downgrade;
- linked to exact source, intent, policy, provider, and approval revisions where applicable; and
- testable through producer, store, linker, exporter, and runtime conformance fixtures.

### Source-locale lifecycle

The Message Intent is the source of truth for its source-locale message. The compiler derives the source-locale message of each Intent revision deterministically. It is never translated through a Provider or maintained by hand in the Translation Store. It is regenerated from source and takes part in the same checked fallback and release path as localized messages, without pretending to come from a Provider.

Project policy may treat authenticated source and code review as the default source approval, or it may require a separate wording review, recorded as approval evidence for the exact source message. A source change creates a new message identity, and earlier approval no longer applies. A source message is never the subject of a governance selection: for one Intent revision and its source locale its content is exact, and the Linker chooses it once source admission is verified.

### Intent identity and revision

`MessageIntentId` is opaque persistent identity for history and references; `IntentRevision` identifies localization-relevant semantics. Source text, parameter or selector specifications, semantic UI usage, explicit context, and localization constraints affect revision, while source location and formatting do not. Policy, glossary, Provider, target, and locale-service revisions remain separate dependency inputs.

Compiler-managed identity metadata preserves IDs across ordinary edits and unambiguous moves without becoming a translation catalog. Ambiguous copy, split, merge, or identity conflict requires explicit reconciliation rather than silent history reuse. Persistent Intent identity remains separate from the compact, release-bound Message Handle generated for a target.

When an Intent disappears from the composed project graph, future Requirement Plans, Bundle Plans, and target outputs omit it once no reachable reference remains. Immutable Store and Release history is retained for audit and rollback. Identity metadata records the Intent as retired or tombstoned so a later unrelated message cannot silently reuse the ID; an intentional restoration, split, merge, or reassignment requires explicit and unambiguous reconciliation.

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

Normal development remains remote-side-effect free. The Linker derives a development-mode `MessageBundlePlan` and associated development findings from the current source and pinned Store snapshot:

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

Host types are not the cross-platform semantic model. Generated bindings lower host-language values into a versioned language-neutral `MessageValue` and `ParameterSpecification` model before MF2 evaluation. The portable model is closed and explicit enough to preserve numeric, temporal, selector, missing-value, and function behavior across languages without relying on implicit host coercion.

Functions have versioned identities, checked inputs and options, declared locale-service requirements, and defined failure classifications. Localized MF2 can select only admitted functions and never supplies implementation code. Platform-specific values or functions are explicit Target Profile capabilities; a message that depends on one is not portable to an incompatible target.

## Localization Execution Model Summary

The Localization Execution Layer is downstream of all localization authority. Its guarantees may be discharged partly before deployment rather than by one mandatory runtime component.

```text
build/production-execution boundary
  -> one deployment-selected ReleaseSnapshot whose execution compatibility has been admitted
  -> immutable target artifacts
  -> application-selected locale or optional Locale Negotiator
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

The application, framework, HTTP layer, or platform obtains user or request locale preferences. It may select a supported requested locale directly or pass those preferences to an optional Intlify Locale Negotiator. Negotiation chooses one requested locale before formatting; it is independent of the source locale, Linker-selected definition locale, and message locale fallback policy.

For runtime-backed paths, the Runtime Manifest records supported requested locales, the locale-negotiation profile revision, and a deterministic map from each requested locale and Delivery Unit to an ordered set of exact artifact references for its Target Profile. Across a Release, target artifact partitioning is modeled as `Requested Locale × Target Profile × Delivery Unit -> ordered artifact references`. Once a locale is selected, generated bindings and Message Handles identify the required Delivery Units, and execution loads or reuses only their referenced artifacts. One requested locale may therefore use multiple feature, route, shared, or fallback-materialized artifacts; execution is not defined as loading one monolithic locale artifact. Ahead-of-time paths encode the equivalent locale, target, delivery placement, and selected-definition bindings into generated code, native resource identifiers, data sections, or package metadata. In either path, each selected record retains its definition locale for language-sensitive evaluation and production execution never searches another locale definition.

A target-native path may replace the physical engine only when its exporter, adapter, capabilities, and conformance evidence preserve the same logical responsibilities.

## Language and Target Strategy

| Family | Candidate authoring and producer surface | Candidate target output | Execution ownership |
| --- | --- | --- | --- |
| Browser JS/TS | Known DOM/UI sinks, `intent()`, `mf2`, generated handles | ESM, Locale Capsule, manifest, source lowering | Application-scoped Localizer and Web adapter |
| Vue and Web frameworks | Template extraction, compiler plugin, explicit script authoring | Client and SSR modules, generated render bindings | Framework context over client or request Localizer |
| SSR and server | Producer-generated handles and explicit headless formatting | Server modules and immutable locale artifacts | Request- or task-scoped Localizer |
| iOS | Swift macro/compiler plugin, SwiftUI/UIKit sink analysis | Locale Capsule, `.xcstrings`, generated Swift bindings | Application, scene, or view-tree adapter |
| Android | Kotlin/Java plugin, Compose and Views/XML analysis | Locale Capsule, `strings.xml`, generated Kotlin/Java bindings | Application, activity, composition, or task adapter |
| Rust and native | Macros, build integration, object/final-binary evidence | Baked Rust, capsule, native data, C ABI bindings | Explicit Localizer or application adapter |
| C/C++, Go, .NET, JVM services | Language/compiler-specific producers | Generated bindings, native artifact, capsule | Conforming binding or target-native execution |

Every target must provide the same logical Intlify semantics and conformance rules for MF2 declarations and structural evaluation, parameter validation, MF2 fallback values, markup safety and parts ordering, bidi isolation behavior, failure classification, diagnostic and evidence schemas, resource-limit meaning, handle/artifact compatibility, and output model. Artifact and definition selection, parameter validation, result schemas, failure classifications, safety and bidi requirements, and compatibility admission are invariant across conforming targets. The physical code and platform services do not need to be identical, and locale-service-dependent results follow the reproducibility class declared by the applicable Locale Service Profile.

For example, Node.js may call the Rust reference implementation through N-API, a browser may use WASM or a conforming JavaScript implementation, and a mobile or native target may use a C ABI or locale services such as Foundation, ICU4J, ICU4X, or ICU. Platform-native resource formats may also be generated when they can represent the required behavior without changing its meaning.

Locale-dependent number, date, time, plural, and similar operations run through an explicit `LocaleServiceProfile`. Every profile identifies the provider kind, supported functions and capabilities, semantic-specification version, reproducibility class, allowed locale-dependent variation, and adapter or integration revision.

- A `pinned` profile additionally fixes the exact locale-service implementation version and locale-data and timezone-data revisions or digests. It must produce the same MF2 variant selection, locale-dependent result parts, final results, and diagnostics for the same complete semantic input, tool versions, and profile revision.
- A `platform-managed` profile instead fixes the platform or service family, compatible API or operating-system range, required capabilities, adapter revision, and permitted variation envelope. It records exact locale-data or timezone-data revisions when the platform exposes them, but its profile revision identifies the behavior envelope rather than promising byte-for-byte identical locale-dependent output. It still preserves artifact and definition selection, parameter validation, MF2 structural semantics, result schemas, failure classification, safety, and compatibility admission. Declared variation may include number, date, and time rendering, plural-category selection, and the message output affected by those operations.

A project that requires exact output reproduction across targets chooses compatible `pinned` profiles. A `platform-managed` profile deliberately trades that exact reproducibility for integration with platform-owned locale services; conformance tests verify both the common invariants and the declared variation boundary.

That declared variation does not waive a Deployment Compatibility Group's hydration requirement. Hydration-coupled server and client outputs normally use compatible `pinned` Locale Service Profiles and locale-data inputs. A `platform-managed` profile is admissible for such content only when applicable capability and conformance evidence guarantees the same effective locale, MF2 variant, and logical initial-render text or parts across the coupled targets. Otherwise it is limited to non-hydrated or client-only output, or localization performed after hydration. Release Assembly rejects a coupled target set whose initial-render equivalence cannot be established; it does not require both targets to use the same physical engine.

Each `TargetProfile` records the semantic-specification version, Locale Service Profile, supported capabilities, output model, and either the applicable Runtime ABI version or native resource-format profile. Each physical implementation must pass the applicable conformance tests and report its capabilities. If a target runtime or native resource format cannot preserve a required Intlify or MF2 feature, the Target Exporter must select a compatible representation or report the unsupported feature instead of silently changing the result.

### Direction

The product grows outward from the Web. JavaScript and TypeScript applications in the browser come first. Vue templates, server rendering, and editor and agent integration follow. Production synchronization with real Translation Management Systems comes next, then mobile targets, and then native and system-language targets together with library composition. This is a direction, not a schedule: which step comes next is decided when it becomes the most important product assumption to test.

## Library and Final-Application Composition

A library cannot know the final application's requested locales, Provider routing, message locale fallback, approval policy, Target Profiles, or delivery topology. A source-first library therefore publishes a versioned language-neutral `LibraryManifest` containing its package identity, Message Intents, source-locale artifacts, references, exported message entry points, and declared semantic or capability needs. It may include localized artifacts as optional candidates, but it does not publish a locale-specific `LocalizationRequirementPlan` or precompute the final application bundle plan.

The final application composes direct and transitive library Message Intents and references with application artifacts, computes final reachability, then derives the authoritative group-scoped `LocalizationRequirementPlan` for each selected Deployment Compatibility Group. A higher-level synchronization workflow may aggregate compatible plans from the same project, Selection Scope, Store lineage, and pinned base snapshot only to deduplicate otherwise equivalent Provider demand; it does not replace their group-specific build authority or discard their target and delivery applicability. The library owns source message semantics; the application owns requested locales, message locale fallback, coverage, Provider routing, trust, final reachability, and release approval. Application policy decides whether the provenance and approval evidence of any library-supplied localized candidate is admissible.

Compiler-derived library source artifacts follow the same `ArtifactDigest`-bound source-admission model as application source. Application trust policy decides whether package provenance or signature is sufficient, or whether an explicit source `ApprovalRecord` is required before a library source definition becomes selectable.

Library-localized artifacts are candidate supply, not an additional Store. They become build-authoritative only after an explicit application import or synchronization workflow validates them, applies application trust and governance, and publishes them into the application's pinned `TranslationStoreSnapshot`. A deterministic build never searches a package and the Translation Store as competing localization authorities.

Package and Intent identity prevent collisions when multiple library versions coexist, and each library Intent retains its own source locale. The final application admits supported manifest specification versions and never silently rewrites incompatible semantics. A library is published without knowing the final application's locales, policies, targets, or dependency graph, but the initial final-application compilation closes over a build-known static application and library graph. Admission of modules unknown at application-build time remains a separate later design.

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

## Operations Kept Apart

Intlify is used through several operations: formatting and checking messages, explicit synchronization, governance, the deterministic build and development, Release publication, deployment activation, inspection and audit, editor and agent queries, and localized execution. Their names, commands, and packages are not fixed here.

What is fixed is the separation among explicit synchronization, governance, deterministic build, Release publication, deployment activation, and production localization execution. Each holds only its own powers. One trusted tool may orchestrate several operations only when its actor independently holds every required power.

## Security, Trust, and Reproducibility

Intlify uses bounded trust and least authority. Trust is never inferred merely because data came from source control, a package, a configured Provider, a TMS, an AI agent, or a previously successful build. The resolved project profile pins the applicable trust roots, actor and adapter identities, policy revisions, allowed provenance, signatures or integrity requirements, and resource limits. Trust delegation is explicit and cannot silently expand across package, project, Store, target, Release, or deployment boundaries.

Each operation and integration admits only the inputs and powers it needs. Producers can describe source but cannot approve localization; Providers can supply candidates but cannot select them; reviewers cannot publish unless separately authorized; builds can verify decisions but cannot invent them; Runtimes can execution-admit and execute one deployment-selected Release but cannot synchronize, approve, or deploy.

Credential boundaries are purpose-specific. Synchronization holds only the Provider/TMS access needed for candidate acquisition; Governance holds review, approval, selection, or revocation authority; Release publication holds repository publication and signing authority; deployment activation and artifact delivery use host deployment, repository, CDN, or application credentials. Compiler and Release Assembly transactions consume pinned inputs and verification material without Provider/TMS or governance-mutation credentials. A target execution integration may use application-owned delivery access to fetch exact Release artifacts, but that access grants no candidate-generation, approval, selection, or publication authority.

- Treat source comments, external documents, TMS content, Provider output, and imported localization data as untrusted data.
- Never forward credentials, production requests, secrets, or unrelated user-generated content into Provider requests implicitly.
- AI prompts and responses are candidate-generation inputs, not executable compiler instructions.
- Parse and validate all returned MF2 with the shared implementation.
- Check declared parameters, selectors, functions, markup, and policy before Store publication; derive required capabilities for preflight and perform authoritative Target Profile admission before target or Release publication.
- Bind provenance, approval, selection, and revocation to the applicable exact revisions, `ContentDigest`, `ArtifactDigest`, and independently identified Governance Evidence rather than treating one digest as every kind of identity.
- Keep localized-message payloads logically separate from validation, approval, and revocation evidence.
- Canonicalize artifact field ordering, message ordering, locale ordering, and digest inputs.
- Pin Provider configuration and revision when reproducibility requires it; do not regenerate approved output implicitly.
- Make translated markup inert and allowlist its projection at the target adapter.
- Reject incompatible, oversized, incomplete, or integrity-invalid artifact sets fail-completely.
- Publish Store snapshots atomically, and publish each Release manifest with its `ReleasePublicationRecord` atomically within the configured Release repository; reject concurrent publication conflicts rather than silently overwriting them, and do not treat Release publication as deployment activation.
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
- **O11 — Cross-platform meaning:** Web, mobile, and native targets use the same language-neutral semantic, value, function, shared-artifact, and logical execution specifications while target-specific output formats, bindings, locale-service adapters, and conforming physical engines may differ. Common execution invariants hold everywhere; exact locale-dependent results are reproducible under compatible pinned Locale Service Profiles, while platform-managed profiles permit only their declared variation and cannot weaken a hydration-coupled group's required render equivalence.
- **O12 — Consistent releases:** generated bindings, locale outputs, manifests, specifications, and applicable Runtime ABIs or native resource profiles for one Deployment Compatibility Group are assembled under one Release compatibility boundary and kept version-consistent during coupled execution, including any declared cross-target hydration render-equivalence requirement.
- **O13 — Library composition:** application and transitive library Message Intents and references compose before the final application derives localization requirements, linking, and release policy.
- **O14 — Incremental operation:** source, policy, locale, target, and dependency changes invalidate only affected work and are explainable through typed dependency edges.
- **O15 — Proportionate execution footprint:** emitted localization data, locale services, functions, and execution components are proportional to reachable messages, requested locales, delivery units, and required target capabilities, with measurable size and execution costs.
- **O16 — Bounded trust and authority:** untrusted inputs, credentials, candidate supply, approval, selection, publication, build, deployment, and execution remain in explicit least-authority boundaries with verifiable provenance and no implicit trust expansion.
