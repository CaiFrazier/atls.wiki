> Canonical version: [caifrazier.com/docs/atls/datasets/pipeline_failures.html](https://caifrazier.com/docs/atls/datasets/pipeline_failures.html)

# pipeline_failures

- **Directory:** `pipeline_failures/`
- **Key:** `pageId?`
- **Presence by render mode:** raw ✓ · prerender ✓ · full ✓
- **Zod schema:** `PipelineFailureRecordV1Schema`
- **JSON Schema:** [`pipeline_failures.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/pipeline_failures.v1.schema.json)

## Description


Shared section: **pipeline_failures / pipeline_alerts**.

Hard failures and non-fatal alerts. Schema: `PipelineFailureRecordV1Schema`
(`pipeline_alerts` is the same shape). `pageId` is an optional UUID: fetch and render failures
can happen before a page id exists. Join by `url`, and by `pageId` when it is present.

- `pageId` (optional UUID) · `url` · `origin` · `hostname` · `occurredAt` · `phase`
  (`fetch`|`render`|`extract`|`write`).
- `code`, `message` (required), `stack`, `details` (nullable record).

## Fields

Generated from `pipeline_failures.v1.schema.json` (built from `PipelineFailureRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `pageId` | `string` | optional | Format `uuid`. |
| `url` | `string` | required |  |
| `origin` | `string` | required |  |
| `hostname` | `string` | required |  |
| `occurredAt` | `string` | required | Format `date-time`. |
| `phase` | `enum` | required | One of `fetch`, `render`, `extract`, `write`. |
| `code` | `string` | optional |  |
| `message` | `string` | required |  |
| `stack` | `string` | optional |  |
| `details` | `record<string, JSON value> \| null` | optional |  |
