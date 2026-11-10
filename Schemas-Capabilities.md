> Canonical version: [caifrazier.com/docs/atls/schemas/capabilities.html](https://caifrazier.com/docs/atls/schemas/capabilities.html)

# capabilities.v1.json schema

- **Archive path:** `capabilities.v1.json`
- **Zod schema:** `AtlasCapabilitiesV1Schema`
- **JSON Schema:** [`capabilities.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/capabilities.v1.schema.json)
- **Prose reference:** [Root metadata files: `capabilities.v1.json`](Spec-Root-Files#capabilitiesv1json)

## Fields

Generated from `capabilities.v1.schema.json` (built from `AtlasCapabilitiesV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `version` | `"v1"` | required | Capabilities schema version |
| `capabilities` | `string[]` | required | List of capability strings (e.g., ["seo.core", "a11y.core"]) |
| `compatibility` | `object` | required | SDK compatibility requirements |
| `compatibility.minSdkVersion` | `string` | required | Minimum SDK version required to read this archive |
| `compatibility.breakingChanges` | `string[]` | required | List of breaking changes from previous versions |
| `seal` | `object` | optional | Reconciliation seal linking extractor declarations to dataset outcomes |
| `seal.extractors` | `object[]` | required | Extractor manifests that participated |
| `seal.extractors[].id` | `string` | required | Unique extractor identifier |
| `seal.extractors[].capabilities` | `string[]` | required | Capability strings this extractor contributes to |
| `seal.extractors[].datasets` | `string[]` | required | Dataset keys this extractor writes to |
| `seal.reconciliation` | `object` | required | Computed reconciliation of declared vs actual |
| `seal.reconciliation.declaredCapabilities` | `string[]` | required | Union of all extractor-declared capabilities |
| `seal.reconciliation.activeCapabilities` | `string[]` | required | Capabilities from extractors that actually ran |
| `seal.reconciliation.datasetsWithRecords` | `string[]` | required | Datasets that received at least one record |
| `seal.reconciliation.orphanedCapabilities` | `string[]` | required | Active capabilities whose datasets received no records |
| `seal.reconciliation.undeclaredDatasets` | `string[]` | required | Datasets with records not declared by any extractor |
| `seal.sealedAt` | `string` | required | ISO timestamp of seal computation Format `date-time`. |
