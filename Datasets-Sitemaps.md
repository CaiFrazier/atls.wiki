> Canonical version: [caifrazier.com/docs/atls/datasets/sitemaps.html](https://caifrazier.com/docs/atls/datasets/sitemaps.html)

# sitemaps

- **Directory:** `sitemaps/`
- **Key:** `sitemapId`
- **Presence by render mode:** raw ✓* · prerender ✓* · full ✓*
- **Zod schema:** `SitemapDatasetRecordV1Schema`
- **JSON Schema:** [`sitemaps.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/sitemaps.v1.schema.json)

`*` pruned/written only when records exist · `†` built at finalization under default replay tier · `opt` the dataset is optional and may be absent. The matrix is producer guidance, not a validity rule. See [Presence by render mode](Datasets#presence-by-render-mode).

## Description


Sitemap discovery. Schema: `SitemapDatasetRecordV1Schema`. Key: `sitemapId` (`z.string()`, not a
UUID check). Carries `crawlId`, not `pageId`. The reference producer writes this only when
sitemaps were discovered.

- `sitemapId` · `crawlId` · `url` · `fetchedAt` · `httpStatus` · `contentType`.
- `isIndex`, `entriesFound`, `entriesEnqueued`, `parseWarning`, `parseError` (nullable),
  `depth`, `referencedBy` (nullable parent sitemap URL).
- `truncated` (optional, B4 / schemaVersion `2026-07-16`): `true` when a discovery cap stopped this
  sitemap's entries from all being processed. Absent on older archives — treat as *unknown*, not
  `false`.

## Fields

Generated from `sitemaps.v1.schema.json` (built from `SitemapDatasetRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `sitemapId` | `string` | required |  |
| `crawlId` | `string` | required |  |
| `url` | `string` | required | Format `uri`. |
| `fetchedAt` | `string` | required | Format `date-time`. |
| `httpStatus` | `integer` | required |  |
| `contentType` | `string` | required |  |
| `isIndex` | `boolean` | required |  |
| `entriesFound` | `integer` | required | Minimum 0. |
| `entriesEnqueued` | `integer` | required | Minimum 0. |
| `parseWarning` | `boolean` | required |  |
| `parseError` | `string \| null` | required |  |
| `depth` | `integer` | required | Minimum 0. |
| `referencedBy` | `string \| null` | required | Format `uri`. |
| `truncated` | `boolean` | optional |  |
