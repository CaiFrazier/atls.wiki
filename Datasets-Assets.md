> Canonical version: [caifrazier.com/docs/atls/datasets/assets.html](https://caifrazier.com/docs/atls/datasets/assets.html)

# assets

- **Directory:** `assets/`
- **Key:** `pageId`/`assetId`
- **Presence by render mode:** raw ✓ · prerender ✓ · full ✓
- **Zod schema:** `AssetRecordSchema`
- **JSON Schema:** [`assets.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/assets.v1.schema.json)

## Description


Images, video, audio, documents. Schema: `AssetRecordSchema` (generated as `assets.v1.schema.json`).
Keys: `pageId` (`z.string().uuid()`) and `assetId` (`z.string().min(1)`). A UUID v5 producer
convention is not a schema constraint.

- Identity: `pageId`, `assetId`, `pageUrl`, `assetUrl`, `type` (`image|video|audio|document`).
- Image basics: `alt`, `hasAlt`, `naturalWidth/Height`, `displayWidth/Height`, `estimatedBytes`,
  `visible` (null in raw), `inViewport` (null in raw), `loading`, `wasLazyLoaded`.
- Responsive: `srcset`, `srcsetCandidates[]` (`{url, descriptor, width, density}`), `sizes`,
  `pictureContext` (`hasPictureParent`, `sourceCount`, `sources[] {srcset, media, type}`).
- Media (video/audio): `duration`, `mimeType`, `hasControls`, `autoplay`, `loop`, `muted`,
  `preload` (`none|metadata|auto`), `poster`, `tracks[]` (`{kind, src, srclang, label}`),
  `sources[]` (`{src, type}`).
- Lazy loading: `lazyStrategy` (`native|intersection-observer|data-src|none`),
  `lazyDataAttrs` (`data_src`, `data_srcset`, `data_sizes`, `data_bg`), `lazyClasses[]`.
- Misc: `occurrenceCount`, `resourceHint` (`{resId, bodyBlobRef, sizeBytes}`),
  `tiles[]` (`{src, height, width, y, path}` — tiled screenshots).

## Fields

Generated from `assets.v1.schema.json` (built from `AssetRecordSchema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `pageId` | `string` | required | Format `uuid`. |
| `assetId` | `string` | required | Non-empty. |
| `pageUrl` | `string` | required | Format `uri`. |
| `assetUrl` | `string` | required | Format `uri`. |
| `type` | `enum` | required | One of `image`, `video`, `audio`, `document`. |
| `alt` | `string` | optional |  |
| `hasAlt` | `boolean` | required |  |
| `naturalWidth` | `number` | optional |  |
| `naturalHeight` | `number` | optional |  |
| `displayWidth` | `number` | optional |  |
| `displayHeight` | `number` | optional |  |
| `estimatedBytes` | `number` | optional |  |
| `visible` | `boolean \| null` | required |  |
| `inViewport` | `boolean \| null` | required |  |
| `loading` | `string` | optional |  |
| `wasLazyLoaded` | `boolean` | required |  |
| `srcset` | `string` | optional |  |
| `srcsetCandidates` | `object[]` | optional |  |
| `srcsetCandidates[].url` | `string` | required | Non-empty. |
| `srcsetCandidates[].descriptor` | `string` | required | Non-empty. |
| `srcsetCandidates[].width` | `number` | optional |  |
| `srcsetCandidates[].density` | `number` | optional |  |
| `sizes` | `string` | optional |  |
| `pictureContext` | `object` | optional |  |
| `pictureContext.hasPictureParent` | `boolean` | required |  |
| `pictureContext.sourceCount` | `integer` | required | Minimum 0. |
| `pictureContext.sources` | `object[]` | optional |  |
| `pictureContext.sources[].srcset` | `string` | required | Non-empty. |
| `pictureContext.sources[].media` | `string` | optional |  |
| `pictureContext.sources[].type` | `string` | optional |  |
| `duration` | `number` | optional |  |
| `mimeType` | `string` | optional |  |
| `hasControls` | `boolean` | optional |  |
| `autoplay` | `boolean` | optional |  |
| `loop` | `boolean` | optional |  |
| `muted` | `boolean` | optional |  |
| `preload` | `string` | optional |  |
| `poster` | `string` | optional |  |
| `tracks` | `object[]` | optional |  |
| `tracks[].kind` | `string` | required | Non-empty. |
| `tracks[].src` | `string` | required | Non-empty. |
| `tracks[].srclang` | `string` | optional |  |
| `tracks[].label` | `string` | optional |  |
| `sources` | `object[]` | optional |  |
| `sources[].src` | `string` | required | Non-empty. |
| `sources[].type` | `string` | optional |  |
| `lazyStrategy` | `enum` | optional | One of `native`, `intersection-observer`, `data-src`, `none`. |
| `lazyDataAttrs` | `record<string, string>` | optional |  |
| `lazyClasses` | `string[]` | optional |  |
| `occurrenceCount` | `integer` | optional | Minimum 1. |
| `resourceHint` | `object` | optional |  |
| `resourceHint.resId` | `string` | required | Format `uuid`. |
| `resourceHint.bodyBlobRef` | `string` | optional |  |
| `resourceHint.sizeBytes` | `integer` | optional | Minimum 0. |
| `tiles` | `object[]` | optional |  |
| `tiles[].src` | `string` | required | Non-empty. |
| `tiles[].height` | `number` | required | Minimum 0. |
| `tiles[].width` | `number` | required | Minimum 0. |
| `tiles[].y` | `number` | required | Minimum 0. |
| `tiles[].path` | `string` | optional |  |
