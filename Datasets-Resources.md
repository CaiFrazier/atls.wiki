> Canonical version: [caifrazier.com/docs/atls/datasets/resources.html](https://caifrazier.com/docs/atls/datasets/resources.html)

# resources

- **Directory:** `resources/`
- **Key:** `resId`
- **Presence by render mode:** raw — · prerender — · full ✓*
- **Zod schema:** `ResourceRecordV1Schema`
- **JSON Schema:** [`resources.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/resources.v1.schema.json)

`*` pruned/written only when records exist · `†` built at finalization under default replay tier · `opt` the dataset is optional and may be absent. The matrix is producer guidance, not a validity rule. See [Presence by render mode](Datasets#presence-by-render-mode).

## Description


Sub-resource network log. Schema: `ResourceRecordV1Schema`. Key: `resId` (`z.string().uuid()`, any
version). Page link: `ownerPageId`. The reference producer writes this in full mode and prunes
the directory when it is empty. The schema does not enforce the mode.

- `resId` · `ownerPageId` · `url` · `type` (`css|js|font|image`).
- `status`, `contentType`, `hashBodySha256`, `bodyBlobRef`, `sizeBytes`, `critical`.

## Fields

Generated from `resources.v1.schema.json` (built from `ResourceRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `resId` | `string` | required | Unique identifier for this resource (UUID v4) Format `uuid`. |
| `ownerPageId` | `string` | required | Foreign key to page_metadata pageId that referenced this resource Format `uuid`. |
| `url` | `string` | required | Absolute URL of the resource Format `uri`. |
| `type` | `enum` | required | Resource type One of `css`, `js`, `font`, `image`. |
| `status` | `integer` | required | HTTP status code Minimum 100. Maximum 599. |
| `contentType` | `string` | required | Content-Type header value |
| `hashBodySha256` | `string` | optional | SHA-256 hash of resource body, when the body was fetched and hashed Pattern `^[a-f0-9]{64}$`. |
| `bodyBlobRef` | `string` | optional | Reference to resource body in blob storage |
| `sizeBytes` | `integer` | required | Resource size in bytes Minimum 0. |
| `critical` | `boolean` | required | Whether this resource is critical for initial render |
