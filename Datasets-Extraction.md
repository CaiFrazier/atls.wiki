> Canonical version: [caifrazier.com/docs/atls/datasets/extraction.html](https://caifrazier.com/docs/atls/datasets/extraction.html)

# extraction

- **Directory:** `extraction/`
- **Key:** `pageId`+`ruleId`
- **Presence by render mode:** raw ✓* · prerender ✓* · full ✓*
- **Zod schema:** `ExtractionDatasetRecordV1Schema`
- **JSON Schema:** [`extraction.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/extraction.v1.schema.json)

`*` pruned/written only when records exist · `†` built at finalization under default replay tier · `opt` the dataset is optional and may be absent. The matrix is producer guidance, not a validity rule. See [Presence by render mode](Datasets#presence-by-render-mode).

## Description


Custom extraction-rule results (B1 / schemaVersion `2026-07-17`). One record per page ×
consumer-configured rule. Schema: `cartographer-datasets.schema.ts`
(`ExtractionDatasetRecordV1Schema`). Present ONLY when the crawl ran with rules; the
`extraction.rules` capability flag advertises that. Reader: `atlas.readers.extraction()`.

Rule definitions are mutable and live in the consuming application. The archive
records only the immutable outcome plus a crawl-time snapshot, so editing a rule never
rewrites a historical archive.

- `crawlId` · `pageId` · `url` — page anchors.
- `ruleId` · `ruleVersion` — rule provenance.
- `ruleName` · `kind` (`css`|`xpath`|`regex`) · `expression` · `attribute` · `multiplicity` ·
  `failurePolicy` · `valueType` (`text`|`number`|`boolean`|`date`) · `evaluatorVersion` —
  the complete evaluator input and policy snapshot at crawl time. The added hotfix.2 fields are
  optional so archives written before evaluator version 2 remain valid.
- `sourceStage`: which captured source was read — `raw` (pre-JS server body, every mode) or
  `rendered` (browser DOM, prerender/full crawls).
- `status`: `ok` (values extracted) · `empty` (evaluated, nothing matched) · `error` (the rule
  failed on this page; see `error`) · `unavailable-source` (the mode never produced the source
  the rule targets — honesty state, NOT an empty result).
- `values`: typed extracted values (bounded by the engine's match cap).
- `truncatedMatches`: the cap truncated the result set (disclosed, never silent).

## Fields

Generated from `extraction.v1.schema.json` (built from `ExtractionDatasetRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `crawlId` | `string` | required |  |
| `pageId` | `string` | required | Format `uuid`. |
| `url` | `string` | required |  |
| `ruleId` | `string` | required |  |
| `ruleVersion` | `integer` | required | Greater than 0. |
| `ruleName` | `string` | required |  |
| `kind` | `enum` | required | One of `css`, `xpath`, `regex`. |
| `expression` | `string` | optional |  |
| `attribute` | `string \| null` | optional |  |
| `multiplicity` | `enum` | optional | One of `first`, `all`. |
| `failurePolicy` | `enum` | optional | One of `empty`, `error`. |
| `evaluatorVersion` | `integer` | optional | Greater than 0. |
| `valueType` | `enum` | required | One of `text`, `number`, `boolean`, `date`. |
| `sourceStage` | `enum` | required | One of `raw`, `rendered`. |
| `status` | `enum` | required | One of `ok`, `empty`, `error`, `unavailable-source`. |
| `values` | `(string \| number \| boolean)[]` | required |  |
| `error` | `string \| null` | required |  |
| `truncatedMatches` | `boolean` | required |  |
