> Canonical version: [caifrazier.com/docs/atls/datasets/performance.html](https://caifrazier.com/docs/atls/datasets/performance.html)

# performance

- **Directory:** `performance/`
- **Key:** `pageId`
- **Presence by render mode:** raw — · prerender ✓ · full ✓
- **Zod schema:** `PerformanceDatasetRecordV1Schema`
- **JSON Schema:** [`performance.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/performance.v1.schema.json)

## Description


Resource timing and lab metrics. Schema: `PerformanceDatasetRecordV1Schema`. Key:
`pageId`. Present in prerender/full.

- `pageId` · `url` · `capturedAt`.
- `labMetrics` (record), `renderHealth` (FCP/LCP/CLS/TTI etc).
- `resources[]`: `{ url, type, status, contentType, timing, size, cached }`.
- `summary`: `totalRequests`, `totalBytes`, `totalDuration`, `breakdown` (by type),
  `cachedRequests`, `uncachedRequests`, `failedRequests`.
- `_meta.fieldOrigins`.

## Fields

Generated from `performance.v1.schema.json` (built from `PerformanceDatasetRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `pageId` | `string` | required | Format `uuid`. |
| `url` | `string` | required | Format `uri`. |
| `labMetrics` | `record<string, JSON value>` | optional |  |
| `resources` | `object[]` | optional |  |
| `resources[].url` | `string` | required |  |
| `resources[].type` | `string` | optional |  |
| `resources[].status` | `integer` | optional |  |
| `resources[].contentType` | `string` | optional |  |
| `resources[].timing` | `record<string, JSON value>` | optional |  |
| `resources[].size` | `record<string, JSON value>` | optional |  |
| `resources[].cached` | `boolean` | optional |  |
| `summary` | `object` | required | Extra keys allowed (passthrough). |
| `summary.totalRequests` | `integer` | required | Minimum 0. |
| `summary.totalBytes` | `integer` | required | Minimum 0. |
| `summary.totalDuration` | `number` | required | Minimum 0. |
| `summary.breakdown` | `record<string, JSON value>` | required |  |
| `summary.cachedRequests` | `integer` | optional | Minimum 0. |
| `summary.uncachedRequests` | `integer` | optional | Minimum 0. |
| `summary.failedRequests` | `integer` | optional | Minimum 0. |
| `renderHealth` | `record<string, JSON value>` | required |  |
| `capturedAt` | `string` | required | Format `date-time`. |
| `_meta` | `object` | optional |  |
| `_meta.fieldOrigins` | `record<string, enum>` | required |  |
