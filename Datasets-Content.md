> Canonical version: [caifrazier.com/docs/atls/datasets/content.html](https://caifrazier.com/docs/atls/datasets/content.html)

# content

- **Directory:** `content/`
- **Key:** `pageId`
- **Presence by render mode:** raw ✓ · prerender ✓ · full ✓
- **Zod schema:** `ContentDatasetRecordV1Schema`
- **JSON Schema:** [`content.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/content.v1.schema.json)

## Description


Extracted text and headings. Schema: `ContentDatasetRecordV1Schema`. Key: `pageId` (`z.string().uuid()`).

- `pageId` · `url` · `capturedAt` — root.
- `mainText` (**required**) — full normalized body text.
- `contentHash` (**required**) — SHA-256 of normalized text (change detection).
- `previewSample`, `sampleWordCount`, `wordCount`, `textContentLength`.
- `headings[]`: `{ level (1–6), text, position }`.
- `headingOutline`: `h1Count`…`h6Count`, `multipleH1` (boolean).

## Fields

Generated from `content.v1.schema.json` (built from `ContentDatasetRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `pageId` | `string` | required | Format `uuid`. |
| `url` | `string` | required | Format `uri`. |
| `mainText` | `string` | required |  |
| `contentHash` | `string` | required |  |
| `previewSample` | `string` | optional |  |
| `sampleWordCount` | `integer` | optional | Minimum 0. |
| `wordCount` | `integer` | optional | Minimum 0. |
| `textContentLength` | `integer` | optional | Minimum 0. |
| `headings` | `object[]` | optional |  |
| `headings[].level` | `integer` | required | Minimum 1. Maximum 6. |
| `headings[].text` | `string` | required |  |
| `headings[].position` | `integer` | required | Greater than 0. |
| `headingOutline` | `object` | optional | Extra keys allowed (passthrough). |
| `headingOutline.h1Count` | `integer` | optional | Minimum 0. |
| `headingOutline.h2Count` | `integer` | optional | Minimum 0. |
| `headingOutline.h3Count` | `integer` | optional | Minimum 0. |
| `headingOutline.h4Count` | `integer` | optional | Minimum 0. |
| `headingOutline.h5Count` | `integer` | optional | Minimum 0. |
| `headingOutline.h6Count` | `integer` | optional | Minimum 0. |
| `headingOutline.multipleH1` | `boolean` | optional |  |
| `capturedAt` | `string` | required | Format `date-time`. |
