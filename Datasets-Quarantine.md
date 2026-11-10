> Canonical version: [caifrazier.com/docs/atls/datasets/quarantine.html](https://caifrazier.com/docs/atls/datasets/quarantine.html)

# quarantine

- **Directory:** `quarantine/`
- **Key:** `quarantineId`
- **Presence by render mode:** raw ✓* · prerender ✓* · full ✓*
- **Zod schema:** `QuarantineRecordV1Schema`
- **JSON Schema:** [`quarantine.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/quarantine.v1.schema.json)

`*` pruned/written only when records exist · `†` built at finalization under default replay tier · `opt` the dataset is optional and may be absent. The matrix is producer guidance, not a validity rule. See [Presence by render mode](Datasets#presence-by-render-mode).

## Description


Records that failed schema validation, retained for forensics. Schema:
`cartographer-datasets.schema.ts` (`QuarantineRecordV1Schema`, generated as
`quarantine.v1.schema.json`). Keys: `quarantineId` + `crawlId`.

- `quarantineId` · `crawlId` · `pageId` (optional) · `url`.
- `dataset` — which dataset's record failed.
- `validationError`, `quarantinedAt`, `rawRecord` (the original malformed record).

## Fields

Generated from `quarantine.v1.schema.json` (built from `QuarantineRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `quarantineId` | `string` | required | Format `uuid`. |
| `crawlId` | `string` | required |  |
| `pageId` | `string` | optional |  |
| `url` | `string` | required |  |
| `dataset` | `string` | required |  |
| `validationError` | `string` | required |  |
| `quarantinedAt` | `string` | required | Format `date-time`. |
| `rawRecord` | `JSON value` | required |  |
