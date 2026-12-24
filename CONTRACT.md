# Metadata — UUID Generator dependency facet

**Status:** Target dependency facet only; not a complete artefact public contract, implementation or release. The respective approved conceptual design remains authoritative (architecture repository, `docs/capabilities/metadata/capability-record.md`). Other public interfaces are outside this scoped reconciliation.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned identifiers. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.


## Editorial selection and assignment facet — target compatibility 1

The approved [Metadata design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/metadata/capability-record.md) owns vocabulary and assignment semantics. This scoped additive facet enables Content Editor and other source forms, without claiming completeness of unrelated Metadata operations or implemented availability. The UUID Generator binding above is unchanged. No Metadata dependency on a source's editor. Version 1 requires a compatible Metadata service supplied by its own authorised server composition. A source may mount the Metadata-owned selector without importing private implementation or creating an independent vocabulary store.

All calls below use current trusted server event, purpose, scope, correlation, and current IAM decision; browser-supplied scope is a requested resource only. No cross-scope implied share; no caller or authority in request body. Bounded data and closed records, opaque source refs, exact revision and no implicit term replacement. All declarations in code blocks are target public types exported under the `MetadataEditorial` namespace at `@nuxt-layers/metadata/contracts`. No current export is removed.

```ts
type Id = string
type Uuid = string
type Instant = string
type Code = string
type Iri = string
type LanguageTag = string
type ScopeRef =
  | { installationId: Id; domain: 2; kind: 'installation' }
  | { installationId: Id; domain: 3; kind: 'tenant'; tenantId: Id; groupId: Id }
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
type ErrorSuffix = 'invalid-input' | 'invalid-label' | 'invalid-reference' | 'duplicate-code' | 'ambiguous-term' | 'taxonomy-cycle' | 'relationship-conflict' | 'invalid-state' | 'revision-conflict' | 'idempotency-conflict' | 'cursor-expired' | 'selection-invalid' | 'shape-violation' | 'invalid-datatype' | 'unsupported-profile' | 'unsupported-query' | 'unsupported-format' | 'ontology-inconsistent' | 'dependency-invalidated' | 'snapshot-stale' | 'unauthenticated' | 'forbidden' | 'approval-required' | 'assurance-required' | 'not-found' | 'source-unavailable' | 'source-revision-conflict' | 'source-ineligible' | 'import-invalid' | 'mapping-conflict' | 'export-revoked' | 'limit-exceeded' | 'capacity-exhausted' | 'dependency-unavailable' | 'clock-untrusted' | 'audit-unavailable' | 'settings-invalid' | 'execution-timeout' | 'execution-cancelled' | 'execution-failed' | 'commit-uncertain' | 'internal'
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

Scope is immutable. Use canonical UUID, BCP 47 language, UTC timestamp, bounded source-issued IDs and codes. Records are from Metadata, not user-provided authority. Revisions are positive safe integers; expectedRevision 0 only creates a set. Reject mismatched or malformed values, unknown fields and nonfinite data.

### Vocabularies, terms and relationships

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
- `related` is symmetric and not transitive by default. Links between vocabularies are mappings (other Metadata contract facets). No link conveys authority.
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


### Assignments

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


### Consuming operations

```ts
interface MetadataEditorialService<E> {
  getCommandOutcome(call: Call<E>, input: { idempotencyKey: string }): Promise<CommandResult<AssignmentCommandValue | AssignmentProposal>>
  listTerms(call: Call<E>, input: ListInput<LifecycleStatus> & { id: Uuid }): Promise<QueryResult<Page<Term>>>
  resolveTerm(call: Call<E>, input: { vocabularyId: Uuid; by: { id: Uuid } | { iri: Iri } | { code: Code } | { label: string }; locale?: LanguageTag; revision?: number }): Promise<QueryResult<TermResolution>>
  searchTerms(call: Call<E>, input: { scope: ScopeRef; vocabularyIds: readonly Uuid[]; text: string; locale: LanguageTag; selectionPurpose?: Code; pageSize?: number; cursor?: string }): Promise<QueryResult<Page<TermCandidate> & { freshAt: Instant }>>
  traverseTerms(call: Call<E>, input: { start: readonly Uuid[]; predicates: readonly Predicate[]; direction: 'broader' | 'narrower' | 'any'; depth: number; revision?: number; limit?: number }): Promise<QueryResult<Page<TermPath>>>
  validateSelection(call: Call<E>, input: { terms: readonly TermRef[]; vocabularyId: Uuid; schemeVersion: number; purpose?: Code; rules?: Partial<SelectionRules>; resource?: MetadataResourceRef }): Promise<QueryResult<AssignmentValidation>>
  listAssignments(call: Call<E>, input: ListInput & { resource?: MetadataResourceRef; termId?: Uuid; history?: boolean }): Promise<QueryResult<Page<Assignment> & { setRevision?: number }>>
  getAssignmentSet(call: Call<E>, input: { setId: Uuid } | { resource: MetadataResourceRef }): Promise<QueryResult<AssignmentSet>>
  listAssignmentProposals(call: Call<E>, input: ListInput<AssignmentProposal['state']> & { resource?: MetadataResourceRef }): Promise<QueryResult<Page<AssignmentProposal>>>
  getAssignmentProposal(call: Call<E>, input: { proposalId: Uuid; revision?: number }): Promise<QueryResult<AssignmentProposalView>>
  assignTerms(call: Call<E>, input: Command & { resource: MetadataResourceRef; terms: readonly TermRef[]; schemeVersion: number; mode: 'propose' | 'activate'; origin?: AssignmentOrigin; approval?: readonly Ref[] }): Promise<CommandResult<AssignmentCommandValue>>
  decideAssignment(call: Call<E>, input: Command & { proposalId: Uuid; expectedSetRevision: number; ownerRevision: string; decision: 'approve' | 'reject'; approval?: readonly Ref[] }): Promise<CommandResult<AssignmentProposal>>   // expectedRevision = proposal revision
  withdrawAssignmentProposal(call: Call<E>, input: Command & { proposalId: Uuid }): Promise<CommandResult<AssignmentProposal>>
  withdrawAssignment(call: Call<E>, input: Command & { assignmentId: Uuid; ownerRevision: string }): Promise<CommandResult<AssignmentCommandValue>>   // expectedRevision = set revision
}
```

The full Metadata service will expose these matching methods, not a second service with independent state. Source forms receive the source-registered eligible vocabularies, purpose and current source ref/revision from their owner. For owner-held selection, choose and validate the term set then return only the approved refs to the source form; source owner performs authoritative write and revalidates. For metadata-held, use the Metadata command with current expected set revision and approved procedure; the selector shows actual receipts. No automatic commit in a picker.

| Method | HTTP relative to /api/metadata/v1 | Permission (Metadata vocabulary) |
|---|---|---|
| listTerms | GET /vocabularies/{id}/terms | read |
| resolveTerm | POST /terms/resolve | read |
| searchTerms | POST /terms/search | read and Search query authority |
| traverseTerms | POST /terms/traverse | read |
| validateSelection | POST /selections/validate | read; assignment.write if resource given |
| listAssignments | GET /assignments | assignment.read |
| getAssignmentSet | GET /assignment-sets/{id} or GET /assignment-sets/by-resource with resource | assignment.read |
| listAssignmentProposals | GET /assignment-proposals | assignment.read |
| getAssignmentProposal | GET /assignment-proposals/{proposalId} | assignment.read |
| assignTerms | POST /assignments | assignment.write |
| decideAssignment | POST /assignment-proposals/{proposalId}/decision | assignment.approve and procedure |
| withdrawAssignmentProposal | POST /assignment-proposals/{proposalId}/withdraw | assignment.write |
| withdrawAssignment | POST /assignments/{assignmentId}/withdraw | assignment.write |

Source paths and names are design-level; server service receives typed input; HTTP JSON body contains only input minus path IDs, GET inputs other than path IDs supplied in one q parameter holding URL-encoded strict JSON, event/correlation/purpose bound server-side. HTTP result maps QueryResult and CommandResult to safe responses, 200 reads/confirmed, 201 new record, 202 pending, 400 invalid, 401 unauthenticated, 403 denied, concealed 404, 409 stale or conflict, 413 size limit, 429 throttled, 500 internal, 503 unavailable/uncertain. The stable source errors must preserve category and outcome, not manufacture approvals. `getCommandOutcome(call, { idempotencyKey }): Promise<CommandResult<AssignmentCommandValue | AssignmentProposal>>` is GET /commands/{key} with originating permission, reauthorised; missing disposition remains uncertain. Access, policy and source checks are current at every read/write, including direct invocation; time bound 5 seconds owner reads and 10-second commands. Same-key same input returns authorised original outcome; different input conflicts. Opaque cursors expire within 15 minutes; scope, query and authority changes invalidate cursor. Cancel before commit has no effect, after commit reconcile. No misleading completeness. Search is optional, limited to 512 characters, 20 terms and 100/page, explicitly registered eligible vocabularies, and current source revalidation; when absent, use exact resolve/browse without claiming relevance search. No write on unknown validation.

The source may select Metadata's contextual selector as a registered provider view, with source resource, scope, allowed vocabulary refs, purpose, and current selected TermRef values. The view returns an authorised candidate set and AssignmentValidation or confirmed assignment command value; cancellation has no mutation. Metadata owns its selector and IAM checks. Editor never calls private API, grants access, creates independent assignments or treats selection as authority. Production activation requires accepted compatible provider implementation, not a mock. 

### Source error vocabulary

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

