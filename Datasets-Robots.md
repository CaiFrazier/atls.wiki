> Canonical version: [caifrazier.com/docs/atls/datasets/robots.html](https://caifrazier.com/docs/atls/datasets/robots.html)

# robots

- **Directory:** `robots/`
- **Key:** `origin`
- **Presence by render mode:** raw opt · prerender opt · full opt
- **Zod schema:** `RobotsDatasetRecordV1Schema`
- **JSON Schema:** [`robots.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/robots.v1.schema.json)

## Description


One row per origin per crawl. Optional. Schema: `RobotsDatasetRecordV1Schema`. Key: `origin`.
Spec 1.3. A 1.2 archive omits the dataset. A 1.2 reader ignores the directory.

A writer that emits this dataset must settle each origin's robots outcome, retries included,
before it fetches that origin's first page. It must use that same copy for the rest of the
crawl. The dataset has one row per origin, so a later robots.txt fetch does not add a second
row in spec 1.3.

`origin` is the serialized origin of `normalizeUrl(robotsUrl)`. It is `scheme://host[:non-default-port]`,
lowercase, with the host in punycode. The default port for the scheme is omitted. Userinfo, path,
query, and fragment are omitted. An IPv6 host keeps the brackets the URL serializer uses. The
field must equal `serializedOrigin(robotsUrl)`. That check is normative. The schema rejects a
mismatch, and the conformance vectors in `conformance/vectors/spec-1.3.json` lock the cases.

`fetchStatus` is a descriptive RFC 9309 outcome, not an access-policy requirement:

- `ok`: the fetch returned an HTTP 2xx or 3xx.
- `unavailable`: an HTTP 4xx.
- `unreachable`: an HTTP 5xx, a network failure, or a timeout. `httpStatus` is null for a network
  failure or a timeout.

The schema does not require the crawler to allow or deny the origin because of `fetchStatus`.
What the crawler did is recorded on `manifest.robotsPolicy` and on `blockedNoCopy`.

- `robotsUrl`, `userAgentToken` (the product token the crawler matched with).
- `matchedGroup`: the user-agent group that applied, for example `*`, or null when there is no file.
- `httpStatus`: integer or null.
- `fetchedAt` (ISO 8601), `attempts` (nonnegative integer).
- `bodySource`: `fresh` | `lastGood` | `none`.
- `lastGoodFetchedAt`: nullable. Set when `bodySource` is `lastGood`, and null otherwise.
- `lastGoodBodySha256`: nullable lowercase SHA-256 hex. The digest of a last-good body that is
  not the body stored in `bodyBlobRef`. It is a plain digest, not a blob ref, and it does not
  need to resolve in the archive. When `bodyBlobRef` stores the last-good body, this field is null.
- `bodyBlobRef`: the canonical `sha256/<2>/<2>/<hash>` spelling, or null when no body is stored.
  A null `bodyBlobRef` means no body was stored. That null is independent of `fetchStatus`:
  an `ok` fetch can store nothing, and an `unavailable` or `unreachable` fetch can store a body.
  The legacy `blobs/.../<hash>.zst` spelling is rejected by the schema. `validate()` also
  reports that spelling on a 1.2 or later `atlasVersion`. Blob readers still resolve it.
  A non-null ref must resolve. `validate()` checks that. `bodyBytes` is the stored length,
  and 0 when no body is stored.
- The applied-body digest is stable across 1.3.x. It is the hash in `bodyBlobRef` when that
  ref stores the body the crawler applied. When `bodySource` is `lastGood`, `bodyBlobRef`
  stores that last-good body and the applied-body digest is the `bodyBlobRef` hash.
  `lastGoodBodySha256` is the digest of a last-good body that is not the body stored in
  `bodyBlobRef`.
- `truncated`: true when the server sent more than the cap.
- `declaredCrawlDelaySec`: nullable number. `appliedIntervalMs`: the per-origin ceiling that was
  enforced, in milliseconds.
- `blockedNoCopy`: true only when the origin was blocked for being unreachable with no copy
  (`fetchStatus` `unreachable`, `bodySource` `none`, no stored body and no last-good digest).
  It can be true only when `manifest.robotsPolicy.failClosed` is true. `validate()` checks that
  cross-field rule.
- `responses429`, `responses5xx`: nullable nonnegative integers. These count page responses
  received from that origin during the crawl. They do not count fetches of robots.txt. Null
  means the crawler did not measure the count. 0 means it measured zero. New 1.3 counters use
  null for unmeasured and 0 for measured zero.

`validate()` also rejects two rows with the same `origin`.

## Fields

Generated from `robots.v1.schema.json` (built from `RobotsDatasetRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `origin` | `string` | required | Non-empty. |
| `robotsUrl` | `string` | required | Non-empty. |
| `userAgentToken` | `string` | required | Non-empty. |
| `matchedGroup` | `string \| null` | required |  |
| `fetchStatus` | `enum` | required | One of `ok`, `unavailable`, `unreachable`. |
| `httpStatus` | `integer \| null` | required |  |
| `fetchedAt` | `string` | required | Format `date-time`. |
| `attempts` | `integer` | required | Minimum 0. |
| `bodySource` | `enum` | required | One of `fresh`, `lastGood`, `none`. |
| `lastGoodFetchedAt` | `string \| null` | required | Format `date-time`. |
| `lastGoodBodySha256` | `string \| null` | required | Pattern `^[a-f0-9]{64}$`. |
| `bodyBlobRef` | `string \| null` | required |  |
| `bodyBytes` | `integer` | required | Minimum 0. |
| `truncated` | `boolean` | required |  |
| `declaredCrawlDelaySec` | `number \| null` | required | Minimum 0. |
| `appliedIntervalMs` | `integer` | required | Minimum 0. |
| `blockedNoCopy` | `boolean` | required |  |
| `responses429` | `integer \| null` | required | Page responses with HTTP 429 received from this origin during the crawl. This does not count fetches of robots.txt. Null means not measured. 0 means measured and zero. Minimum 0. |
| `responses5xx` | `integer \| null` | required | Page responses with HTTP 5xx received from this origin during the crawl. This does not count fetches of robots.txt. Null means not measured. 0 means measured and zero. Minimum 0. |
