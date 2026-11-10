> Canonical version: [caifrazier.com/docs/atls/datasets/security.html](https://caifrazier.com/docs/atls/datasets/security.html)

# security

- **Directory:** `security/`
- **Key:** `pageId`
- **Presence by render mode:** raw ✓ · prerender ✓ · full ✓
- **Zod schema:** `SecurityDatasetRecordV1Schema`
- **JSON Schema:** [`security.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/security.v1.schema.json)

## Description


Transport and third-party posture. Schema: `SecurityDatasetRecordV1Schema`. Key:
`pageId`. Present in raw, prerender, and full.

- `pageId` · `url` · `capturedAt`.
- `mixedContent`: `hasIssues`, `resources[] {url, type, severity (active|passive)}`.
- `subresourceIntegrity`: `checkedResources`, `integrityMissing[] {url, type}`, `integrityPresent`.
- `contentSecurityPolicy` (parsed CSP map), `cookies[]`, `storage`.
- `thirdPartyDomains[]`: `{ domain, resourceCount, resourceTypes[], category
  (analytics|advertising|cdn|unknown), categoryMatcher }`.
- `transport.protocol` (`http|https`), `securityHeaders` (header → value/null).
- `forms[]` (B2 / schemaVersion `2026-07-16`, optional): per-`<form>` submission-security
  facts — `formIndex`, `selector`, `method`, `actionRaw`/`actionNormalized`/`actionProtocol`/
  `actionOrigin`, `actionState` (`same-origin|external|insecure|relative|malformed`),
  `mixedAction`, `hasPasswordField`, and `sensitiveControls[] {name, type}`. **Never captures
  input values** — only control name + type. Form actions also strip userinfo, query parameters,
  and fragments before persistence, so credentials embedded in an action URL are not archived.
  Absent on pre-B2 archives; the presence of the
  `forms` field (vs. its absence) is the degrade signal, since the `security` dataset itself
  predates B2.

## Fields

Generated from `security.v1.schema.json` (built from `SecurityDatasetRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `pageId` | `string` | required | Format `uuid`. |
| `url` | `string` | required | Format `uri`. |
| `mixedContent` | `object` | required |  |
| `mixedContent.hasIssues` | `boolean` | required |  |
| `mixedContent.resources` | `object[]` | required |  |
| `mixedContent.resources[].url` | `string` | required |  |
| `mixedContent.resources[].type` | `string` | required |  |
| `mixedContent.resources[].severity` | `enum` | required | One of `active`, `passive`. |
| `subresourceIntegrity` | `object` | required |  |
| `subresourceIntegrity.checkedResources` | `integer` | required | Minimum 0. |
| `subresourceIntegrity.integrityMissing` | `object[]` | required |  |
| `subresourceIntegrity.integrityMissing[].url` | `string` | required |  |
| `subresourceIntegrity.integrityMissing[].type` | `string` | required |  |
| `subresourceIntegrity.integrityPresent` | `integer` | required | Minimum 0. |
| `contentSecurityPolicy` | `record<string, JSON value>` | optional |  |
| `cookies` | `(record<string, JSON value>)[]` | optional |  |
| `storage` | `record<string, JSON value>` | optional |  |
| `thirdPartyDomains` | `object[]` | required |  |
| `thirdPartyDomains[].domain` | `string` | required |  |
| `thirdPartyDomains[].resourceCount` | `integer` | required | Minimum 0. |
| `thirdPartyDomains[].resourceTypes` | `string[]` | required |  |
| `thirdPartyDomains[].category` | `enum` | required | One of `analytics`, `advertising`, `cdn`, `unknown`. |
| `thirdPartyDomains[].categoryMatcher` | `string[] \| null` | required |  |
| `transport` | `object` | required | Extra keys allowed (passthrough). |
| `transport.protocol` | `enum` | required | One of `http`, `https`. |
| `securityHeaders` | `record<string, any \| string>` | required |  |
| `forms` | `object[]` | optional |  |
| `forms[].formIndex` | `integer` | required | Minimum 0. |
| `forms[].selector` | `string` | required |  |
| `forms[].method` | `enum` | required | One of `get`, `post`, `dialog`. |
| `forms[].actionRaw` | `string` | required |  |
| `forms[].actionNormalized` | `string \| null` | required |  |
| `forms[].actionProtocol` | `enum \| null` | required | One of `http`, `https`. |
| `forms[].actionOrigin` | `string \| null` | required |  |
| `forms[].actionState` | `enum` | required | One of `same-origin`, `external`, `insecure`, `relative`, `malformed`. |
| `forms[].mixedAction` | `boolean` | required |  |
| `forms[].hasPasswordField` | `boolean` | required |  |
| `forms[].sensitiveControls` | `object[]` | required |  |
| `forms[].sensitiveControls[].name` | `string` | required |  |
| `forms[].sensitiveControls[].type` | `string` | required |  |
| `capturedAt` | `string` | required | Format `date-time`. |
