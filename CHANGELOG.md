# Changelog

## 2026-12-24

- Added `requestApproval` and the `ProcedurePort.open` member, so a governed command can obtain its Workflow approval. The assessment port now names the staged material and grant in place of raw bytes. Both change the unimplemented target only.
- Provider bindings now follow the published Policy, Workflow, Content Security, Integrations and Federation contracts, with adapters for the procedure source, evidence delivery and federation source. Audit definition values declared. Federation contract `^1`.
- Provider bindings named for Policy, Workflow, Privacy, Legal Compliance, Content Security, Integrations and Federation, with an import inspection source for Content Security.
- Target contract `1.0.0-target` for the whole Metadata capability, replacing the earlier dependency-only note. The UUID Generator binding is unchanged.
- Capability, infrastructure and toolchain declarations.
- README, resources register and shared repository configuration.
