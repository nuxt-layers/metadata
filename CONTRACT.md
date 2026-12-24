# Metadata public contract

**Summary:** Metadata owns governed vocabularies, terms, taxonomies, ontologies, semantic relationships, mappings, reasoning results and opted-in term assignments. This document is enough to consume, implement or substitute it.

| Status | Value |
|---|---|
| Document | Target contract |
| Capability and contract version | `Metadata`, contract `1`, `1.0.0-target` |
| Implementation | None |
| Release | None |
| Verification | None |

Every interface below is intended behaviour: none can be imported today. The approved conceptual design remains authoritative for intent.

**Responsibilities.** Shared language for describing and discovering information: vocabularies, tags and concepts, taxonomies, typed relationships, OWL 2 RL ontologies, SHACL shapes, mappings, releases and history, sharing, optional assignments of terms to resources owned elsewhere, bounded reasoning with explanations, import and export.

**Exclusions.** Source resources and their eligibility; authentication, tenancy and access decisions; settings, policy and procedure; general search ranking; reporting; translation workflow; navigation, routes, SEO and publishing; external connections; audit and diagnostic custody. Metadata takes no domain action from a classification or inference.

A vocabulary is not a permission hierarchy. An inferred classification is not proof of a real-world claim.

## 1. Install

Package `@nuxt-layers/metadata`. No installable package exists yet.

### 1.1 Entry points

| Import | Holds | Framework |
|---|---|---|
| `@nuxt-layers/metadata` | Optional Nuxt layer: routes, screens, components, help and message contributions | Nuxt |
| `@nuxt-layers/metadata/contracts` | Every public type below, limits, `metadataErrorCatalogue`, `metadataPermissions`, `metadataSettingDeclarations`, `metadataAuditDefinitions`, `metadataLogDefinitions`, `metadataEventTypes` | None |
| `@nuxt-layers/metadata/server` | `composeMetadata`, `migrateMetadata`, `provideMetadata`, `useMetadata`, the adapters in §4.12 | None |
| `@nuxt-layers/metadata/http` | `createMetadataHttpHandler` | None |
| `@nuxt-layers/metadata/client` | `createMetadataClient` | None; browser and server |
| `@nuxt-layers/metadata/testing` | `createMetadataSubstitute` (§13); refused in production | None |
| `@nuxt-layers/metadata/i18n/en-GB.json`, `/help/manifest.json`, `/help/*` | Static resources | None |

No other path is public. Headless consumers need no Nuxt, Vue or UI package.

```ts
export declare function composeMetadata<E>(options: MetadataOptions<E>): Promise<Metadata<E>>
export declare function migrateMetadata(migrationPool: Pool): Promise<{ applied: readonly string[] }>
export declare function provideMetadata<E>(metadata: Metadata<E>): void      // once per server process
export declare function useMetadata<E>(): Metadata<E>                        // throws if not provided
export declare function createMetadataHttpHandler<E>(input: {
  metadata: Metadata<E>; baseUrl: string; event: (request: Request) => E
}): (request: Request) => Promise<Response>
export declare function createMetadataClient(input: {
  fetch: typeof fetch; baseUrl: string; headers?: () => Record<string, string>
}): MetadataClient
```

`Metadata<E>` is `{ service: MetadataService<E>; trusted: MetadataTrustedService<E>; tasks: readonly MetadataTask[]; readiness(): Promise<MetadataReadiness>; shutdown(graceMs?: number): Promise<void> }`. `MetadataClient` has the methods of `MetadataService` with the first (`call`) argument removed; it maps to §4.10.

### 1.2 One composition operation

```ts
import { composeMetadata, provideMetadata } from '@nuxt-layers/metadata/server'

export default defineNitroPlugin(async () => {
  provideMetadata(await composeMetadata({
    installationId,                       // the host's verified installation
    pool,                                 // scoped runtime pool, §3
    iam, time, protection,                // caller and decisions, trusted UTC, digest policy
    configuration, audit, diagnostics,    // effective settings, evidence, diagnostics
    transport,                            // durable event custody
    sources: [],                          // source owners, when assignment is selected
  }))
})
```

For Nuxt add `extends: ['@nuxt-layers/metadata']` and the plugin above. Run `migrateMetadata` with the migration identity before first start. The host runs `metadata.tasks` through its scheduler, or binds Scheduler with `bindMetadataScheduler` (§4.12). The host writes no store, relay or business adapter. The whole integration stays within 50 lines.

### 1.3 Required and optional dependencies

"Refuses" means the affected operation returns the stated error and changes nothing.

| Provider and interface | Contract | Mode | When absent or failing |
|---|---|---|---|
| Authentication `authentication-assertion`, Identity `standing-query`, Authorisation `access-decision` | `^1`, `^1`, `^5`; bound through `iam` | Required | Refuses `unauthenticated`, `forbidden` or `dependency-unavailable` |
| Clock `current-time` | `^1`; bound through `time` | Required | Timestamped writes and expiry-sensitive reads refuse `clock-untrusted` |
| UUID Generator `generate-uuid` | `1`; package dependency | Required | New allocation refuses `dependency-unavailable` |
| Cryptographic `content-digests` | `^1`; package dependency, authority through `protection` | Required | Digest-bound release, import, reasoning and export refuse `dependency-unavailable` |
| Error Normalisation `normalise-error` | `^1`; package dependency | Required | Composition fails |
| Audit `evidence-intake` | `^1` | Required | Actions needing evidence are held; `audit-unavailable` |
| Logging `diagnostic-intake` | `^1` | Required at composition | Runtime sink failure degrades health; committed work stands |
| Configuration `effective-settings` | `^2` | Required | Refuses `settings-invalid` |
| Message Queue `message-handoff` | `^1` | Required | Outbox stays pending; no delivery is claimed |
| Scheduler `schedule-registration`, `occurrence-dispatch` | `^1`, or an equivalent host scheduler running `tasks` | Required | Jobs stay durable and pending |
| Source owners (`MetadataSourcePort`) | §4.11 | Assignment | Refuses `source-unavailable`; disclosures suppressed |
| Workflow `approval-outcome`, Policy evaluation | §4.13 | Where a procedure or policy applies | Refuses `approval-required` or `dependency-unavailable` |
| Privacy `disclosure-constraint`, `retention-coordination`; Legal Compliance `qualified-constraint` | §4.13 | Where applicable | Refuses unless non-applicability is established |
| Content Security `assessment-request` | §4.13 | External imports where policy requires | Import refuses `dependency-unavailable` |
| Search `search-query`, `source-registration` | `^1` | `metadata.free-text-enabled` | `searchTerms` qualified unavailable; exact lookup and browse remain |
| Integrations `provider-operation`; Federation | §4.13 | External synchronisation | Native import, export and reasoning remain |
| Localisation `translation-handoff` | `^1` | Selected workflow | Authored multilingual labels remain |
| Observability signal intake | `^1` | Optional | Local status remains |
| UI, Theme Manager, Help | `^1` each | Presentation | Presentation disabled; headless remains |

Metadata imports no other capability's private code or store. The interactions with Search and Localisation are two-way business exchanges through structural ports, not package or start-up cycles.

## 2. Settings

Declared to Configuration as `metadataSettingDeclarations`. Precedence: safety and deployment ceiling, then an explicit authorised scope override, then the default. A tenant or group may only lower a limit. No value is inherited from a parent tenant unless Configuration says so. The effective revision is read per operation; jobs keep the accepted revision and recheck stricter safety and rights before execution and release. An invalid or unconfirmed setting refuses with `settings-invalid`. No setting holds a secret.

"Deployment" settings are locked: changed only by deployment.

| Key | Default | Range | Scope |
|---|---|---|---|
| `metadata.presentation-enabled` | `false` | boolean | Deployment |
| `metadata.assignment-enabled` | `false` | boolean | Deployment; tenant or group may disable |
| `metadata.external-sync-enabled` | `false` | boolean | Deployment; tenant or group may disable |
| `metadata.free-text-enabled` | `false` | boolean | Deployment |
| `metadata.max-terms-per-scheme` | 100000 | 1–100000 | Deployment; lower per scope |
| `metadata.max-asserted-statements` | 100000 | 1–100000 per snapshot | Deployment |
| `metadata.max-derived-statements` | 1000000 | 1–1000000 per run | Deployment |
| `metadata.max-import-bytes` | 10485760 | 1–10485760 | Deployment |
| `metadata.max-export-bytes` | 52428800 | 1–52428800 | Deployment |
| `metadata.max-query-depth` | 20 | 1–20 | Deployment |
| `metadata.max-proof-steps` | 1000 | 1–1000 | Deployment |
| `metadata.max-active-jobs` | 2 | 1–8 per scope; 16 per installation | Deployment |
| `metadata.max-queued-jobs` | 100 | 1–100 per scope; 1000 per installation | Deployment |
| `metadata.run-timeout-seconds` | 120 | 1–300 per attempt | Deployment |
| `metadata.job-deadline-seconds` | 1800 | 60–3600, not below the attempt timeout | Deployment |
| `metadata.reasoner-memory-mib` | 512 | 128–1024 per run; 2048 total | Deployment |
| `metadata.retention-history-days` | 365 | 1–3650 | Platform, governed |
| `metadata.retention-job-days` | 30 | 1–90 | Platform, governed |
| `metadata.retention-exchange-hours` | 24 | 1–72 | Platform, governed |
| `metadata.retention-idempotency-days` | 30 | 7–90 | Platform, governed |
| `metadata.retention-outbox-days` | 30 | 7–90 after verified custody | Platform, governed |
| `metadata.reconcile-interval-seconds` | 300 | 60–900 | Deployment |
| `metadata.default-language` | `en-GB` | BCP 47 installed language | Platform, tenant, group |

Fixed limits (`METADATA_LIMITS`): ordinary request 1 MiB; bulk 100 items; page default 50, maximum 200; 64 labels and 64 definitions per term; label 256 characters; definition 4096; code 64; IRI 2048; reason 1000; ontology literal 256 KiB; 32 import revisions per ontology closure; 10000 queued statements per edit; five triple patterns per query; 1000 proof steps. A caller may ask for less, never more. Work over a limit is refused with `limit-exceeded`; authoritative writes are never discarded to meet a quota.

## 3. Host passes

`MetadataOptions<E>`. `E` is the host's trusted server event type.

| Option | Required | Shape |
|---|---|---|
| `installationId` | Yes | `Id` |
| `pool` | Yes | `pg`-compatible pool on PostgreSQL 18, runtime role, owner schema `metadata`; separate migration and diagnostic identities |
| `iam` | Yes | `IamPort<E>` |
| `time` | Yes | `TimePort` |
| `protection` | Yes | `ProtectionPort` |
| `configuration` | Yes | Configuration's `getConfiguration` function |
| `audit` | Yes | `AuditPort<E>` |
| `diagnostics` | Yes | Logging `LoggingService` (`submit`, `submitDurable`, `getReceipt`) |
| `transport` | Yes | Message Queue `ProducerTransport` (`handoff`, `reconcileCustody`) and its context factory |
| `sources` | No | `readonly MetadataSourcePort[]`; default none |
| `semantic` | No | `SemanticExecutionPort`; default is the package's local bounded engine |
| `procedures` | No | `ProcedurePort` |
| `constraints` | No | `ConstraintPort` |
| `assessment` | No | `AssessmentPort` |
| `search` | No | Search `query` and source `register` operations |
| `signals` | No | Observability `Recorder` |
| `environment` | No | `'production'` (default) or `'test'` |

