# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## Metadata design and dependencies

Normative. Provider contracts govern their own interfaces.

| Entry | Governs | Verified reference |
|---|---|---|
| Metadata conceptual design | Intent, ownership, information model and acceptance | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/metadata/capability-record.md) |
| Capability Standard | Repository files and declarations | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| Authentication contract | Authentication assertion | [CONTRACT.md](https://github.com/nuxt-layers/authentication/blob/master/CONTRACT.md) |
| Identity contract | Standing query | [CONTRACT.md](https://github.com/nuxt-layers/identity/blob/master/CONTRACT.md) |
| Authorisation contract | Access decision, scope and permission declarations | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md) |
| Clock contract | Current time | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| UUID Generator contract | Identifier generation | [CONTRACT.md](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md) |
| Cryptographic contract | Content digests | [CONTRACT.md](https://github.com/nuxt-layers/cryptographic/blob/master/CONTRACT.md) |
| Error Normalisation contract | Error projection | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| Audit contract | Evidence intake | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) |
| Logging contract | Diagnostic intake | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) |
| Configuration contract | Effective settings | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) |
| Message Queue contract | Message handoff | [CONTRACT.md](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md) |
| Scheduler contract | Scheduled work | [CONTRACT.md](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md) |
| Policy contract | Policy evaluation | [CONTRACT.md](https://github.com/nuxt-layers/policy/blob/master/CONTRACT.md) |
| Workflow contract | Approval outcomes | [CONTRACT.md](https://github.com/nuxt-layers/workflow/blob/master/CONTRACT.md) |
| Privacy contract | Disclosure and retention constraints | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) |
| Legal Compliance contract | Qualified constraints | [CONTRACT.md](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) |
| Content Security contract | Content assessment | [CONTRACT.md](https://github.com/nuxt-layers/content-security/blob/master/CONTRACT.md) |
| Search contract | Term search | [CONTRACT.md](https://github.com/nuxt-layers/search/blob/master/CONTRACT.md) |
| Reporting contract | Report sources | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) |
| Localisation contract | Translation handoff | [CONTRACT.md](https://github.com/nuxt-layers/localisation/blob/master/CONTRACT.md) |
| Observability contract | Operational signals | [CONTRACT.md](https://github.com/nuxt-layers/observability/blob/master/CONTRACT.md) |
| Integrations contract | Provider operations | [CONTRACT.md](https://github.com/nuxt-layers/integrations/blob/master/CONTRACT.md) |
| Federation contract | External identity and exchange trust | [CONTRACT.md](https://github.com/nuxt-layers/federation/blob/master/CONTRACT.md) |
| UI contract | Components | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |
| Theme Manager contract | Effective theme | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| Help contract | Contextual help | [CONTRACT.md](https://github.com/nuxt-layers/help/blob/master/CONTRACT.md) |

## Standards

Normative where the contract applies them.

| Entry | Governs | Verified reference |
|---|---|---|
| OWL 2 Profiles | The `owl2-rl-v1` profile | [OWL 2 Profiles](https://www.w3.org/TR/2012/REC-owl2-profiles-20121211/) |
| OWL 2 Overview | Ontology language and semantics | [OWL 2 Overview](https://www.w3.org/TR/2012/REC-owl2-overview-20121211/) |
| RDF 1.1 Concepts | Graph model | [RDF 1.1 Concepts](https://www.w3.org/TR/2014/REC-rdf11-concepts-20140225/) |
| RDF Dataset Canonicalization 1.0 | Graph digests | [RDF Dataset Canonicalization 1.0](https://www.w3.org/TR/2024/REC-rdf-canon-20240521/) |
| SHACL | Shape validation, Core only | [SHACL](https://www.w3.org/TR/2017/REC-shacl-20170720/) |
| SPARQL 1.1 | Query semantics | [SPARQL 1.1](https://www.w3.org/TR/2013/REC-sparql11-query-20130321/) |
| SKOS | Vocabulary and mapping interchange | [SKOS](https://www.w3.org/TR/2009/REC-skos-reference-20090818/) |
| PROV-O | Provenance | [PROV-O](https://www.w3.org/TR/2013/REC-prov-o-20130430/) |
| JSON-LD 1.1 | Interchange | [JSON-LD 1.1](https://www.w3.org/TR/2020/REC-json-ld11-20200716/) |
| WCAG 2.2 | Accessibility, level AA | [WCAG 2.2](https://www.w3.org/TR/2024/REC-WCAG22-20241212/) |
| BCP 47 | Language tags | [BCP 47](https://www.rfc-editor.org/info/rfc5646/) |
| RFC 3339 | Timestamps | [RFC 3339](https://www.rfc-editor.org/info/rfc3339/) |
| RFC 9457 | HTTP problem details | [RFC 9457](https://www.rfc-editor.org/info/rfc9457/) |

## Candidate components

Informative. None is adopted or shown to conform.

| Entry | Possible use | Verified reference |
|---|---|---|
| Apache Jena | Local bounded semantic execution | [apache/jena](https://github.com/apache/jena) |
| Apache AGE | Optional graph projection | [apache/age](https://github.com/apache/age) |
