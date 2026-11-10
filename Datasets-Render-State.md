> Canonical version: [caifrazier.com/docs/atls/datasets/render_state.html](https://caifrazier.com/docs/atls/datasets/render_state.html)

# render_state

- **Directory:** `render_state/`
- **Key:** `pageId`
- **Presence by render mode:** raw — · prerender — · full ✓
- **Zod schema:** `RenderStateDatasetRecordV1Schema`
- **JSON Schema:** [`render_state.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/render_state.v1.schema.json)

## Description


Post-render DOM capture. Schema: `RenderStateDatasetRecordV1Schema`. Key: `pageId`
(`z.string().uuid()`). The reference producer writes this dataset in `full` mode. The schema does
not enforce that.

- `pageId` · `url` · `captureTimestamp` (unix ms, required).
- `viewport`: `width`, `height`, `devicePixelRatio` (optional).
- `domSnapshot`, `computedText`, `accessibilityTree` — each an optional free JSON object
  (`z.record`). They are not typed as `dom_snapshot.v1` or `acc_tree.v1`.

`dom_snapshot.v1`, `acc_tree.v1`, and `render.v1` are published schemas and are not dataset
directories. See [schema-system.md](Spec-Schema-System) and
[OPEN_QUESTIONS.md](Open-Questions).

## Fields

Generated from `render_state.v1.schema.json` (built from `RenderStateDatasetRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `pageId` | `string` | required | Format `uuid`. |
| `url` | `string` | required | Format `uri`. |
| `viewport` | `object` | required | Extra keys allowed (passthrough). |
| `viewport.width` | `number` | required |  |
| `viewport.height` | `number` | required |  |
| `viewport.devicePixelRatio` | `number` | optional |  |
| `domSnapshot` | `record<string, JSON value>` | optional |  |
| `computedText` | `record<string, JSON value>` | optional |  |
| `accessibilityTree` | `record<string, JSON value>` | optional |  |
| `captureTimestamp` | `integer` | required |  |