```ts
type MetadataOptions<E> = {
  installationId: Id; pool: Pool; iam: IamPort<E>; time: TimePort; protection: ProtectionPort
  configuration: typeof getConfiguration; audit: AuditPort<E>; diagnostics: LoggingService
  transport: { producer: ProducerTransport<unknown>; context(scope: ScopeRef): Promise<unknown> }
  sources?: readonly MetadataSourcePort[]; semantic?: SemanticExecutionPort; procedures?: ProcedurePort
  constraints?: ConstraintPort; assessment?: AssessmentPort
  search?: { query: SearchQueryOperation; register: SearchRegisterOperation }
  signals?: Recorder; environment?: 'production' | 'test'
}
type MetadataClient = {   // every MetadataService method without its first argument
  [K in keyof MetadataService<never>]: MetadataService<never>[K] extends (call: never, input: infer I) => infer R ? (input: I) => R : never
}
type Id = string            // ^[A-Za-z0-9][A-Za-z0-9._:-]{0,127}$, opaque, owner-issued
type Uuid = string          // canonical lower-case UUID
type Instant = string       // RFC 3339 UTC, exactly three fraction digits
type Iri = string           // absolute IRI, preserved without case or Unicode folding
type Code = string          // ^[a-z0-9_-]{1,64}$
type LanguageTag = string   // canonical BCP 47

// Identical to Authorisation contract 5 `Scope`.
type ScopeRef =
  | { installationId: Id; domain: 2; kind: 'installation' }                      // platform vocabularies
  | { installationId: Id; domain: 3; kind: 'tenant'; tenantId: Id; groupId: Id } // tenant, group, organisation, personal

interface IamPort<E> {                      // shapes are Authorisation contract 5
  resolveCaller(event: E): Promise<CallerAssertion | null>
  decide(input: DecisionInput): Promise<Decision>   // only outcome 'allow' permits
}
interface TimePort {
  now(): Instant                             // Clock ClockPort
  qualify(): Promise<{ status: 'qualified' | 'degraded' | 'unknown'; observedAt: Instant; validUntil: Instant; reference: Id }>
}
interface ProtectionPort {                   // supplies Cryptographic Request inputs for profile sha256-v1
  digestRequest(context: CryptographicContext): Promise<{ ownership: 'installation' | 'tenant'; policy: CryptographicPolicy; authority: CryptographicAuthority }>
}
interface AuditPort<E> {                     // Audit contract 1
  submit(event: E, assertion: AuditAssertion): Promise<AuditReceipt>
  reconcileReceipt(event: E, input: { sourceEventId: Id; assertionFingerprint: AuditDigest }): Promise<AuditReceipt | { status: 'unknown' }>
  producer(scope: ScopeRef): Promise<E>      // trusted Metadata workload event
}
```

Host obligations: provision the database and roles; declare and register `metadataPermissions`, `metadataSettingDeclarations`, `metadataAuditDefinitions` and `metadataLogDefinitions` with their owners; bind only verified server context. Client data never establishes a caller, scope or authority.

## 4. Client and server functions

### 4.1 Calling conventions

```ts
type Call<E> = { event: E; correlationId: Uuid; purpose: Code; evidence?: readonly Ref[]; signal?: AbortSignal }
type Ref = { owner: Id; type: Id; id: Id; revision?: string }      // grants no access
type Command = {
  idempotencyKey: string                  // ^[A-Za-z0-9][A-Za-z0-9._:-]{0,95}$
  expectedRevision: number                // 0 to create
  reason?: string                         // required for release, status, decision, share, withdrawal and disposition
}
type MetadataError = {
  code: `metadata.${ErrorSuffix}`; category: ErrorCategory; messageKey: string
  retry: 'no' | 'conditional'; field?: string
  outcome: 'rejected' | 'failed' | 'cancelled' | 'timed_out' | 'uncertain' | 'unknown' | 'not_committed' | 'committed'
  correlationId: Uuid
}
type CommandResult<T> =
  | { outcome: 'committed'; operationId: Uuid; value: T; revision: number; observedAt: Instant; correlationId: Uuid }
  | { outcome: 'pending'; operationId: Uuid; ref: Ref; observedAt: Instant; correlationId: Uuid }   // durably admitted, not succeeded
  | { outcome: 'rejected'; error: MetadataError }
  | { outcome: 'uncertain'; idempotencyKey: string; error: MetadataError }                          // reconcile before retry
type QueryResult<T> =
  | { ok: true; status: 'confirmed' | 'pending' | 'stale' | 'unknown' | 'inconsistent' | 'unsupported'
      value: T; scope: ScopeRef; asOf: Instant; coverage: 'complete' | 'partial' | 'unknown'
      validUntil?: Instant; correlationId: Uuid }
  | { ok: false; error: MetadataError }
type Page<T> = { items: readonly T[]; nextCursor?: string; truncated: boolean }
type ListInput<S extends string = string> = {
  scope: ScopeRef
  filter?: { id?: Id; kind?: Code; state?: S; language?: LanguageTag; ownerId?: Id; revision?: number
             effectiveFrom?: Instant; effectiveTo?: Instant }
  sort?: { by: 'code' | 'changedAt' | 'id'; direction: 'asc' | 'desc' }   // ties break on id
  cursor?: string; limit?: number
}
type Receipt = { ref: Ref; revision: number }
type ErrorCategory = 'invalid' | 'unauthenticated' | 'forbidden' | 'not_found' | 'conflict' | 'throttled' | 'unavailable' | 'internal'
type ErrorSuffix = string   // exactly the suffixes listed in §4.15
type MetadataEventType =    // §4.14
  | 'VocabularyChanged' | 'TermChanged' | 'RelationshipChanged' | 'OntologyChanged' | 'ReasoningRunCompleted' | 'ReasoningInvalidated'
  | 'AssignmentChanged' | 'AssignmentWithdrawn' | 'MappingChanged' | 'ShareChanged' | 'ImportCompleted' | 'ExportCompleted' | 'MetadataDispositionCompleted'
type MetadataEventPayload = Readonly<Record<string, string | number | boolean | null | readonly string[] | readonly Ref[] | Readonly<Record<string, number>>>>
type MetadataTask = { name: `metadata.${string}`; every: number; run(signal: AbortSignal): Promise<void> }   // every in milliseconds
```

Types named here but owned by a provider keep that provider's definition: `CallerAssertion`, `DecisionInput`, `Decision` (Authorisation 5); `AuditAssertion`, `AuditReceipt`, `AuditDigest` (Audit 1); `CryptographicContext`, `CryptographicPolicy`, `CryptographicAuthority` (the `context`, `policy` and `authority` members of a Cryptographic 1 request); `LoggingService` (Logging 1); `ProducerTransport` (Message Queue 1); `SchedulerService` (Scheduler 1); `SearchSourceProvider` (Search 1); `ReportSource` (Reporting 1); `SourceOwnerPort` (Localisation 1); `SourceInspectionPort` and `SourceRegistration` (Content Security 1); `SourceBindingRegistration` (Workflow 1); `EvidenceDeliveryV1` (Integrations 1); `FederationExchangeV1` (Federation 1); `getConfiguration` (Configuration 2); `SearchQueryOperation` and `SearchRegisterOperation` (Search's `query` and source `register`); `H3Event` (Nitro); `Recorder` (Observability 1); `Pool` (`pg`). They are imported as types only.

```ts
// Metadata-owned constants, exported from /contracts
declare const METADATA_LIMITS: Readonly<Record<string, number>>   // the fixed limits of §2
```

Rules for every operation:

- Unknown fields, wrong types and oversized input are refused with `invalid-input` or `limit-exceeded`.
- An empty complete result differs from `unavailable`. A result never discloses hidden counts.
- Commands are atomic: state, history, required evidence intent, idempotency record and outbox commit together or not at all.
- The same key and input returns the original outcome after current authorisation. The same key with different input is `idempotency-conflict`.
- A stale `expectedRevision` is `revision-conflict`. Concurrent writers cannot both commit.
- Cursors are opaque, bound to caller, scope, filters, sort and data snapshot, and expire within 15 minutes. A changed or expired cursor is `cursor-expired`: restart from the first page.
- A cancelled `signal` before commit yields no effect. After commit it cannot undo; if the outcome is unknown the result is `uncertain`.
- Synchronous owner calls time out after 5 seconds; a command's overall deadline is 10 seconds.

### 4.2 Common records

```ts
type Visibility = 'private' | 'shared' | 'public'                 // default 'private'; an audience, not an owner
type Classification = 'public' | 'internal' | 'personal' | 'confidential' | 'restricted'
type Provenance = {
  sourceOwner: Id; sourceRef: string; sourceRevision: string; observedAt: Instant
  transformationId?: Id; licence?: string; evidenceRef?: Ref; inputRefs?: readonly Ref[]
}
type RecordMeta = {
  id: Uuid; scope: ScopeRef                                        // both immutable
  revision: number; previousRevision?: number
  createdAt: Instant; changedAt: Instant; effectiveFrom: Instant; effectiveTo?: Instant   // half-open
  provenance: Provenance; visibility: Visibility; classification: Classification
  actor?: Id; reason?: string                                      // omitted unless the caller may see history
}
```

Effective intervals of revisions of one identity never overlap. Committed revisions are never rewritten. Cross-scope references need an explicit share (§4.8). There is no parent or child inheritance of content.

### 4.3 Vocabularies, terms and relationships

```ts
type LifecycleStatus = 'draft' | 'active' | 'deprecated' | 'retired' | 'withdrawn'
type LocalText = { text: string; language: LanguageTag; kind: 'preferred' | 'alternate' | 'hidden' | 'definition'; provenance: Provenance }
type Notation = { value: string; datatype: Iri; scheme?: Iri }
type SelectionRules = {
  min: number; max: number                  // defaults 0 and 100; 0 <= min <= max <= 100
  allowedKinds: readonly ('tag' | 'concept')[]; allowedRootIds: readonly Uuid[]
  leafOnly: boolean                         // default false
  allowDeprecated: boolean                  // default false
}
type Vocabulary = RecordMeta & {
  code: Code; iri: Iri; kind: 'tag-set' | 'taxonomy' | 'thesaurus'
  labels: readonly LocalText[]; definitions: readonly LocalText[]; defaultLanguage: LanguageTag
  schemeVersion: number; stewardRef: ScopeRef; status: LifecycleStatus; selection: SelectionRules
}
type Term = RecordMeta & {
  vocabularyId: Uuid; code: Code; iri: Iri; kind: 'tag' | 'concept'
  labels: readonly LocalText[]; definitions: readonly LocalText[]; notations: readonly Notation[]
  status: LifecycleStatus; replacementIds: readonly Uuid[]
}
type Predicate = 'broader' | 'related' | 'replaces' | Iri            // an Iri names a RelationDefinition
type Relationship = {
  relationshipId: Uuid; vocabularyId: Uuid; schemeVersion: number
  subjectTermId: Uuid; predicate: Predicate; objectTermId: Uuid
  direction: 'subject-to-object' | 'symmetric'; state: 'draft' | 'active' | 'withdrawn'; provenance: Provenance
}
type RelationDefinition = {
  predicate: Iri; label: string; subjectKinds: readonly ('tag' | 'concept')[]; objectKinds: readonly ('tag' | 'concept')[]
  inverse?: Iri; symmetric: boolean; transitive: boolean; hierarchical: boolean; sourceRevision: string
}
type TermRef = { termId: Uuid; termRevision: number }
type TermPath = { nodes: readonly TermRef[]; edges: readonly Predicate[]; truncated: boolean }
```

Guarantees:

- A code is unique within its scope (vocabulary) or vocabulary (term). IDs and IRIs are never reused for another meaning.
- Each vocabulary and term has exactly one preferred label per language it uses, and one in the default language. No duplicate normalised label of conflicting kind in one language.
- `broader` links two distinct concepts. Narrower is derived, not edited. A taxonomy is a directed acyclic graph and a term may have several parents. Cycles, self-links, duplicate edges and incompatible flags are refused.
- `related` is symmetric and not transitive by default. Links between vocabularies are mappings (§4.7). No link conveys authority.
- A release is atomic with an immutable membership snapshot. No draft appears in an active view.
- A release with a future `effectiveFrom` is neither current nor public until then. The previous release ends at that instant. Withdrawal takes precedence at once and a scheduled time never restores withdrawn rights.
- Deprecated terms are excluded from new selection unless selection rules allow. Retired terms allow no new use; authorised historic references keep their meaning. Assignments are never remapped or merged automatically.
- Label selection order: exact locale, requested base language, vocabulary default, stable code. The result says which language and whether it fell back. Hidden labels support authorised matching only.

