> Canonical version: [caifrazier.com/docs/atls/datasets/responses.html](https://caifrazier.com/docs/atls/datasets/responses.html)

# responses

- **Directory:** `responses/`
- **Key:** `pageId`
- **Presence by render mode:** raw ✓ · prerender ✓ · full ✓
- **Zod schema:** `ResponseRecordV1Schema`
- **JSON Schema:** [`responses.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/responses.v1.schema.json)

## Description


Network truth. Schema: `ResponseRecordV1Schema`. Key: `pageId` (`z.string().uuid()`).

Two kinds of row share this schema. The schema does not use a discriminated union; body fields
are optional so both kinds validate.

- **Terminal rows** — the crawled request's final response, including `statusCode` `0` when no
  HTTP response was received. Producers set `encoding` and `bodyBlobRef` on these rows.
  `page_metadata.url` matches this row's final URL. `responses.url` on this row is the URL that
  was requested, which is the last hop, not the original request when a redirect happened.
- **Redirect rows** — one row per intermediate 3xx hop, keyed by that hop's requested `url`.
  `isRedirect` is `true`, `statusCode` is the 3xx status, and `location` is the next hop.
  `redirectType` classifies the hop. These rows omit `encoding` and `bodyBlobRef`.
  `finalUrl` on a redirect row is the terminal URL, not the hop URL.

Fields:

- `pageId` · `url` · `finalUrl` · `statusCode` (integer 0–599). These four are required.
- `statusText`, `requestMethod`, `responseType`, `fromCache`.
- `redirectChain[]` (array of strings), `redirectChainLength`.
- `isRedirect`, `location`, `redirectType` — redirect rows. Terminal rows omit them.
- `contentType`, `contentLength`, `headers` (normalized map), `setCookie` (every `Set-Cookie`
  value; `headers` keeps only the first).
- Timing: `fetchStartedAt`, `fetchCompletedAt`, `renderStartedAt`, `renderCompletedAt`,
  `fetchMs`, `renderMs`, `renderMode`, `navEndReason`.
- `encoding` — character encoding. Optional. Absent on redirect rows.
- `bodyBlobRef` — blob ref to the source HTML body. Optional. Absent on redirect rows.
- `renderedBodyBlobRef`, `renderedDomHash` — post-JS rendered HTML.

Use `responses.statusCode` as the transport truth — `page_metadata` has no status field.

## Fields

Generated from `responses.v1.schema.json` (built from `ResponseRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `pageId` | `string` | required | Foreign key to page_metadata pageId Format `uuid`. |
| `url` | `string` | required | Requested URL |
| `finalUrl` | `string` | required | Final URL after redirects |
| `statusCode` | `integer` | required | HTTP status code (0 = no HTTP response received) Minimum 0. Maximum 599. |
| `statusText` | `string` | optional | HTTP status text |
| `requestMethod` | `string` | optional | HTTP method used for the request (e.g., GET) |
| `responseType` | `string` | optional | Response type (from fetch/render pipeline) |
| `fromCache` | `boolean` | optional | Whether the response was served from cache |
| `redirectChain` | `string[]` | optional | Redirect chain (if any) |
| `redirectChainLength` | `number` | optional | Number of redirect hops |
| `isRedirect` | `boolean` | optional | True when this row is a single 3xx redirect hop (no body captured) |
| `location` | `string` | optional | Resolved Location target of a 3xx response (the next hop URL) |
| `redirectType` | `string` | optional | Classified redirect type (e.g. "permanent", "temporary", "meta-refresh") |
| `contentType` | `string` | optional | Response Content-Type |
| `contentLength` | `number` | optional | Response Content-Length |
| `headers` | `record<string, string>` | optional | Normalized response headers |
| `setCookie` | `string[]` | optional | All Set-Cookie header values, uncollapsed |
| `fetchStartedAt` | `string` | optional | Fetch start timestamp (ISO) Format `date-time`. |
| `fetchCompletedAt` | `string` | optional | Fetch complete timestamp (ISO) Format `date-time`. |
| `renderStartedAt` | `string` | optional | Render start timestamp (ISO) Format `date-time`. |
| `renderCompletedAt` | `string` | optional | Render complete timestamp (ISO) Format `date-time`. |
| `fetchMs` | `number` | optional | Fetch duration (ms) |
| `renderMs` | `number` | optional | Render duration (ms) |
| `renderMode` | `string` | optional | Render mode used (raw/prerender/full) |
| `navEndReason` | `string` | optional | Navigation end reason (load/networkidle/timeout/error/fetch) |
| `encoding` | `string` | optional | Character encoding (e.g., "utf-8", "iso-8859-1"); absent on redirect hop rows |
| `bodyBlobRef` | `string` | optional | Reference to HTML body in blob storage (e.g., "sha256/ab/cd/abcd..."); absent on redirect hop rows |
| `renderedBodyBlobRef` | `string` | optional | Reference to post-JavaScript rendered HTML body in blob storage (full mode only) |
| `renderedDomHash` | `string` | optional | SHA-256 hash of the rendered DOM outerHTML (full mode only) |
