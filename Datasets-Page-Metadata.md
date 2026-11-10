> Canonical version: [caifrazier.com/docs/atls/datasets/page_metadata.html](https://caifrazier.com/docs/atls/datasets/page_metadata.html)

# page_metadata

- **Directory:** `page_metadata/`
- **Key:** `pageId`
- **Presence by render mode:** raw ✓ · prerender ✓ · full ✓
- **Zod schema:** `PageMetadataRecordV1Schema`
- **JSON Schema:** [`page_metadata.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/page_metadata.v1.schema.json)

## Description


On-page SEO signals. Schema: `PageMetadataDatasetRecordV1Schema`. Key: `pageId` (`z.string().uuid()`).

- `pageId` · `url` · `capturedAt` (ISO 8601) — root. `capturedAt` is required. `url` is the
  final URL after redirects. Identity for `urlKey` uses `normalizeUrl` of this URL. See
  [url-identity.md](Spec-URL-Identity).
- `core` (object): `title`, `titleLength`, `metaDescription`, `descriptionLength`, `h1`,
  `canonicalTag`, `canonicalResolved`, `language`, `charset`, `favicon`, `viewport`, `themeColor`,
  `generator`. `canonicalTag` is the raw authored value. `canonicalResolved` is that href resolved
  to an absolute URL. `core` is `passthrough` — extra keys may appear.
- `indexing` (object): `robotsMeta` (raw `<meta robots>`), `xRobotsTag` (raw header), and
  `robotsDirectives` — a **nested boolean object**: `noindex`, `nofollow`, `noarchive`,
  `nosnippet`, `noimageindex`, plus `unavailableAfter` (string date).
- `social` (object): `openGraph` (string map), `twitterCard` (string map). Both are required when
  `social` is present, and `social` itself is required.
- `resourceHints` (object, optional): `preload`, `prefetch`, `preconnect`, `dnsPrefetch` — each an
  array of URL strings.
- `media` (object, optional): `screenshots` (`desktop`, `mobile`, `desktopFullPage`,
  `mobileFullPage`, each a plain string or a tiled object `{ tiles[].src, totalWidth, totalHeight }`)
  and `favicon` (blob path). A tile `src` that is a blob ref may use either spelling.
- `capture_degraded` (optional boolean) and `degraded_reason` (optional string). These two names
  are snake_case on this otherwise camelCase record.
- `limits` (object, optional): `requestsCapped`, `maxRequestsPerPage`, `bytesCapped`,
  `maxBytesPerPage`, `assetsTruncated`, `maxAssetsPerPage`, `structuredDataTruncated`,
  `maxStructuredDataItems`, `totalRequests`, `totalBytes`.

## Fields

Generated from `page_metadata.v1.schema.json` (built from `PageMetadataRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `pageId` | `string` | required | Format `uuid`. |
| `url` | `string` | required | Format `uri`. |
| `core` | `object` | required | Extra keys allowed (passthrough). |
| `core.title` | `string` | optional |  |
| `core.titleLength` | `integer` | optional | Minimum 0. |
| `core.metaDescription` | `string` | optional |  |
| `core.descriptionLength` | `integer` | optional | Minimum 0. |
| `core.h1` | `string` | optional |  |
| `core.canonicalTag` | `string` | optional |  |
| `core.canonicalResolved` | `string` | optional |  |
| `core.language` | `string` | optional |  |
| `core.charset` | `string` | optional |  |
| `core.favicon` | `string` | optional |  |
| `core.viewport` | `string` | optional |  |
| `core.themeColor` | `string` | optional |  |
| `core.generator` | `string` | optional |  |
| `indexing` | `object` | required | Extra keys allowed (passthrough). |
| `indexing.robotsMeta` | `string` | optional |  |
| `indexing.xRobotsTag` | `string` | optional |  |
| `indexing.robotsDirectives` | `object` | optional |  |
| `indexing.robotsDirectives.noindex` | `boolean` | optional |  |
| `indexing.robotsDirectives.nofollow` | `boolean` | optional |  |
| `indexing.robotsDirectives.noarchive` | `boolean` | optional |  |
| `indexing.robotsDirectives.nosnippet` | `boolean` | optional |  |
| `indexing.robotsDirectives.noimageindex` | `boolean` | optional |  |
| `indexing.robotsDirectives.unavailableAfter` | `string` | optional |  |
| `social` | `object` | required |  |
| `social.openGraph` | `record<string, string \| null>` | required |  |
| `social.twitterCard` | `record<string, string \| null>` | required | Same shape as `social.openGraph`. |
| `resourceHints` | `object` | optional |  |
| `resourceHints.preload` | `string[]` | optional |  |
| `resourceHints.prefetch` | `string[]` | optional |  |
| `resourceHints.preconnect` | `string[]` | optional |  |
| `resourceHints.dnsPrefetch` | `string[]` | optional |  |
| `media` | `object` | optional |  |
| `media.screenshots` | `object` | optional |  |
| `media.screenshots.desktop` | `string \| object` | optional |  |
| `media.screenshots.desktop.src` | `string` | optional |  |
| `media.screenshots.desktop.tiles` | `object[]` | optional |  |
| `media.screenshots.desktop.tiles[].src` | `string` | required | Non-empty. |
| `media.screenshots.desktop.tiles[].height` | `number` | required | Minimum 0. |
| `media.screenshots.desktop.tiles[].width` | `number` | required | Minimum 0. |
| `media.screenshots.desktop.tiles[].y` | `number` | required | Minimum 0. |
| `media.screenshots.desktop.tiles[].path` | `string` | optional |  |
| `media.screenshots.desktop.totalHeight` | `number` | optional |  |
| `media.screenshots.desktop.totalWidth` | `number` | optional |  |
| `media.screenshots.mobile` | `string \| object` | optional | Same shape as `media.screenshots.desktop`. |
| `media.screenshots.desktopFullPage` | `string \| object` | optional | Same shape as `media.screenshots.desktop`. |
| `media.screenshots.mobileFullPage` | `string \| object` | optional | Same shape as `media.screenshots.desktop`. |
| `media.favicon` | `string` | optional |  |
| `capture_degraded` | `boolean` | optional |  |
| `degraded_reason` | `string` | optional |  |
| `limits` | `object` | optional |  |
| `limits.requestsCapped` | `boolean` | optional |  |
| `limits.maxRequestsPerPage` | `integer` | optional | Minimum 0. |
| `limits.bytesCapped` | `boolean` | optional |  |
| `limits.maxBytesPerPage` | `integer` | optional | Minimum 0. |
| `limits.assetsTruncated` | `boolean` | optional |  |
| `limits.maxAssetsPerPage` | `integer` | optional | Minimum 0. |
| `limits.structuredDataTruncated` | `boolean` | optional |  |
| `limits.maxStructuredDataItems` | `integer` | optional | Minimum 0. |
| `limits.totalRequests` | `integer` | optional | Minimum 0. |
| `limits.totalBytes` | `number` | optional | Minimum 0. |
| `capturedAt` | `string` | required | Format `date-time`. |