Lifecycle: `draft → active → deprecated → retired`; `active | deprecated → withdrawn`. A successor draft of an active release is edited and released as a new `schemeVersion`.

```ts
type VocabularyDraft = Pick<Vocabulary, 'code' | 'iri' | 'kind' | 'labels' | 'definitions' | 'defaultLanguage' | 'stewardRef' | 'selection' | 'visibility' | 'classification' | 'provenance'>
type TermDraft = Pick<Term, 'code' | 'iri' | 'kind' | 'labels' | 'definitions' | 'notations' | 'provenance'>
type ValidationIssue = { constraint: Code; severity: 'violation' | 'warning' | 'info'; code: `metadata.${ErrorSuffix}`; focus?: Ref; path?: string }
type ValidationResult = {
  subject: Ref; profile: Code; conforms: boolean | 'unknown'; violations: readonly ValidationIssue[]
  consistency: 'consistent' | 'inconsistent' | 'unknown'; truncated: boolean; completedAt: Instant
}
type TermResolution =
  | { match: 'term'; term: Term; label: string; language: LanguageTag; fellBack: boolean }
  | { match: 'ambiguous'; candidates: readonly TermRef[] }
  | { match: 'none' }
type TermCandidate = TermRef & { vocabularyId: Uuid; label: string; language: LanguageTag; status: LifecycleStatus; selectable: boolean }
```

A missing validation result is not conformance.

### 4.4 Ontologies

```ts
type RdfTerm =
  | { termType: 'NamedNode'; value: Iri }
  | { termType: 'BlankNode'; value: string }
  | { termType: 'Literal'; value: string; datatype: Iri; language?: LanguageTag }
type Statement = { statementId: Uuid; graphRef: Iri | 'default'; subject: RdfTerm; predicate: Iri; object: RdfTerm; provenance: Provenance; visibility: Visibility }
type Shape = { shapeId: Iri; statements: readonly Statement[]; severity: 'violation' | 'warning' | 'info'; provenance: Provenance }
type RevisionRef = { id: Uuid; revision: number; digest: GraphDigest }
type Ontology = RecordMeta & {
  iri: Iri; code: Code; labels: readonly LocalText[]; profile: 'owl2-rl-v1'
  imports: readonly RevisionRef[]; axioms: readonly Statement[]; shapes: readonly Shape[]
  status: 'draft' | 'validated' | 'active' | 'deprecated' | 'withdrawn' | 'retired'
  approvalRef?: Ref; digest: GraphDigest
}
type OntologySummary = Omit<Ontology, 'axioms' | 'shapes'> & { axiomCount: number; shapeCount: number }
type GraphDigest = {
  algorithm: 'RDFC-1.0/SHA-256'; value: string        // 64 lower-case hex characters
  role: 'asserted' | 'shapes' | 'derived'; graphs: readonly (Iri | 'default')[]   // includes empty graphs
}
```

**Semantic profile `owl2-rl-v1`.** Only ontologies valid under the W3C OWL 2 RL profile, evaluated with the applicable normative RL/RDF rules and consistency checks: class membership and subclass; subproperty; equivalent and disjoint classes and properties; inverse, symmetric and transitive properties; domain and range; property chains; RL restrictions; equality and inequality; the RL datatype map and `rdf:langString`. Validation uses SHACL Core only. No OWL Full or DL, user code, SHACL-SPARQL or JavaScript. An unsupported axiom or datatype is refused, never ignored. Distinct identifiers are not merged because of `owl:sameAs`, and OWL class identity is not term identity.

**Canonical identity.** RDF 1.1 datasets are canonicalised with RDFC-1.0 and digested with SHA-256 over the exact UTF-8 canonical N-Quads, no byte order mark. Asserted, shape and derived graphs are digested separately. Equal digests mean equal content only: never equivalent meaning, ownership or permission. A digest is not an access token. Canonicalisation that exceeds run limits ends with no digest and no release. Upload byte digests are a different value.

Activation requires a validation and consistency result matching the exact content, dependencies and current approval. Any edit invalidates validation. SHACL violations block release; warnings need explicit acknowledgement; conformance does not imply consistency. Inconsistent or unknown ontologies cannot be activated. Imports are pinned local copies; nothing is fetched and import cycles are refused.

### 4.5 Reasoning and graph queries

```ts
type RunState = 'queued' | 'running' | 'retrying' | 'completed' | 'failed' | 'timed-out' | 'cancelled'
type ReasoningOperation = 'validation' | 'closure' | 'consistency' | 'entailment'
type ReasoningRun = {
  runId: Uuid; scope: ScopeRef; revision: number; snapshotId: Uuid; operation: ReasoningOperation
  statement?: GroundStatement; profile: 'owl2-rl-v1'; state: RunState
  standing: 'current' | 'stale' | 'withdrawn'                        // separate from execution state
  acceptedAt: Instant; startedAt?: Instant; finishedAt?: Instant; jobDeadline: Instant
  attempt: number; attemptStartedAt?: Instant; attemptDeadline?: Instant; nextAttemptAt?: Instant
  progress: { asserted: number; derived: number }; cancelRequested: boolean
  validation?: ValidationResult; entailment?: EntailmentOutcome; error?: MetadataError
}
type SemanticSnapshot = {
  snapshotId: Uuid; ontology: RevisionRef; inputs: readonly RevisionRef[]; audience: Visibility; purpose: Code
  graphDigest: GraphDigest; profile: 'owl2-rl-v1'; observedAt: Instant; validUntil: Instant
  state: 'current' | 'stale' | 'withdrawn'
}
type GroundStatement = { graph?: Iri; subject: RdfTerm; predicate: Iri; object: RdfTerm }   // no variables
type EntailmentOutcome = {
  outcome: 'entailed' | 'not-entailed' | 'inconsistent' | 'unsupported' | 'unknown'
  completeness: 'complete' | 'partial'; factRef?: Ref
}
type PatternTerm = RdfTerm | { variable: string }
type TriplePattern = { subject: PatternTerm; predicate: PatternTerm; object: PatternTerm }
type GraphQuery = {
  snapshotId: Uuid; graph: 'asserted' | 'inferred'; patterns: readonly TriplePattern[]     // 1–5
  filters?: readonly { variable: string; equals: RdfTerm }[]; project?: readonly string[]
  path?: { start: RdfTerm; predicate: Iri; direction: 'forward' | 'reverse'; depth: number } // 1–20
  cursor?: string; limit?: number
}
type GraphBindings = { variables: readonly string[]; rows: readonly Readonly<Record<string, RdfTerm>>[]
  origin: 'asserted' | 'inferred'; snapshotId: Uuid; truncated: boolean; nextCursor?: string }
type Explanation = {
  factRef: Ref; snapshotId: Uuid; complete: boolean; truncated: boolean
  nodes: readonly { id: string; statement: GroundStatement; origin: 'asserted' | 'inferred'; rule?: Code; premises: readonly string[] }[]
}                                                                                          // finite acyclic DAG
```

Execution:

- A request is persisted before it is acknowledged. `queued → running → completed | failed | timed-out | cancelled`; a transient failure goes `running → retrying → queued`. A run waiting or retrying cancels without executing. Running cancellation is cooperative and checked before publication.
- Leases and fencing stop duplicate completion. Restart recovers expired leases within 5 minutes of provider readiness.
- Each attempt has its own deadline, never later than the job deadline. At most five attempts, delayed 1, 2, 4 and 8 minutes plus jitter, only for transient causes and only when the delay and a positive window fit. Deterministic input, profile or complexity limits do not retry.
- No parallel duplicate run for one snapshot, profile, purpose and authority partition.
- Changed ontology, import, share, access or source revision marks results `stale` or `withdrawn`. Current queries then fail closed with `snapshot-stale` until a valid snapshot exists. An authorised historical view states its cut-off.
- `not-entailed` means no derivation in a completed supported evaluation, never that the statement is false. An inconsistent snapshot yields inconsistency evidence and no arbitrary entailment. Partial, timed-out or unsupported work is never reported negative or complete.
- A conclusion is returned only with its proof and inputs currently disclosable. Filtering precedes reasoning, traversal and aggregation. No inference makes a private input public.
- Reasoning being unavailable does not affect asserted vocabulary operations.

Queries follow RDF and SPARQL 1.1 basic graph pattern semantics with deterministic ordering. There is no SPARQL or Cypher text input, update, `SERVICE`, remote graph or custom function.

### 4.6 Assignments

Metadata stores assignments only for owners registered in `metadata-held` mode. `owner-held` sources validate and resolve; Metadata records nothing for them. Where Metadata holds an assignment it is the only writable copy.

```ts
type MetadataResourceRef = { sourceOwnerId: Id; resourceType: Id; resourceId: Id; scope: ScopeRef; ownerRevision: string }
type AssignmentOrigin = 'manual' | 'import' | 'suggestion-accepted'
type Assignment = RecordMeta & {
  assignmentId: Uuid; resource: MetadataResourceRef; term: TermRef; schemeVersion: number
  sourceRegistrationRevision: number; origin: AssignmentOrigin; purpose: Code
  status: 'proposed' | 'active' | 'rejected' | 'withdrawn'
}
type AssignmentSet = {
  setId: Uuid; resource: MetadataResourceRef; revision: number         // 0 before first activation
  terms: readonly TermRef[]; changedAt?: Instant; provenance?: Provenance
  remediationRequired: boolean
}
type AssignmentProposal = {
  proposalId: Uuid; proposalRevision: number; resource: MetadataResourceRef
  terms: readonly TermRef[]                       // complete replacement set, immutable
  expectedSetRevision: number; schemeVersion: number; selectionRulesRevision: number; authorityRevision: string
  proposer?: Id; reason?: string; procedureRequired: boolean
  state: 'pending' | 'approved' | 'rejected' | 'stale' | 'withdrawn'
  createdAt: Instant; decidedAt?: Instant; decisionEvidence?: Ref; resultingSetRevision?: number
}
type AssignmentProposalView = AssignmentProposal & {
  diff: { added: readonly TermRef[]; removed: readonly TermRef[]; unchanged: readonly TermRef[] }
  eligibility: 'decidable' | 'stale' | 'not-permitted' | 'unknown'
}
type AssignmentValidation = {
  resource?: MetadataResourceRef; terms: readonly TermRef[]; sourceDecisionRef?: Ref; observedRevision?: string
  selectionRulesRevision: number; result: 'valid' | 'invalid' | 'unknown'
  issues: readonly ValidationIssue[]; validUntil: Instant
}                                                  // never a write reservation
type AssignmentCommandValue = { kind: 'set'; set: AssignmentSet } | { kind: 'proposal'; proposal: AssignmentProposal }
```

Behaviour:

- Every write rechecks source existence, eligibility, owner revision, disclosure and assignment authority, vocabulary share, active permitted terms and selection cardinality immediately before commit.
- One resource's set is replaced atomically. Bulk commands are independent per resource with individual results.
- `mode: 'activate'` is allowed only when no approval is required, otherwise `approval-required`; `mode: 'propose'` creates a proposal and leaves the active set unchanged.
- Approval or rejection is of the whole proposal. Approval rechecks everything and commits decision, set, evidence and outbox together. Any change to set, source, vocabulary, rules or authority makes the proposal `stale`; it is never rebased or partly approved.
- Withdrawing one assignment is a set change and must respect cardinality and procedure.
- Source withdrawal, restriction or lost eligibility suppresses disclosure at once, even if the remaining set breaks cardinality (`remediationRequired`). Restoring a resource reactivates nothing.
- Every resource-bearing read rechecks the source. Unavailable, stale, deleted or mismatched sources are suppressed.
- There is no distributed transaction. A source needing transactional enforcement must call `validateSelection` in its own write. Metadata never writes to a source.

