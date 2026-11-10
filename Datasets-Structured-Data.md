> Canonical version: [caifrazier.com/docs/atls/datasets/structured_data.html](https://caifrazier.com/docs/atls/datasets/structured_data.html)

# structured_data

- **Directory:** `structured_data/`
- **Key:** `pageId`
- **Presence by render mode:** raw ✓ · prerender ✓ · full ✓
- **Zod schema:** `StructuredDataDatasetRecordV1Schema`
- **JSON Schema:** [`structured_data.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/structured_data.v1.schema.json)

## Description


Schema.org and social markup. Schema: `cartographer-datasets.schema.ts` (`StructuredDataDatasetRecordV1Schema`). Key: `pageId`.
Present in raw, prerender, and full.

- `pageId` · `url` · `capturedAt`.
- `jsonLd[]`: `{ id, type, payload, source, graphPointer?, diagnosticIds?, validationIssues[] }`.
- `microdata[]`: `{ id, itemType, properties, source, diagnosticIds? }`.
- `rdfa[]`: `{ id, itemType, properties, source, diagnosticIds? }`.
- `openGraph[]` / `twitterCard[]`: `{ type, payload, source, validationIssues[] }`.
- `schemaTypes[]` — unique types found. `schemaTypeTree` — hierarchical type view.
- `summary`: `hasJsonLd`, `hasMicrodata`, `hasRdfa`, `hasOpenGraph`, `hasTwitterCard`, `itemCount`,
  `bytesTotal`, `truncated`.
- `validationIssues[]`: legacy extraction/parser issues. This field does not establish Schema.org validity.
- `captureIssues[]`: typed capture and syntax diagnostics with item ids, evidence plane, severity,
  certainty, and JSON Pointer path.
- `schemaOrgAudit`: non-destructive vocabulary audit output. It records the audit engine version,
  pinned Schema.org vocabulary version, source URL, release date, and SHA-256, outcome (`no_findings|findings|not_applicable`),
  coverage (`complete|partial|unavailable`), diagnostic counts, and typed diagnostics. Schema.org
  domains and ranges are treated as expected-use guidance, so mismatches are findings rather than
  grounds for discarding captured markup.

Archive contract validation checks this record's shape and reference integrity. It does not turn a
`schemaOrgAudit.outcome` into an archive-valid/archive-invalid verdict.

## Fields

Generated from `structured_data.v1.schema.json` (built from `StructuredDataDatasetRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `pageId` | `string` | required | Format `uuid`. |
| `url` | `string` | required | Format `uri`. |
| `jsonLd` | `object[]` | required |  |
| `jsonLd[].id` | `string` | optional | Non-empty. |
| `jsonLd[].type` | `string` | required |  |
| `jsonLd[].payload` | `record<string, JSON value>` | required |  |
| `jsonLd[].source` | `string` | required |  |
| `jsonLd[].validationIssues` | `string[]` | optional |  |
| `jsonLd[].graphPointer` | `string` | optional |  |
| `jsonLd[].diagnosticIds` | `string[]` | optional |  |
| `jsonLd[].rawText` | `string` | optional |  |
| `microdata` | `object[]` | required |  |
| `microdata[].id` | `string` | optional | Non-empty. |
| `microdata[].itemType` | `string` | required |  |
| `microdata[].properties` | `record<string, JSON value>` | required |  |
| `microdata[].source` | `string` | required |  |
| `microdata[].diagnosticIds` | `string[]` | optional |  |
| `rdfa` | `object[]` | optional |  |
| `rdfa[].id` | `string` | optional | Non-empty. |
| `rdfa[].itemType` | `string` | required |  |
| `rdfa[].properties` | `record<string, JSON value>` | required |  |
| `rdfa[].source` | `string` | required |  |
| `rdfa[].diagnosticIds` | `string[]` | optional |  |
| `openGraph` | `object[]` | required | Same shape as `jsonLd[]`. |
| `twitterCard` | `object[]` | required | Same shape as `jsonLd[]`. |
| `schemaTypes` | `string[]` | required |  |
| `schemaTypeTree` | `(JSON value)[] \| record<string, JSON value>` | required |  |
| `summary` | `object` | required |  |
| `summary.hasJsonLd` | `boolean` | required |  |
| `summary.hasMicrodata` | `boolean` | required |  |
| `summary.hasRdfa` | `boolean` | required |  |
| `summary.hasOpenGraph` | `boolean` | required |  |
| `summary.hasTwitterCard` | `boolean` | required |  |
| `summary.itemCount` | `integer` | required | Minimum 0. |
| `summary.bytesTotal` | `integer` | required | Minimum 0. |
| `summary.truncated` | `boolean` | required |  |
| `validationIssues` | `object[]` | required |  |
| `validationIssues[].type` | `enum` | required | One of `malformed_json`, `unknown_type`, `missing_required`. |
| `validationIssues[].message` | `string` | required |  |
| `validationIssues[].source` | `string` | required |  |
| `captureIssues` | `object[]` | optional |  |
| `captureIssues[].id` | `string` | required | Non-empty. |
| `captureIssues[].itemId` | `string` | required | Non-empty. |
| `captureIssues[].entityId` | `string` | optional | Non-empty. |
| `captureIssues[].plane` | `enum` | required | One of `capture`, `syntax`, `schema_org`, `consumer_profile`. |
| `captureIssues[].code` | `string` | required | Non-empty. |
| `captureIssues[].level` | `enum` | required | One of `error`, `warning`, `info`. |
| `captureIssues[].certainty` | `enum` | required | One of `definite`, `heuristic`. |
| `captureIssues[].path` | `string` | required |  |
| `captureIssues[].property` | `string` | optional |  |
| `captureIssues[].expectedTypes` | `string[]` | optional |  |
| `captureIssues[].actualKind` | `string` | optional |  |
| `captureIssues[].actualTypes` | `string[]` | optional |  |
| `captureIssues[].message` | `string` | required | Non-empty. |
| `schemaOrgAudit` | `object` | optional |  |
| `schemaOrgAudit.engineVersion` | `integer` | required | Greater than 0. |
| `schemaOrgAudit.vocabularyVersion` | `string` | required | Non-empty. |
| `schemaOrgAudit.vocabularySourceUrl` | `string` | required | Format `uri`. |
| `schemaOrgAudit.vocabularyReleasedAt` | `string` | required | Pattern `^\d{4}-\d{2}-\d{2}$`. |
| `schemaOrgAudit.vocabularySha256` | `string` | required | Pattern `^[a-f0-9]{64}$`. |
| `schemaOrgAudit.outcome` | `enum` | required | One of `no_findings`, `findings`, `not_applicable`. |
| `schemaOrgAudit.coverage` | `enum` | required | One of `complete`, `partial`, `unavailable`. |
| `schemaOrgAudit.diagnosticCounts` | `object` | required |  |
| `schemaOrgAudit.diagnosticCounts.error` | `integer` | required | Minimum 0. |
| `schemaOrgAudit.diagnosticCounts.warning` | `integer` | required | Minimum 0. |
| `schemaOrgAudit.diagnosticCounts.info` | `integer` | required | Minimum 0. |
| `schemaOrgAudit.diagnostics` | `object[]` | required | Same shape as `captureIssues[]`. |
| `capturedAt` | `string` | required | Format `date-time`. |
