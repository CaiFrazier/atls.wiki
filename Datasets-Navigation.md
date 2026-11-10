> Canonical version: [caifrazier.com/docs/atls/datasets/navigation.html](https://caifrazier.com/docs/atls/datasets/navigation.html)

# navigation

- **Directory:** `navigation/`
- **Key:** `pageId`
- **Presence by render mode:** raw ✓ · prerender ✓ · full ✓
- **Zod schema:** `NavigationDatasetRecordV1Schema`
- **JSON Schema:** [`navigation.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/navigation.v1.schema.json)

## Description


Per-page link graph. Schema: `NavigationDatasetRecordV1Schema`. Key: `pageId` (`z.string().uuid()`).

- `pageId` · `sourceUrl` · `capturedAt` — root.
- `edges[]` (array): one per outbound link —
  `sourceUrl`, `targetUrl` (**required**), `anchorText`, `anchorTextLength`, `rel`, `relTokens[]`,
  `nofollow`, `isExternal`, `location` (nav/header/footer/aside/main/other), `linkType`,
  `isPrimaryNav`, `isBreadcrumb`, `isSkipLink`, `isPagination`,
  `protocolClass` (`http|https|mailto|tel|javascript|hash`), `emptyAnchorReason`.
- `redirectChain[]` (optional): `{ fromUrl, toUrl, statusCode, redirectType }` where
  `redirectType` ∈ `permanent|temporary|meta-refresh|js-redirect`.
- `hreflang[]` (optional): `{ lang, url, rel }`.
- `pagination` (optional): `hasPrevNext`, `relPrev`, `relNext`, `detectedPageNumber`.

The link graph lives **here**, in `edges[]` — there is no separate `edges/` dataset.

## Fields

Generated from `navigation.v1.schema.json` (built from `NavigationDatasetRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `pageId` | `string` | required | Format `uuid`. |
| `sourceUrl` | `string` | required | Format `uri`. |
| `edges` | `object[]` | required |  |
| `edges[].sourceUrl` | `string` | optional |  |
| `edges[].targetUrl` | `string` | required |  |
| `edges[].anchorText` | `string` | optional |  |
| `edges[].rel` | `string` | optional |  |
| `edges[].relTokens` | `string[]` | optional |  |
| `edges[].nofollow` | `boolean` | optional |  |
| `edges[].isExternal` | `boolean` | optional |  |
| `edges[].location` | `enum` | optional | One of `nav`, `header`, `footer`, `aside`, `main`, `other`, `unknown`. |
| `edges[].linkType` | `enum` | optional | One of `navigation`, `content`, `action`, `footer`, `breadcrumb`, `pagination`, `skip`, `social`, `download`, `external`, `related`, `tag`, `author`, `other`. |
| `edges[].isPrimaryNav` | `boolean` | optional |  |
| `edges[].isBreadcrumb` | `boolean` | optional |  |
| `edges[].isSkipLink` | `boolean` | optional |  |
| `edges[].isPagination` | `boolean` | optional |  |
| `edges[].protocolClass` | `enum` | optional | One of `http`, `https`, `mailto`, `tel`, `javascript`, `hash`. |
| `edges[].anchorTextLength` | `integer` | optional | Minimum 0. |
| `edges[].emptyAnchorReason` | `string` | optional |  |
| `redirectChain` | `object[]` | optional |  |
| `redirectChain[].fromUrl` | `string` | required |  |
| `redirectChain[].toUrl` | `string` | required |  |
| `redirectChain[].statusCode` | `integer` | required |  |
| `redirectChain[].redirectType` | `enum` | required | One of `permanent`, `temporary`, `meta-refresh`, `js-redirect`. |
| `hreflang` | `object[]` | optional |  |
| `hreflang[].lang` | `string` | required |  |
| `hreflang[].url` | `string` | required |  |
| `hreflang[].rel` | `string` | optional |  |
| `pagination` | `object` | optional |  |
| `pagination.hasPrevNext` | `boolean` | optional |  |
| `pagination.relPrev` | `string` | optional |  |
| `pagination.relNext` | `string` | optional |  |
| `pagination.detectedPageNumber` | `integer` | optional | Greater than 0. |
| `capturedAt` | `string` | required | Format `date-time`. |