### 4.7 Mappings, import, export and history

```ts
type Mapping = RecordMeta & {
  local: Ref; externalAuthority: Iri; externalIri: Iri; externalVersion: string
  kind: 'exactMatch' | 'closeMatch' | 'broadMatch' | 'narrowMatch' | 'relatedMatch' | 'ontologyAlignment'
  direction: 'local-to-external' | 'both'; confidence?: { value: string; method: string }   // decimal 0–1
  status: 'draft' | 'approved' | 'withdrawn'; approvalRef?: Ref
}
type ImportFormat = 'turtle' | 'n-triples' | 'json-ld' | 'csv'
type ImportState = 'queued' | 'running' | 'review' | 'committed' | 'invalid' | 'failed' | 'timed-out' | 'cancelled' | 'expired'
type ImportJob = {
  jobId: Uuid; scope: ScopeRef; revision: number; format: ImportFormat; size: number; digest: string
  source: Provenance; target: { vocabularyId?: Uuid; ontologyId?: Uuid; expectedRevision: number }
  mode: 'new' | 'draft-successor'; parserRevision: string; state: ImportState
  counts: { added: number; changed: number; unchanged: number; rejected: number }
  issues: readonly ValidationIssue[]; approvalRef?: Ref; jobDeadline: Instant; reviewExpiresAt?: Instant
}
type ExportFormat = 'turtle' | 'n-triples' | 'json-ld' | 'json' | 'csv'
type ExportProjection = 'vocabulary-release' | 'mappings' | 'semantic-snapshot' | 'assignments' | 'summary' | 'history'
type ExportJob = {
  jobId: Uuid; scope: ScopeRef; revision: number; format: ExportFormat; projection: ExportProjection
  refs: readonly Ref[]; purpose: Code; projectionRevision: string
  state: 'queued' | 'running' | 'ready' | 'failed' | 'timed-out' | 'cancelled' | 'revoked' | 'expired'
  size?: number; digest?: string; expiresAt?: Instant; error?: MetadataError; delivery: 'none' | 'confirmed' | 'unknown'
  manifest?: ExportManifest
}
type ExportManifest = {
  schemaVersion: 1; format: ExportFormat; cutoff: Instant; filters: Readonly<Record<string, string>>
  coverage: 'complete' | 'partial'; omitted: readonly Code[]          // classes, never counts
  checksum: string; graphs?: readonly { role: 'asserted' | 'inferred'; artefact: string }[]
}
type HistoryEntry = { entity: Ref; revision: number; changedAt: Instant; change: Code; actor?: Id; reason?: string; provenance: Provenance }
type CommandOutcome = { operationId: Uuid; state: 'committed' | 'rejected' | 'pending' | 'uncertain' | 'not-found'; receipt?: Receipt }
```

- **CSV vocabulary columns:** UTF-8, header `code,label,language,kind,parentCode,definition`; `parentCode` optional; repeated rows add labels or parents and must agree on kind and definition per language. Exported cells that a spreadsheet could read as a formula are escaped reversibly.
- OWL is exchanged only as RDF. JSON-LD uses only supplied contexts. Full ontologies export as RDF, not CSV.
- Input is staged privately and checked for media type, digest, syntax, licence, import closure, duplicates, unsupported terms, references, mapping conflicts and limits. No remote fetch, DTD, archive expansion or executable content.
- Import never publishes. Commit creates a draft release atomically at the expected revision; normal release rules follow. Invalid or cancelled imports leave active data unchanged. Changed bytes need a new job.
- Export needs current authority and source constraints at preparation and at download. Download is a bounded authorised stream, never a public URL. Expiry or revocation stops retrieval.
- Re-import creates draft identities; keeping original identifiers is an explicit choice verified against the owner.
- External synchronisation stages snapshots and withdrawals. The external source is authoritative for its own facts, not local mappings. Withdrawal marks affected mappings and inferences stale; conflicts are explicit, never last writer wins.

### 4.8 Sharing

```ts
type Share = {
  shareId: Uuid; revision: number; object: Ref; releases: 'pinned' | 'current'
  recipient: ScopeRef | 'public'; purpose: 'read' | 'use'; validFrom: Instant; validUntil?: Instant
  issuer: Id; state: 'active' | 'revoked' | 'expired'
}
```

A share gives read or use of a release, never edit, republication or access to any resource. The recipient still needs its own access decision. Public release needs verified rights, security review and policy. Cross-installation sharing happens only by export and import. Revocation stops new disclosure at once, including from old snapshots.

### 4.9 `MetadataService`

Every method is `(call: Call<E>, input) => Promise<result>`; `C<T>` means `CommandResult<T>`, `Q<T>` means `QueryResult<T>`, and every command input also includes `Command`.

```ts
interface MetadataService<E> {
  listVocabularies(call: Call<E>, input: ListInput<LifecycleStatus>): Promise<Q<Page<Vocabulary>>>
  getVocabulary(call: Call<E>, input: { id: Uuid; revision?: number }): Promise<Q<Vocabulary>>
  createVocabulary(call: Call<E>, input: Command & { scope: ScopeRef; vocabulary: VocabularyDraft }): Promise<C<Receipt>>
  reviseVocabulary(call: Call<E>, input: Command & { id: Uuid; changes?: Partial<VocabularyDraft>; successorOf?: number }): Promise<C<Receipt>>
  reviseTerm(call: Call<E>, input: Command & { id: Uuid; termId?: Uuid; term: TermDraft }): Promise<C<Receipt>>
  changeRelationship(call: Call<E>, input: Command & { id: Uuid; action: 'add' | 'withdraw'; definition?: RelationDefinition
    edge?: { relationshipId?: Uuid; subjectTermId: Uuid; predicate: Predicate; objectTermId: Uuid } }): Promise<C<Receipt>>
  validateVocabulary(call: Call<E>, input: { id: Uuid; revision: number }): Promise<Q<ValidationResult>>
  releaseVocabulary(call: Call<E>, input: Command & { id: Uuid; validatedRevision: number; effectiveFrom?: Instant; effectiveTo?: Instant; approval?: readonly Ref[] }): Promise<C<Receipt>>
  changeVocabularyStatus(call: Call<E>, input: Command & { id: Uuid; termId?: Uuid; status: 'deprecated' | 'retired' | 'withdrawn'; replacementIds?: readonly Uuid[]; effectiveFrom?: Instant }): Promise<C<Receipt>>
  listTerms(call: Call<E>, input: ListInput<LifecycleStatus> & { id: Uuid }): Promise<Q<Page<Term>>>
  resolveTerm(call: Call<E>, input: { vocabularyId: Uuid; by: { id: Uuid } | { iri: Iri } | { code: Code } | { label: string }; locale?: LanguageTag; revision?: number }): Promise<Q<TermResolution>>
  searchTerms(call: Call<E>, input: { scope: ScopeRef; vocabularyIds: readonly Uuid[]; text: string; locale: LanguageTag; selectionPurpose?: Code; pageSize?: number; cursor?: string }): Promise<Q<Page<TermCandidate> & { freshAt: Instant }>>
  traverseTerms(call: Call<E>, input: { start: readonly Uuid[]; predicates: readonly Predicate[]; direction: 'broader' | 'narrower' | 'any'; depth: number; revision?: number; limit?: number }): Promise<Q<Page<TermPath>>>
  validateSelection(call: Call<E>, input: { terms: readonly TermRef[]; vocabularyId: Uuid; schemeVersion: number; purpose?: Code; rules?: Partial<SelectionRules>; resource?: MetadataResourceRef }): Promise<Q<AssignmentValidation>>

  listOntologies(call: Call<E>, input: ListInput): Promise<Q<Page<OntologySummary>>>
  getOntology(call: Call<E>, input: { id: Uuid; revision?: number }): Promise<Q<Ontology>>
  createOntology(call: Call<E>, input: Command & { scope: ScopeRef; ontology: Pick<Ontology, 'iri' | 'code' | 'labels' | 'imports' | 'axioms' | 'shapes' | 'visibility' | 'classification' | 'provenance'> }): Promise<C<Receipt>>
  reviseOntology(call: Call<E>, input: Command & { id: Uuid; changes?: Partial<Pick<Ontology, 'labels' | 'imports' | 'axioms' | 'shapes'>>; successorOf?: number }): Promise<C<Receipt>>
  validateOntology(call: Call<E>, input: Command & { id: Uuid; draftRevision: number; limits?: RunLimits }): Promise<C<Ref>>        // 'pending'; a validation run
  releaseOntology(call: Call<E>, input: Command & { id: Uuid; validatedRevision: number; runId: Uuid; approval?: readonly Ref[]; acknowledgedWarnings?: readonly Code[] }): Promise<C<Receipt>>
  changeOntologyStatus(call: Call<E>, input: Command & { id: Uuid; status: 'deprecated' | 'withdrawn' | 'retired' }): Promise<C<Receipt>>

  startReasoning(call: Call<E>, input: Command & { ontologyId: Uuid; ontologyRevision: number; inputs: readonly Ref[]; operation: 'closure' | 'consistency' | 'entailment'; statement?: GroundStatement; limits?: RunLimits }): Promise<C<Ref>>
  getReasoningRun(call: Call<E>, input: { id: Uuid }): Promise<Q<ReasoningRun>>
  listReasoningRuns(call: Call<E>, input: ListInput<RunState>): Promise<Q<Page<ReasoningRun>>>
  cancelReasoning(call: Call<E>, input: Command & { id: Uuid }): Promise<C<ReasoningRun>>
  queryInferences(call: Call<E>, input: GraphQuery): Promise<Q<GraphBindings>>
  evaluateEntailment(call: Call<E>, input: { snapshotId: Uuid; statement: GroundStatement }): Promise<Q<EntailmentOutcome>>   // completed snapshots only
  explainInference(call: Call<E>, input: { runId: Uuid; factRef: Ref; maxSteps?: number }): Promise<Q<Explanation>>

  listAssignments(call: Call<E>, input: ListInput & { resource?: MetadataResourceRef; termId?: Uuid; history?: boolean }): Promise<Q<Page<Assignment> & { setRevision?: number }>>
  getAssignmentSet(call: Call<E>, input: { setId: Uuid } | { resource: MetadataResourceRef }): Promise<Q<AssignmentSet>>
  listAssignmentProposals(call: Call<E>, input: ListInput<AssignmentProposal['state']> & { resource?: MetadataResourceRef }): Promise<Q<Page<AssignmentProposal>>>
  getAssignmentProposal(call: Call<E>, input: { proposalId: Uuid; revision?: number }): Promise<Q<AssignmentProposalView>>
  assignTerms(call: Call<E>, input: Command & { resource: MetadataResourceRef; terms: readonly TermRef[]; schemeVersion: number; mode: 'propose' | 'activate'; origin?: AssignmentOrigin; approval?: readonly Ref[] }): Promise<C<AssignmentCommandValue>>
  decideAssignment(call: Call<E>, input: Command & { proposalId: Uuid; expectedSetRevision: number; ownerRevision: string; decision: 'approve' | 'reject'; approval?: readonly Ref[] }): Promise<C<AssignmentProposal>>   // expectedRevision = proposal revision
  withdrawAssignmentProposal(call: Call<E>, input: Command & { proposalId: Uuid }): Promise<C<AssignmentProposal>>
  withdrawAssignment(call: Call<E>, input: Command & { assignmentId: Uuid; ownerRevision: string }): Promise<C<AssignmentCommandValue>>   // expectedRevision = set revision
  bulkAssignTerms(call: Call<E>, input: { items: readonly (Parameters<MetadataService<E>['assignTerms']>[1])[] }): Promise<Q<readonly C<AssignmentCommandValue>[]>>   // 1–100, distinct keys, order preserved

  listMappings(call: Call<E>, input: ListInput<Mapping['status']> & { vocabularyId?: Uuid; externalAuthority?: Iri }): Promise<Q<Page<Mapping>>>
  reviseMapping(call: Call<E>, input: Command & { scope: ScopeRef; id?: Uuid; mapping: Pick<Mapping, 'local' | 'externalAuthority' | 'externalIri' | 'externalVersion' | 'kind' | 'direction' | 'confidence' | 'provenance'> }): Promise<C<Receipt>>
  decideMapping(call: Call<E>, input: Command & { id: Uuid; decision: 'approve' | 'withdraw'; approval?: readonly Ref[] }): Promise<C<Receipt>>

  stageImport(call: Call<E>, input: Command & { scope: ScopeRef; format: ImportFormat; payload: string; digest: string; source: Provenance; target: ImportJob['target']; mode: ImportJob['mode']; contexts?: Readonly<Record<Iri, string>> }): Promise<C<Ref>>
  getImport(call: Call<E>, input: { id: Uuid }): Promise<Q<ImportJob>>
  commitImport(call: Call<E>, input: Command & { id: Uuid; digest: string; targetRevision: number; approval?: readonly Ref[] }): Promise<C<Receipt>>
  cancelImport(call: Call<E>, input: Command & { id: Uuid }): Promise<C<ImportJob>>
  startExport(call: Call<E>, input: Command & { scope: ScopeRef; format: ExportFormat; projection: ExportProjection; refs: readonly Ref[]; exportPurpose: Code }): Promise<C<Ref>>
  getExport(call: Call<E>, input: { id: Uuid }): Promise<Q<ExportJob>>
  downloadExport(call: Call<E>, input: { id: Uuid }): Promise<Q<{ stream: ReadableStream<Uint8Array>; size: number; digest: string; mediaType: string }>>
  cancelExport(call: Call<E>, input: Command & { id: Uuid }): Promise<C<ExportJob>>
  listExchangeJobs(call: Call<E>, input: ListInput & { type: 'import' | 'export' }): Promise<Q<Page<ImportJob | ExportJob>>>

  requestApproval(call: Call<E>, input: Command & { operation: GovernedOperation; request: Readonly<Record<string, unknown>> }): Promise<C<Ref>>   // opens a Workflow case; §4.13

  grantShare(call: Call<E>, input: Command & Pick<Share, 'object' | 'releases' | 'recipient' | 'purpose' | 'validFrom' | 'validUntil'> & { approval?: readonly Ref[] }): Promise<C<Share>>
  revokeShare(call: Call<E>, input: Command & { id: Uuid }): Promise<C<Share>>
  listShares(call: Call<E>, input: ListInput<Share['state']> & { object?: Ref }): Promise<Q<Page<Share>>>

  getHistory(call: Call<E>, input: ListInput & { entityType: Code; id: Uuid }): Promise<Q<Page<HistoryEntry>>>
  getCommandOutcome(call: Call<E>, input: { key: string; operation: Code }): Promise<Q<CommandOutcome>>   // own commands only
  getSummary(call: Call<E>, input: { scope: ScopeRef; cutoff?: Instant; groupBy?: readonly ('vocabulary' | 'profile' | 'status' | 'day')[] }): Promise<Q<MetadataSummary>>
  getOperationalStatus(call: Call<E>, input: { scope: ScopeRef }): Promise<Q<MetadataReadiness>>
  requestReconciliation(call: Call<E>, input: Command & { target: { sourceOwnerId: Id } | { scope: ScopeRef } | { snapshotId: Uuid }; expectedCursor?: string }): Promise<C<Ref>>
  getReconciliation(call: Call<E>, input: { id: Uuid }): Promise<Q<MaintenanceJob>>
  getEffectiveSettings(call: Call<E>, input: { scope: ScopeRef }): Promise<Q<readonly { key: string; value: unknown; source: Code; revision: string | null }[]>>
}

type GovernedOperation =
  | 'release-vocabulary' | 'change-vocabulary-status' | 'release-ontology' | 'change-ontology-status'
  | 'assign-terms' | 'decide-assignment' | 'withdraw-assignment' | 'decide-mapping'
  | 'commit-import' | 'grant-share' | 'revoke-share'
type RunLimits = { maxDerived?: number; timeoutSeconds?: number; memoryMib?: number; deadlineSeconds?: number }
type MetadataSummary = { measures: readonly { id: Code; unit: 'count' | 'milliseconds'; value: number | null; group: Readonly<Record<string, string>> }[]; cutoff: Instant }
type MaintenanceJob = { jobId: Uuid; state: RunState; progress: { done: number; total: number | null }; gaps: readonly { sourceOwnerId: Id; cursor: string }[]; error?: MetadataError }
type MetadataReadiness = {
  overall: 'ready' | 'degraded' | 'unavailable' | 'unknown'; checkedAt: Instant; version: string
  modes: readonly { mode: 'core' | 'reasoning' | 'assignment' | 'exchange' | 'free-text' | 'external-sync' | 'presentation'; state: 'ready' | 'degraded' | 'unavailable' | 'disabled' | 'unknown'; reason?: Code }[]
  queueDepth: number; oldestOutboxAgeMs: number | null; lastReconciledAt?: Instant
}
```

