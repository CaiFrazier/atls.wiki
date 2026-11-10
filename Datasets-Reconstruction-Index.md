> Canonical version: [caifrazier.com/docs/atls/datasets/reconstruction_index.html](https://caifrazier.com/docs/atls/datasets/reconstruction_index.html)

# reconstruction_index

- **Directory:** `reconstruction_index/`
- **Key:** `pageId`
- **Presence by render mode:** raw ✓† · prerender ✓† · full ✓†
- **Zod schema:** `ReconstructionIndexRecordV1Schema`
- **JSON Schema:** [`reconstruction_index.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/reconstruction_index.v1.schema.json)

`*` pruned/written only when records exist · `†` built at finalization under default replay tier · `opt` the dataset is optional and may be absent. The matrix is producer guidance, not a validity rule. See [Presence by render mode](Datasets#presence-by-render-mode).

## Description


Per-page replay index, built at finalization. Schema: `reconstruction_index.schema.ts`. Key:
`pageId`.

- `pageId` · `url` · `finalUrl` · `title`.
- Blob refs: `faviconBlobRef`, `bodyBlobRef`, `sourceBodyBlobRef`, `renderedBodyBlobRef` (full),
  `screenshotDesktopBlobRef`, `screenshotMobileBlobRef`.
- `screenshotDesktopBlobRef`, `faviconBlobRef`, and `bodyBlobRef` keep both screenshot ref shapes:
  a plain string, or `{ tiles[].src, totalWidth, totalHeight }`. The same two shapes stay at
  `page_metadata.media.screenshots.desktop` and `desktopFullPage`. A tile `src` that is a blob ref
  uses `sha256/<2>/<2>/<hash>` or `blobs/sha256/<2>/<2>/<hash>.zst`.
- `domSnapshotPresent` (boolean).
- `stylesheets[]` / `scripts[]` / `fonts[]` / `images[]` — each `{ url, blobRef }`.
- `internalLinks[]`: `{ url, anchorText, targetPageId }`.

## Fields

Generated from `reconstruction_index.v1.schema.json` (built from `ReconstructionIndexRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `pageId` | `string` | required | Foreign key to page_metadata pageId Format `uuid`. |
| `url` | `string` | required | Canonical page URL |
| `finalUrl` | `string` | required | Final URL after redirects |
| `title` | `string` | optional | Page title |
| `faviconBlobRef` | `string \| object` | optional | Reference to favicon in blob storage, or a tiled screenshot manifest |
| `faviconBlobRef.src` | `string` | optional |  |
| `faviconBlobRef.tiles` | `object[]` | optional |  |
| `faviconBlobRef.tiles[].src` | `string` | required | Non-empty. |
| `faviconBlobRef.tiles[].height` | `number` | required | Minimum 0. |
| `faviconBlobRef.tiles[].width` | `number` | required | Minimum 0. |
| `faviconBlobRef.tiles[].y` | `number` | required | Minimum 0. |
| `faviconBlobRef.tiles[].path` | `string` | optional |  |
| `faviconBlobRef.totalHeight` | `number` | optional |  |
| `faviconBlobRef.totalWidth` | `number` | optional |  |
| `bodyBlobRef` | `string \| object` | optional | Reference to a page body blob, or a tiled screenshot manifest Same shape as `faviconBlobRef`. |
| `sourceBodyBlobRef` | `string` | required | Blob ref to original server HTML |
| `renderedBodyBlobRef` | `string` | optional | Blob ref to post-JS rendered HTML (full mode only) |
| `domSnapshotPresent` | `boolean` | required | Whether render_state contains a DOM snapshot for this page |
| `stylesheets` | `object[]` | required | CSS stylesheet blob references |
| `stylesheets[].url` | `string` | required | Original absolute URL of the subresource |
| `stylesheets[].blobRef` | `string` | required | Reference to body in blob storage |
| `scripts` | `object[]` | required | JavaScript file blob references Same shape as `stylesheets[]`. |
| `fonts` | `object[]` | required | Web font blob references Same shape as `stylesheets[]`. |
| `images` | `object[]` | required | Image blob references Same shape as `stylesheets[]`. |
| `internalLinks` | `object[]` | required | Internal navigation links from this page |
| `internalLinks[].url` | `string` | required | Target URL of the link |
| `internalLinks[].anchorText` | `string` | required | Link anchor text |
| `internalLinks[].targetPageId` | `string` | optional | Page ID of the target if crawled Format `uuid`. |
| `screenshotDesktopBlobRef` | `string \| object` | optional | Desktop screenshot blob reference: a plain string or a tiled manifest Same shape as `faviconBlobRef`. |
| `screenshotMobileBlobRef` | `string` | optional | Mobile screenshot blob reference |
