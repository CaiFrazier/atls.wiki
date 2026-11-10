> Canonical version: [caifrazier.com/docs/atls/schemas/provenance.html](https://caifrazier.com/docs/atls/schemas/provenance.html)

# provenance.v1.jsonl.zst schema

- **Archive path:** `provenance.v1.jsonl.zst`
- **Zod schema:** `ProvenanceRecordV1Schema`
- **JSON Schema:** [`provenance.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/provenance.v1.schema.json)
- **Prose reference:** [Root metadata files: `provenance.v1.jsonl.zst`](Spec-Root-Files#provenancev1jsonlzst)

## Fields

Generated from `provenance.v1.schema.json` (built from `ProvenanceRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `datasetName` | `string` | required | Name of the dataset produced (e.g., "page_metadata.v1") |
| `producer` | `object` | required | Information about the producer application/module |
| `producer.app` | `string` | required | Application that produced this dataset (e.g., "cartographer") |
| `producer.version` | `string` | required | Version of the application (e.g., "1.0.0") |
| `producer.module` | `string` | optional | Specific module or extractor (e.g., "extractor-pages") |
| `createdAt` | `string` | required | ISO 8601 timestamp when dataset was created Format `date-time`. |
| `inputs` | `object[]` | required | Input datasets used (empty for initial extraction) |
| `inputs[].dataset` | `string` | required | Name of input dataset (e.g., "page_metadata.v1") |
| `inputs[].hashSha256` | `string` | required | SHA-256 hash of input dataset Pattern `^[a-f0-9]{64}$`. |
| `parameters` | `record<string, JSON value>` | required | Parameters used for production (e.g., {"mode": "full"}) |
| `output` | `object` | required | Metadata about the produced output |
| `output.recordCount` | `integer` | required | Number of records produced Minimum 0. |
| `output.hashSha256` | `string` | required | SHA-256 hash of output dataset Pattern `^[a-f0-9]{64}$`. |