`requestApproval` obtains the approval that a governed command then cites. `request` is that command's input without `idempotencyKey`, `expectedRevision`, `reason` and `approval`; this call's `expectedRevision` is the one the command will send. It needs the same permission and checks as the command and performs nothing else. A `committed` result holds the case reference `{ owner: 'workflow', type: 'case', id }`; cite it in `approval`, or in `call.evidence` where the command has no `approval` input. Where no procedure applies it is refused with `invalid-state`: send the command directly. An open or `pending` case is not approval.

A null measure means unknown, not zero. Counts cover distinct owned identifiers within authorised scope; cross-tenant aggregation is never implicit.

`searchTerms` requires explicit vocabularies and `metadata.free-text-enabled`. It queries Search over the registered Metadata source only, applies Search's limits (512 characters, 20 terms, 100 per page), revalidates every hit against current authority, revision, share, lifecycle and selection rules, keeps Search's order among permitted hits, and returns no hidden counts, excerpts or totals. Partial coverage is stated. When disabled or unavailable it returns an error; the caller may offer exact lookup and browse, without presenting them as relevance search.

### 4.10 HTTP API

Base `/api/metadata/v1`. Each route calls the same-named operation with the same checks; there is no other domain logic. For `GET`, inputs other than path parameters are one `q` parameter holding URL-encoded JSON. For other methods the JSON body is the input without the path ID. `:id` supplies `id`, `jobId`, `setId`, `proposalId`, `assignmentId` or `runId` as the signature names it; a conflicting body value is refused.

| Method and path | Operation | Permission |
|---|---|---|
| GET `/vocabularies`; GET `/vocabularies/:id` | listVocabularies; getVocabulary | read |
| POST `/vocabularies`; PATCH `/vocabularies/:id` | createVocabulary; reviseVocabulary | vocabulary.edit |
| POST `/vocabularies/:id/terms`, `/relationships`, `/validate` | reviseTerm; changeRelationship; validateVocabulary | vocabulary.edit |
| POST `/vocabularies/:id/release`, `/status` | releaseVocabulary; changeVocabularyStatus | vocabulary.release |
| GET `/vocabularies/:id/terms` | listTerms | read |
| POST `/terms/resolve`, `/terms/traverse` | resolveTerm; traverseTerms | read |
| POST `/terms/search` | searchTerms | read, plus Search query authority |
| POST `/selections/validate` | validateSelection | read; also assignment.write with a resource |
| GET `/ontologies`; GET `/ontologies/:id` | listOntologies; getOntology | read |
| POST `/ontologies`; PATCH `/ontologies/:id`; POST `/ontologies/:id/validate` | create; revise; validate | ontology.edit |
| POST `/ontologies/:id/release`, `/status` | releaseOntology; changeOntologyStatus | ontology.release |
| POST `/reasoning/runs`; POST `/reasoning/runs/:id/cancel` | startReasoning; cancelReasoning | reasoning.run |
| GET `/reasoning/runs`, `/reasoning/runs/:id` | listReasoningRuns; getReasoningRun | reasoning.read |
| POST `/reasoning/query`, `/entailment`, `/explain` | queryInferences; evaluateEntailment; explainInference | reasoning.read |
| GET `/assignments`; GET `/assignment-sets/:id` | listAssignments; getAssignmentSet | assignment.read |
| GET `/assignment-proposals`, `/assignment-proposals/:id` | list; get proposal | assignment.read |
| POST `/assignments`, `/assignments/bulk` | assignTerms; bulkAssignTerms | assignment.write |
| POST `/assignments/:id/withdraw`; POST `/assignment-proposals/:id/withdraw` | withdrawAssignment; withdrawAssignmentProposal | assignment.write |
| POST `/assignment-proposals/:id/decision` | decideAssignment | assignment.approve |
| GET `/mappings` | listMappings | read |
| POST `/mappings`; POST `/mappings/:id/decision` | reviseMapping; decideMapping | mapping.edit; mapping.approve |
| POST `/approvals` | requestApproval | the governed operation's permission |
| POST `/imports`; GET `/imports/:id`; POST `/imports/:id/cancel` | stage; get; cancel import | exchange.import |
| POST `/imports/:id/commit` | commitImport | exchange.import and the target edit permission |
| POST `/exports`; GET `/exports/:id`, `/exports/:id/content`; POST `/exports/:id/cancel` | export operations | exchange.export |
| GET `/exchange/jobs` | listExchangeJobs | exchange.import or exchange.export |
| GET `/shares`; POST `/shares`; POST `/shares/:id/revoke` | share operations | share.manage |
| GET `/history/:id` | getHistory | history.read |
| GET `/commands/:key` | getCommandOutcome | the originating permission |
| GET `/summary`; GET `/settings` | getSummary; getEffectiveSettings | read; settings.read |
| GET `/status`; GET `/maintenance/:id` | getOperationalStatus; getReconciliation | operate.read |
| POST `/maintenance/reconcile` | requestReconciliation | operate.manage |

`GET /assignment-sets/by-resource` with `q={"resource":…}` reads a set by resource.

The response body is the typed result as JSON. Status: 200 confirmed read or update; 201 committed creation; 202 `pending`; otherwise the status in §4.15 with an RFC 9457 `application/problem+json` body holding only the safe error projection, correlation and known outcome. A concealed object is 404. An `uncertain` command is 503 and carries its key. Protected responses are `Cache-Control: no-store`. Cookie-authenticated mutations require a same-origin check. `GET` never mutates. The download route streams with its media type, length and `Content-Disposition: attachment`. Typed-only operations (§4.11, §4.14) have no route.

### 4.11 Source owners and trusted operations

```ts
type SourceDescription = {
  sourceOwnerId: Id; contractRevision: string; policyVersion: string
  resourceTypes: readonly Id[]; mode: 'owner-held' | 'metadata-held'; scopes: 'installation' | 'tenant' | 'both'
}
type SourceObservation = {
  resource: MetadataResourceRef; existence: 'present' | 'withdrawn' | 'unknown'
  eligibility: 'eligible' | 'ineligible' | 'unknown'; disclosure: 'allow' | 'deny' | 'unavailable'
  purpose: Code; observedAt: Instant; validUntil: Instant; changePosition?: string; decisionRef?: Ref
}
interface MetadataSourcePort {
  describe(): Promise<SourceDescription>
  observe(input: { caller: CallerAssertion; resources: readonly MetadataResourceRef[]; purpose: Code; correlationId: Uuid; signal: AbortSignal }): Promise<readonly SourceObservation[]>   // ≤100
  snapshot(input: { scope: ScopeRef; continuation?: string; limit: number; signal: AbortSignal }): Promise<{ items: readonly SourceObservation[]; continuation?: string; position: string; end: boolean }>
  changes(input: { scope: ScopeRef; after: string; limit: number; signal: AbortSignal }): Promise<{ items: readonly SourceObservation[]; position: string; more: boolean; gap: boolean }>
}
```

