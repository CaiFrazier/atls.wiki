> Canonical version: [caifrazier.com/docs/atls/datasets/sitemap_urls.html](https://caifrazier.com/docs/atls/datasets/sitemap_urls.html)

# sitemap_urls

- **Directory:** `sitemap_urls/`
- **Key:** `loc`
- **Presence by render mode:** raw ✓* · prerender ✓* · full ✓*
- **Zod schema:** `SitemapUrlDatasetRecordV1Schema`
- **JSON Schema:** [`sitemap_urls.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/sitemap_urls.v1.schema.json)

`*` pruned/written only when records exist · `†` built at finalization under default replay tier · `opt` the dataset is optional and may be absent. The matrix is producer guidance, not a validity rule. See [Presence by render mode](Datasets#presence-by-render-mode).

## Description


Per-URL sitemap entries (B4 / schemaVersion `2026-07-16`). One record per `<url>` in a non-index
sitemap, preserving the per-entry metadata the crawl parses. Schema:
`cartographer-datasets.schema.ts` (`SitemapUrlDatasetRecordV1Schema`). Carries `crawlId`, not
`pageId`. Written only when a sitemap declared URLs. Reader: `atlas.readers.sitemapUrls()`.

- `crawlId` · `sourceSitemapUrl` (the sitemap file that declared this URL) · `loc` (raw `<loc>`).
- `normalizedUrl` (nullable — `null` when the URL was filtered out of scope by crawl policy).
- `lastmod`, `changefreq`, `priority` (all nullable — as declared).
- `enqueued`: the engine accepted the URL into the frontier as a new entry. Not a crawl-outcome
  claim; join `normalizedUrl` to the pages actually captured to classify missing-from-crawl.

The crawl-level rollup is `manifest.sitemapCoverage` (`absent`|`failed`|`partial`|`complete`).

## Fields

Generated from `sitemap_urls.v1.schema.json` (built from `SitemapUrlDatasetRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `crawlId` | `string` | required |  |
| `sourceSitemapUrl` | `string` | required | Format `uri`. |
| `loc` | `string` | required |  |
| `normalizedUrl` | `string \| null` | required |  |
| `lastmod` | `string \| null` | required |  |
| `changefreq` | `string \| null` | required |  |
| `priority` | `string \| null` | required |  |
| `enqueued` | `boolean` | required |  |
