> Canonical version: [caifrazier.com/docs/atls/datasets/frontier_ledger.html](https://caifrazier.com/docs/atls/datasets/frontier_ledger.html)

# frontier_ledger

- **Directory:** `frontier_ledger/`
- **Key:** `url`, `pageId?`
- **Presence by render mode:** raw opt · prerender opt · full opt
- **Zod schema:** `FrontierLedgerRecordV1Schema`
- **JSON Schema:** [`frontier_ledger.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/frontier_ledger.v1.schema.json)

## Description


Discovery accounting. Schema: `FrontierLedgerRecordV1Schema`. Key: `url`. `pageId` is an optional
UUID, set when the URL was visited. The reference producer writes this dataset only when a
discovery tracker is wired.

- `url` · `normalizedUrl` · `status` (`discovered`|`queued`|`visited`|`skipped`) · `hostGroup`.
- `pageId` (optional UUID), `skipReason`, `depth`, `discoveredFrom`, `discoveredAt`.
- `skipReason` is an open string, not an enum. Spec 1.3 writers use `ROBOTS_DISALLOWED` when a
  robots Disallow rule skipped the URL, and `ROBOTS_UNREACHABLE` when the URL was skipped because
  robots.txt for the origin was unreachable. Other strings remain valid. A 1.2 reader that
  accepts any string accepts the new spellings. The schema was not widened into an enum, and no
  value was added to a closed enum.
- `skipSource` (optional): `page` | `scout` | `sitemap` | `warmup`. Where the skip decision was
  made. A 1.2 row omits it.
- `matchedRobotsRule` (optional string or null): the matched robots rule, or null when
  no rule was recorded. The recommended string is `<Directive>: <pattern>`, for example
  `Disallow: /cart`. The field stays a string in spec 1.3. A structured object is a spec 1.4
  candidate, not a 1.3 requirement.

## Fields

Generated from `frontier_ledger.v1.schema.json` (built from `FrontierLedgerRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `pageId` | `string` | optional | Format `uuid`. |
| `url` | `string` | required |  |
| `normalizedUrl` | `string` | required |  |
| `status` | `enum` | required | One of `discovered`, `queued`, `visited`, `skipped`. |
| `skipReason` | `string` | optional |  |
| `skipSource` | `enum` | optional | One of `page`, `scout`, `sitemap`, `warmup`. |
| `matchedRobotsRule` | `string \| null` | optional |  |
| `depth` | `integer` | optional | Minimum 0. |
| `discoveredFrom` | `string` | optional |  |
| `discoveredAt` | `string` | optional | Format `date-time`. |
| `hostGroup` | `string` | required |  |