A source implements this port in its own package and keeps authority over existence, eligibility and disclosure. A missing answer is unknown, never eligible. Observations are trusted only from the composed owner. A registration is host-approved: no client request can create one.

```ts
interface MetadataTrustedService<E> {
  registerSource(call: Call<E>, input: Command & { sourceOwnerId: Id }): Promise<C<Receipt>>
  disableSource(call: Call<E>, input: Command & { sourceOwnerId: Id }): Promise<C<Receipt>>          // invalidates affected results
  observeSourceChange(call: Call<E>, input: { sourceOwnerId: Id; eventId: Uuid; position: string; observation: SourceObservation }): Promise<C<Receipt>>   // deduplicated
  readSnapshot(call: Call<E>, input: { scope: ScopeRef; audience: Visibility; kinds: readonly Code[]; cursor?: string; limit?: number }): Promise<Q<ProjectionPage>>
  readChanges(call: Call<E>, input: { scope: ScopeRef; audience: Visibility; after: string; limit?: number }): Promise<Q<ProjectionPage & { gap: boolean }>>
  discoveryProjection(call: Call<E>, input: { scope: ScopeRef; cursor?: string; limit?: number }): Promise<Q<ProjectionPage>>
  reportingProjection(call: Call<E>, input: { scope: ScopeRef; measures: readonly Code[]; cutoff: Instant; cursor?: string; limit?: number }): Promise<Q<MetadataSummary & { changePosition: string }>>
  receiveExternalSnapshot(call: Call<E>, input: Command & { scope: ScopeRef; stream: Id; version: string; digest: string; licence: string; format: ImportFormat; payload: Uint8Array }): Promise<C<Ref>>
  applyDisposition(call: Call<E>, input: Command & { action: 'restrict' | 'export' | 'erase' | 'hold' | 'release-hold'; subjects: readonly Ref[]; instruction: Ref; rightsRevision: string }): Promise<C<{ status: 'complete' | 'partial' | 'unknown'; remainingCopies: readonly Code[] }>>
  runTask(call: Call<E>, input: { jobId: Uuid; occurrenceId: Id; fence: string }): Promise<C<{ state: RunState }>>
  relayOutbox(call: Call<E>, input: { limit: number }): Promise<C<{ delivered: number; pending: number; unknown: number }>>
}
type ProjectionItem = { kind: 'vocabulary' | 'term' | 'relationship' | 'mapping' | 'ontology' | 'assignment' | 'fact'; ref: Ref; scope: ScopeRef; audience: Visibility
  change: 'upsert' | 'withdraw'; language?: LanguageTag; data: Readonly<Record<string, string | number | boolean | null | readonly string[]>>; origin?: 'asserted' | 'inferred'; licence?: string }
type ProjectionPage = { items: readonly ProjectionItem[]; position: string; nextCursor?: string }
```

Projections contain only approved, minimised, currently disclosable information. A `gap` means the consumer must take a new snapshot.

| Trusted operation | Authority |
|---|---|
| `registerSource`, `disableSource` | Host composition; a runtime change needs `metadata.operate.manage` |
| `observeSourceChange` | Authenticated registered source or queue worker, `metadata.worker.execute` |
| `readSnapshot`, `readChanges`, `discoveryProjection`, `reportingProjection` | Registered service, `metadata.projection.read`, with current disclosure |
| `receiveExternalSnapshot` | Approved Integrations or Federation identity, `metadata.worker.execute` and `metadata.exchange.import` |
| `applyDisposition` | Verified Privacy or Legal instruction and an authorised operator, `metadata.disposition.execute` |
| `runTask`, `relayOutbox` | Metadata worker identity only, `metadata.worker.execute` |

### 4.12 Adapters Metadata supplies

| Function (`/server`) | For | Result |
|---|---|---|
| `bindMetadataScheduler(metadata, scheduler, scope)` | Scheduler `SchedulerService` | Registers the tasks of §4.14 and durable one-off dispatch |
| `createTermSearchSource(metadata)` | Search | `SearchSourceProvider` for source `metadata.terms`, collection `terms`, resource type `term`; filter fields `scheme`, `term`, `revision`, `kind`; canonical reference `{ owner: 'metadata', type: 'term', id }`; protected, with `disclose` |
| `createMetadataReportSource(metadata)` | Reporting | `ReportSource` for the summary measures; never facts beyond them |
| `createImportInspectionSource(metadata)` | Content Security | `{ registration: SourceRegistration; inspection: SourceInspectionPort }` over privately staged import bytes, for one grant, assessment and recipient; refused after cancellation or expiry |
| `createProcedureSource(metadata, workloadId)` | Workflow | `SourceBindingRegistration` with owner `metadata`, both scopes and actions `metadata.<GovernedOperation>`; `verifyRequirement` confirms the stored binding is current and asks `ProcedurePort.requirement` |
| `createExternalEvidenceDestination(metadata)` | Integrations | `EvidenceDeliveryV1.Destination` for operation `metadata.external-snapshot` version 1, calling `receiveExternalSnapshot`; `data` is `{ stream, version, digest, licence, format, payload }`, `payload` base64 within `max-import-bytes` |
| `createFederationSource(metadata)` | Federation | `FederationExchangeV1.SourceContribution` over public releases, typeId `metadata.term` version 1, whose fields are the CSV vocabulary columns of §4.7 |
| `createMetadataLocalisationSource(metadata)` | Localisation | `SourceOwnerPort` for namespace `metadata`; an accepted candidate becomes a draft term revision that a steward approves |

Search registration is made by the authorised composition through Search's `register` and `setState`. The source provider never calls Search. Other consumers (Publisher, Product, Course, Media, Content Editor, Page Builder, SEO) use `MetadataService` or `readSnapshot`; SEO receives only public labels and verified current assignments, with asserted or inferred origin, and the source owner alone confirms factual use.

### 4.13 Receiving ports and provider bindings

These shapes are Metadata's requirement, not the provider's API. The composition adapts them from the published operations below. The adapter maps vocabulary only, decides nothing and passes every refusal, pending or unknown answer through.

| Metadata port or operation | Provider operations used | Contract | Mapping |
|---|---|---|---|
| `ProcedurePort.requirement` | Policy `evaluatePolicy` | Policy 1 | `resolved` with a deny outcome is `denied`; otherwise `resolved` is `required` when `requiredProcedures` is not empty and `not-required` when it is; every other status is `unknown` |
| `ProcedurePort.open` | Workflow `requestApproval` | Workflow 1 | A `governed` admission by the Metadata workload: `action` is `metadata.<operation>`, `source` identifies the request, `requester` is the actor, and route, evaluation and requirements come from the Policy requirement |
| `ProcedurePort.outcome` | Workflow `getOutcome` | Workflow 1 | `approved` only for disposition `approved` with qualification `valid`, bound to the same operation, subject, digest and scope; `rejected`, `withdrawn` and `cancelled` are `refused`; open cases are `pending`; otherwise `unavailable` |
| `ConstraintPort.evaluate` | Privacy `resolveDisclosure`, `resolveRetention` | Privacy 1 | Composition supplies the registered processing activity and categories |
| `ConstraintPort.evaluate` | Legal Compliance `getQualifiedConstraints` | Legal Compliance 1 | A hold is `held`; `validUntil` is the end of the effective interval. With Privacy, the more restrictive answer wins |
| `AssessmentPort.assess` | Content Security `requestAssessment`, `getEligibility` | Content Security 1 | Stage `admission`, audience `private`, one material part, a `reference` inspection with the supplied grant; `eligible` only when `satisfied`, complete, `current` and without indicator. An accepted but unfinished assessment is `unknown` and is asked again. Policy and Privacy supply `applicabilityRef` and `disclosureRef` |
| `receiveExternalSnapshot` | Integrations `Destination.deliverEvidence`, `acknowledgeEvidence` | Integrations 1 | `createExternalEvidenceDestination` (§4.12): `accepted` once durably staged, `rejected` when invalid, `conflict` when one identity carries other content |
| `receiveExternalSnapshot` | Federation `readAcceptedProjections`, `checkEligibility`, `acknowledgeConsumerApplication` | Federation 1 | Eligible `metadata.term` projections are staged as one `csv` snapshot; withdrawn or ineligible items are omitted and mark affected mappings stale |
| `readSnapshot`, `readChanges` | Federation `registerSource`, `publishSourceChange` | Federation 1 | With `createFederationSource`; public released projections only |

A governed binding's `digest` is SHA-256 of Workflow's `canonicalSourceBytes` over `{ operation, scope, expectedRevision, request }`, and its `operationKey` is that digest, so an approval binds the consequential content rather than one command attempt. `subject` is the record the command changes, or the resource or scope it names when it creates one, with revision `expectedRevision`.

```ts
type ProcedureBinding = { operation: Code; subject: Ref; digest: string; actor: Id; scope: ScopeRef; operationKey: string }
interface ProcedurePort {                                   // Policy and Workflow
  requirement(input: ProcedureBinding): Promise<{ applicability: 'required' | 'not-required' | 'denied' | 'unknown'; policyRevisions: readonly Ref[]; validUntil: Instant }>
  open(input: ProcedureBinding & { requestId: Uuid }): Promise<{ disposition: 'opened' | 'not-required' | 'refused' | 'pending' | 'unavailable'; case?: Ref }>
  outcome(input: { binding: ProcedureBinding; evidence: readonly Ref[] }): Promise<{ disposition: 'approved' | 'refused' | 'pending' | 'unavailable'; proof?: Ref; validUntil?: Instant }>
}
interface ConstraintPort {                                  // Privacy and Legal Compliance
  evaluate(input: { subject: Ref; scope: ScopeRef; action: Code; purpose: Code; classification: Classification; at: Instant }): Promise<{
    result: 'permitted' | 'restricted' | 'held' | 'not-applicable' | 'unknown'; evidence: readonly Ref[]; retainUntil?: Instant; validUntil: Instant }>
}
interface AssessmentPort {                                  // Content Security
  assess(input: { scope: ScopeRef; subject: Ref; sha256: string; size: number; contentType: string; grant: { reference: Ref; expiresAt: Instant }; deadline: Instant }): Promise<{ outcome: 'eligible' | 'ineligible' | 'unknown'; decisionRef: Ref; validUntil: Instant }>
}
```

Only `required` with a current `approved` outcome, or `not-required`, lets a governed action proceed. Only `permitted` or established `not-applicable` lets a constrained action proceed. Only `eligible` admits a payload. Metadata holds no approval route, legal interpretation or scanner.

```ts
interface SemanticExecutionPort {                            // local, bounded, network-disabled
  describe(): Promise<{ engine: string; revision: string; profile: 'owl2-rl-v1'; shacl: 'core' }>
  validate(input: { asserted: Uint8Array; shapes: Uint8Array; limits: RunLimits; signal: AbortSignal }): Promise<EngineResult>
  infer(input: { asserted: Uint8Array; operation: 'closure' | 'consistency' | 'entailment'; statement?: GroundStatement; limits: RunLimits; signal: AbortSignal }): Promise<EngineResult>
}                                                            // datasets are canonical N-Quads
type EngineResult = {
  status: 'complete' | 'limit' | 'timed-out' | 'cancelled' | 'unsupported' | 'failed'
  consistency: 'consistent' | 'inconsistent' | 'unknown'; issues: readonly ValidationIssue[]
  derived: readonly { statement: GroundStatement; rule: Code; premises: readonly GroundStatement[] }[]
}
```

A provider is replaceable only if it meets the whole profile. A generic OWL reasoner is not evidence of conformance.

### 4.14 Events and tasks

Events are committed facts, published through the owner outbox and Message Queue. They grant nothing.

```ts
type MetadataEvent = {
  eventId: Uuid; source: 'metadata'; schemaVersion: 1; type: MetadataEventType
  aggregateId: Uuid; aggregateRevision: number; scope: ScopeRef; classification: Classification
  committedAt: Instant; sequence: string; correlationId: Uuid; causationId?: Uuid; payload: MetadataEventPayload
}
```

| Type | Trigger | Payload |
|---|---|---|
| `VocabularyChanged`, `TermChanged`, `RelationshipChanged` | Release, status, withdrawal | `{ schemeVersion, refs, change }` |
| `OntologyChanged` | Activation, withdrawal, retirement | `{ ontologyRevision, profile, refs, change }` |
| `ReasoningRunCompleted`, `ReasoningInvalidated` | Terminal run or invalidation | `{ runId, snapshotId, profile, state, reason?, completeness }` |
| `AssignmentChanged`, `AssignmentWithdrawn` | Proposal, decision, activation, withdrawal | `{ assignmentId?, proposalId?, sourceOwnerId, ownerRevision, terms, status }` |
| `MappingChanged`, `ShareChanged` | Approval, withdrawal, grant, revocation, expiry | `{ refs, revision, audience, change }` |
| `ImportCompleted`, `ExportCompleted` | Terminal job result | `{ jobId, state, counts? }` |
| `MetadataDispositionCompleted` | Restriction, erasure or hold outcome | `{ instruction, disposition, status, unresolvedCopies }` |

Payloads hold references only: no private labels, graphs, proofs or resource content. Delivery is at least once, ordered per aggregate, with no order across aggregates. Consumers deduplicate by `eventId`; the same ID with different content is quarantined. A gap or expired retention needs a new snapshot. Transport failure never changes the committed result.

`metadata.tasks` is `{ name, every, run }[]`: `metadata.jobs` (every minute, and on durable dispatch), `metadata.relay` (every minute), `metadata.reconcile` (every `reconcile-interval-seconds`), `metadata.expiry` (hourly, UTC). Runs have stable IDs and leases, never overlap per scope and family, and missed runs coalesce from the cursor. Shutdown stops admission, drains bounded commands, checkpoints and releases leases.

### 4.15 Errors

`metadataErrorCatalogue` is an Error Normalisation catalogue (`schemaVersion: 1`, `source: 'metadata'`). For suffix `x`: `code` and `messageKey` are `metadata.x`; `inputCode` is `X` upper-cased with hyphens as underscores. Retry is `conditional` where shown, otherwise `no`: correct the input, refresh revision or authority, or reconcile first. Outcome is `rejected` with nothing committed unless stated. Raw errors map to `internal` with no message, stack, SQL, IRI, proof or provider body.

| Suffix (`ErrorSuffix`) | Category | HTTP | Retry and meaning |
|---|---|---|---|
| `invalid-input`, `invalid-label`, `invalid-reference` | invalid | 400 | Malformed field; only an allowlisted field name is returned |
| `duplicate-code`, `ambiguous-term`, `taxonomy-cycle`, `relationship-conflict` | conflict | 409 | Correct the draft |
| `invalid-state`, `revision-conflict`, `idempotency-conflict`, `cursor-expired` | conflict | 409 | Conditional |
| `selection-invalid`, `shape-violation`, `invalid-datatype` | invalid | 400 | Issues returned separately |
| `unsupported-profile`, `unsupported-query`, `unsupported-format` | invalid | 400 | Use supported input |
| `ontology-inconsistent`, `dependency-invalidated`, `snapshot-stale` | conflict | 409 | Conditional after correction or recomputation |
| `unauthenticated` | unauthenticated | 401 | Authenticate |
| `forbidden`, `approval-required`, `assurance-required` | forbidden | 403 | Conditional on verified authority |
| `not-found` | not_found | 404 | Absent or concealed |
| `source-unavailable` | unavailable | 503 | Conditional |
| `source-revision-conflict` | conflict | 409 | Conditional |
| `source-ineligible` | forbidden | 403 | Refused by the owner |
| `import-invalid` | invalid | 400 | Correct and upload again |
| `mapping-conflict` | conflict | 409 | Review |
| `export-revoked` | forbidden | 403 | Re-authorise |
| `limit-exceeded` | invalid | 413 for size, otherwise 400 | Safe limit class |
| `capacity-exhausted` | throttled | 429 | Conditional, with retry-after when known |
| `dependency-unavailable`, `clock-untrusted`, `audit-unavailable`, `settings-invalid` | unavailable | 503 | Conditional after recovery |
| `execution-timeout` | unavailable | 503 | Run `timed-out`; conditional |
| `execution-cancelled` | conflict | 409 | Run `cancelled` |
| `execution-failed` | internal | 500 | Run `failed`; conditional |
| `commit-uncertain` | unavailable | 503 | Outcome `uncertain`; reconcile by key before retry |
| `internal` | internal | 500 | Outcome `unknown`; reconcile first |

### 4.16 Examples

Target usage. `call()` builds `{ event, correlationId, purpose }` from the host's verified request.

**Native vocabulary.**

```ts
const { service } = useMetadata<H3Event>()
const created = await service.createVocabulary(call(), { idempotencyKey, expectedRevision: 0, scope, vocabulary })
if (created.outcome !== 'committed') return created          // show it; do not assume success
await service.reviseTerm(call(), { idempotencyKey: termKey, expectedRevision: created.revision, id: created.value.ref.id, term })
```

**Source-held selection** (the owner stores it):

```ts
const check = await service.validateSelection(call(), { vocabularyId, schemeVersion, terms })
if (!check.ok || check.value.result !== 'valid') return refuse(check)
await courses.save(courseId, { terms: check.value.terms })   // the owner's own write and checks
```

**Metadata-held assignment** (the owner is a registered source):

```ts
const result = await service.assignTerms(call(), {
  idempotencyKey, expectedRevision: currentSetRevision, resource, terms, schemeVersion, mode: 'propose',
})
```

Upgrade: run `migrateMetadata`, then deploy; compatible releases need no application source change (§12).

## 5. Permissions

`metadataPermissions` are Authorisation declarations, owner `metadata`, revision 1. Authorisation names are `resource:action`; the table is the complete one-to-one mapping from this contract's names. All are tenant and installation scoped; none is guest eligible, delegable or owner-delegable except as Authorisation policy later declares. Only `metadata:read` is public eligible, for published projections.

| Contract name | Registered name | Risk, effect | Allows |
|---|---|---|---|
| `metadata.read` | `metadata:read` | low, view | View, browse and validate released terms, definitions and mappings; drafts also need the edit permission |
| `metadata.vocabulary.edit` | `metadata.vocabulary:edit` | medium, change | Create, edit, validate drafts |
| `metadata.vocabulary.release` | `metadata.vocabulary:release` | high, change | Release, deprecate, retire, withdraw |
| `metadata.ontology.edit` | `metadata.ontology:edit` | medium, change | Create, edit, validate drafts |
| `metadata.ontology.release` | `metadata.ontology:release` | high, change | Release and status changes |
| `metadata.reasoning.read` | `metadata.reasoning:read` | medium, view | Runs, queries, proofs, for every accessed dependency |
| `metadata.reasoning.run` | `metadata.reasoning:run` | medium, change | Start and cancel |
| `metadata.assignment.read` | `metadata.assignment:read` | medium, view | Sets and proposals |
| `metadata.assignment.write` | `metadata.assignment:write` | medium, change | Propose, assign, withdraw |
| `metadata.assignment.approve` | `metadata.assignment:approve` | high, change | Decide proposals |
| `metadata.mapping.edit` | `metadata.mapping:edit` | medium, change | Draft mappings |
| `metadata.mapping.approve` | `metadata.mapping:approve` | high, change | Approve, withdraw |
| `metadata.exchange.import` | `metadata.exchange:import` | high, change | Stage, review, commit |
| `metadata.exchange.export` | `metadata.exchange:export` | high, view | Prepare, read, revoke export; never implied by view |
| `metadata.share.manage` | `metadata.share:manage` | high, change | Grant, revoke, list shares |
| `metadata.history.read` | `metadata.history:read` | medium, view | Historical revisions, with current read rights |
| `metadata.settings.read` | `metadata.settings:read` | low, view | Effective settings |
| `metadata.settings.manage` | `metadata.settings:manage` | high, change | Change through Configuration |
| `metadata.operate.read` | `metadata.operate:read` | low, view | Safe health and queue status; no business data |
| `metadata.operate.manage` | `metadata.operate:manage` | high, change | Reconciliation, maintenance, source activation |
| `metadata.projection.read` | `metadata.projection:read` | medium, view | Registered service projections |
| `metadata.disposition.execute` | `metadata.disposition:execute` | critical, change | Verified restriction, erasure, hold |
| `metadata.worker.execute` | `metadata.worker:execute` | medium, change | Tasks, relay, source intake; service identities only |

High-risk interactive actions (public or shared release, bulk protected export, approval of shared mappings, authority changes, disposition, recovery) need phishing-resistant authentication within 5 minutes, bound to the exact revision and purpose, and an independent approver where policy requires. Service principals use narrow approved authority and never claim human assurance. Authority is rechecked at deferred execution and delivery. Unknown standing, context or decision denies.

## 6. Screens

Optional presentation, enabled by `metadata.presentation-enabled` with UI, Theme Manager and Help. Switch it off by leaving that setting `false`; the headless contract is unchanged. Base path `/metadata`; the host owns shell, route placement and navigation, and may add **Capabilities → Metadata** and a dashboard card.

| Path | Screen | Message and help family |
|---|---|---|
| `/metadata` | Dashboard: permitted counts, recent changes, stale or inconsistent alerts, jobs | `metadata.dashboard` |
| `/metadata/vocabularies` | Schemes, terms, hierarchy tree and table, draft diff, validation, release, replacement | `metadata.vocabularies` |
| `/metadata/ontologies` | Editor with graph and structured forms, findings, diff, release, withdrawal | `metadata.ontologies` |
| `/metadata/reasoning` | Snapshot and query, progress, cancel, asserted and inferred facts, proof graph and table | `metadata.reasoning` |
| `/metadata/assignments` | Source and resource, term picker, complete proposed diff, evidence, whole-proposal decision, bulk results | `metadata.assignments`, `metadata.selector` |
| `/metadata/exchange` | Upload, issues and conflicts, commit, mappings, export and download | `metadata.exchange` |
| `/metadata/history` | Revisions, shares, gaps, reconciliation | `metadata.history` |
| `/metadata/settings` | Effective values, sources, readiness | `metadata.settings` |

All eight are present when presentation is enabled. Components (Nuxt `#components`):

| Component | Props | Events |
|---|---|---|
| `<MetadataWorkspace>` | `scope: ScopeRef`, `basePath?: string` | none |
| `<MetadataTermSelector>` | `vocabularyId: Uuid`, `modelValue: readonly TermRef[]`, `schemeVersion?: number`, `multiple?: boolean` (true), `disabled?: boolean`, `resource?: MetadataResourceRef`, `purpose: Code`, `locale?: LanguageTag` | `update:modelValue`, `validation: AssignmentValidation`, `unavailable: MetadataError` |

The selector saves nothing. The owner saves owner-held selections through its own write, or calls `assignTerms` for Metadata-held ones, after `validateSelection`.

Every screen shows scope, breadcrumb, revision, as-of and coverage; bounded filters; and loading, empty, denied, unavailable, stale, conflict, pending, unknown and success states. A scope or authority change cancels queries and clears data before reauthorising. Destructive and approval actions show effect, scope, revision, dependencies and reason, with step-up where required. Conflicts keep draft edits and offer compare and reload. Queue, attempt, retry and expiry are shown separately.

WCAG 2.2 AA, keyboard and touch, 320–1920 CSS pixels and narrow containers, light, dark and high contrast, reduced motion, bidirectional text, announced status. Every graph has an equivalent tree or table; drawing is never the only way to content or actions. Long IRIs wrap. Theme Manager tokens and UI components only. Hidden labels, nodes, premises and counts never appear.

**Messages** use namespace `metadata` in root `i18n/`, initial `en-GB`: `title`, `description`, `field.*`, `action.*`, `state.*`, `validation.<suffix>`, `feedback.*`, `empty`, `unavailable`, `loading`, confirmation and accessible labels per family; `metadata.<suffix>` for every error; shared `metadata.common.*`. Parameters: safe field token, non-negative count or limit, revision, `durationMs`, locale and status tokens. No concatenated sentences. Term labels follow §4.3, never automatic translation.

**Help** is a Help contribution with source `metadata` in root `help/`, present even when headless. Topics: `metadata.dashboard`, `metadata.vocabularies`, `metadata.ontologies`, `metadata.reasoning`, `metadata.assignments`, `metadata.selector`, `metadata.exchange`, `metadata.history`, `metadata.settings`, `metadata.errors`.

## 7. Headless surface

Every screen action is an operation in §4.9. A consumer's own screen must: take scope from trusted host context and clear data on change; send the expected revision and a fresh idempotency key per intent, reusing it only to retry that intent; show `pending` and `uncertain` honestly and reconcile with `getCommandOutcome`; show coverage, staleness and truncation; show the whole proposed assignment diff before submission or decision; hide actions the caller cannot perform without revealing records; render labels and definitions as text, never HTML; offer exact lookup and browse when `searchTerms` is unavailable; and use native interrogation and export (CSV and JSON) without needing Reporting.

## 8. You will hit this

- Identifiers are opaque. Do not derive meaning, order, access or existence from them.
- Codes are lower-case `a-z 0-9 - _`, 1–64. Labels and codes are NFC. IRIs are preserved exactly.
- A `pending` result is not success.
- Direct activation of an assignment fails with `approval-required` when procedure applies.
- Editing a draft invalidates its validation; release needs a fresh one.
- Assignment reads return nothing if the source cannot be checked, even though records exist.
- A share does not let the recipient edit, or skip its own access decision.
- Release, export and disposition need step-up and sometimes a second person.
- Reasoning on more than 100000 asserted statements is refused, not truncated.
- `not-entailed` is not "false"; an empty partial result is not "none".
- `GET` filters go in `q` as JSON.
- Erasure de-identifies eligible text and may keep a non-identifying tombstone ID.

## 9. Security, privacy and information ownership

- Metadata is the sole writer of schema `metadata`. No other artefact reads it or holds a foreign key into it. Metadata reads no other owner's store.
- Every command and query, including history, completion, proofs, counts, status, export, tasks and callbacks, takes a server-side decision on each accessed object and premise, again at deferred delivery. Public access is explicit published projections only, never protected assignments.
- Tenants, groups and accounts are isolated in storage, indexes, queues, budgets, caches, errors and proofs. Membership or account choice alone grants nothing.
- All input, imports and provider results are untrusted: bounded parsing and execution, no external entity, remote context, network fetch, dynamic code or injection. The reasoner has no network, hard CPU, memory and time limits and removes temporary files.
- Least-privilege roles, parameterised access, row security, TLS and encryption at rest with approved key custody. No secrets in client code or configuration.
- Avoid personal data. Where a source proposes personal or sensitive terms, require established lawful purpose, minimisation and approved policy, or refuse. No profiling, person matching or sensitive-attribute inference.
- Restriction suppresses retrieval, inference, export and projections at once and notifies downstream owners; outstanding copies are reported, never claimed erased. Holds suspend destruction, not disclosure checks. Restored backups reapply restrictions before serving.
- Only public releases may be cached in process: keyed by installation, release, projection, language and audience, for at most 60 seconds, invalidated on change. Never cache decisions, proofs, eligibility, unapproved imports or private exports.

**Accountable evidence.** Audit definitions (`metadataAuditDefinitions`, source `metadata`, version 1) have types `metadata.audit.` + `vocabulary-release`, `term-status`, `relationship-release`, `ontology-release`, `ontology-withdrawal`, `mapping-decision`, `assignment-decision`, `assignment-withdrawal`, `share-grant`, `share-revoke`, `import-commit`, `export-prepare`, `export-download`, `protected-access`, `denied-sensitive-operation`, `reasoning-execution`, `settings-change`, `source-registration`, `reconciliation`, `disposition`, `recovery`. They carry actor, action, opaque target and revision, scope, times, correlation, authority and approval revision, outcome and reason code, never labels, proofs, payloads or personal detail. Intent commits with the change and before protected disclosure. Where independent custody is required, release or disclosure waits for it; a committed change keeps pending evidence and is never reported rolled back.

The definitions register with these values (names without the `metadata.audit.` prefix). Each has owner `metadata` and classification `internal`; the Audit deployment policy supplies retention class and policy reference.

| Definitions | Audit family | Risk | Capture tier |
|---|---|---|---|
| `vocabulary-release`, `relationship-release`, `term-status`, `ontology-release`, `ontology-withdrawal`, `settings-change` | 4 | high | `controlled` |
| `mapping-decision`, `assignment-decision` | 5 | high, medium | `controlled` |
| `share-grant`; `share-revoke` | 2 | high | `critical`; `controlled` |
| `export-prepare`, `protected-access`; `export-download` | 7 | high | `controlled`; `critical` |
| `import-commit`, `assignment-withdrawal` | 8 | medium | `controlled` |
| `disposition` | 8, 9 | critical | `critical` |
| `denied-sensitive-operation` | 11 | medium | `controlled` |
| `source-registration` | 12 | medium | `controlled` |
| `reasoning-execution`, `reconciliation` | 13 | low | `standard` |
| `recovery` | 13 | high | `critical` |

**Diagnostics.** `metadataLogDefinitions` codes `metadata.log.` + `validation-rejected`, `revision-conflict`, `snapshot-invalidated`, `retry-scheduled`, `readiness-changed` (info); `reasoner-limit`, `import-rejected`, `source-unavailable`, `event-gap`, `invalid-authority` (warn); `provider-unavailable`, `persistence-failure`, `audit-pending`, `worker-failure`, `unexpected-failure` (error); `recovery-required` (fatal). Safe context only, rate-limited. Diagnostic failure never reverses work.

## 10. Lifecycle, storage and recovery

Start-up validates roles, schema, contracts, settings, trusted time, engine profile, evidence, outbox and tasks. Only an empty authorised schema is initialised; inconsistent existing state needs restricted recovery. Affected operations are refused until ready. Probes expose no protected content.

PostgreSQL holds the only writable copy of each assertion. A graph projection (Apache AGE where verified) is optional, partitioned, rebuildable and never a consumer interface. Traversal and semantics do not depend on it.

Backup and restore keep facts, revisions, approvals, jobs, idempotency records and outbox. Derived closures may be rebuilt. Restore into an isolated target, verify, reapply current access, withdrawals and holds, and reconcile jobs and event positions before serving.

Retention follows §2, within lawful constraints and holds. Current meaning, required references, unsettled keys and unrelayed events are never expired.

## 11. Workload

On 4 vCPU and 8 GiB for application and worker, with 10 tenants, 100000 terms, 100000 assignments, 20 readers and 5 writers: 50-row page, 5-hop traversal and 100-term selection p95 ≤ 500 ms; simple command p95 ≤ 1 s at 5 per second; job admission p95 ≤ 1 s; a 10000-assertion closure with up to 100000 derived facts within 60 s and 512 MiB. Larger valid work completes within limits or ends explicitly incomplete. One scope cannot starve another. Recovery point ≤ 24 hours, recovery time ≤ 4 hours.

## 12. Compatibility and versioning

Contract version `1`. Additions old consumers can ignore (operations, optional inputs, response fields, event types, error suffixes) are compatible. Removing or retyping a member, route or event, tightening accepted input or changing meaning needs a new version, migration and notice of deprecation. Unknown contract, profile or event schema versions are refused, not guessed. Migrations preserve identifiers, meaning, restrictions and history. A new semantic profile is a new profile identifier. The UUID Generator binding in §16 is unchanged from its earlier publication.

## 13. Test substitutes

```ts
export declare function createMetadataSubstitute<E>(options: {
  installationId: Id; iam: IamPort<E>; time: TimePort; sources?: readonly MetadataSourcePort[]
  fixtures?: { vocabularies?: readonly Vocabulary[]; terms?: readonly Term[]; relationships?: readonly Relationship[]; ontologies?: readonly Ontology[] }
  reasoning?: (run: ReasoningRun) => EngineResult
}): Metadata<E> & { fail(operation: keyof MetadataService<E>, error: ErrorSuffix, times?: number): void; advance(milliseconds: number): void; events(): readonly MetadataEvent[] }
```

It is in memory, deterministic, refused when the process is in production, and cannot be passed where `environment: 'production'`. Until the package exists, a consumer may write its own substitute from this document. Any substitute must:

- enforce the `iam` decision on every operation, with denial, step-up and concealment as §4.15;
- isolate scopes and honour shares and revocation;
- implement the lifecycles of §§4.3–4.7, expected revisions, idempotency, cursors, limits and stale-proposal rules;
- recheck source ports and suppress on unknown;
- return `pending` for jobs and move them through the run states on `advance`;
- return `unsupported` or `unknown` for reasoning unless a result is scripted: a substitute never proves semantic conformance;
- emit events and allow every error, outage and uncertain outcome to be injected.

A substitute adds no operation, field or bypass, and is never operational evidence.

## 14. Consumer obligations and acceptance

Consumers pass trusted server context; never treat a reference, event or digest as access; treat `pending` and `uncertain` as not done; honour `validUntil`; store identifiers and revisions, not copies of authoritative assignments; keep source eligibility and final use; and resnapshot after a gap.

An implementation conforms when evidence shows, against this contract:

1. Every operation and route with normal, invalid, denied, conflicting and unavailable outcomes; every state, error, event, permission and task.
2. Multilingual multi-parent taxonomy; cycles refused; ambiguity; release, deprecation and replacement with history preserved.
3. Independent OWL 2 RL rule-family, datatype, SHACL, inconsistency, proof and canonicalisation fixtures, including blank-node relabelling and pathological inputs; no false completeness.
4. Real PostgreSQL 18 and a real bounded engine: rollback, isolation, restart, fencing, retries, interrupted jobs, backup and restore. No fixture fallback.
5. Source-held and Metadata-held assignment with a conforming independent source, including stale, competing and delayed cases.
6. Contextual discovery without leakage; hostile import; export revocation; disposition.
7. Security tests for every scope kind, sharing, step-up, inference leakage and untrusted time.
8. The workload of §11.
9. An independent consumer using only this document, one composition operation and at most 50 integration lines.
10. Enabled presentation meeting §6.

## 15. Open reconciliation

None prevents consuming this contract; each must be settled before the affected mode is enabled.

| Subject | Position |
|---|---|
| Workflow, Content Security, Integrations and Federation | Mapped to published operations (§4.13); Integrations and Federation publish scoped facets rather than complete contracts; joint conformance outstanding |
| Privacy and Legal Compliance | Mapped to published operations (§4.13); activity and subject registration and joint conformance outstanding |
| Audit | Definition values are declared in §9; retention class and policy reference come from the deployment's Audit policy |
| Search | `createTermSearchSource` needs joint conformance with Search's source contract |
| Publisher, Product, Course, SEO | Declare no Metadata dependency yet; adopt §4 when they do |
| Content Editor | Target selection and validation use MetadataService §4.9 (listTerms, resolveTerm, optional searchTerms, validateSelection; owner-held vs metadata-held assignments). Current owner revision and scope are mandatory; no reverse dependency. |
| Semantic engine | No engine is yet shown to meet `owl2-rl-v1` with proofs |
| Infrastructure | The Desktop ontology resource is a bounded development invocation, not a production service |

## 16. UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned identifiers. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

Metadata uses version 7.
