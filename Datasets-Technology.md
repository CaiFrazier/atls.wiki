> Canonical version: [caifrazier.com/docs/atls/datasets/technology.html](https://caifrazier.com/docs/atls/datasets/technology.html)

# technology

- **Directory:** `technology/`
- **Key:** `pageId`
- **Presence by render mode:** raw ✓ · prerender ✓ · full ✓
- **Zod schema:** `TechnologyDatasetRecordV1Schema`
- **JSON Schema:** [`technology.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/technology.v1.schema.json)

## Description


Detected stack. Schema: `TechnologyDatasetRecordV1Schema` (the record itself is `.passthrough()`). Key: `pageId` (`z.string().uuid()`).

- `pageId` · `url`.
- `detectedTechnologies[]` — Wappalyzer-style entries (name, version, categories…).
- `serverSignatures`: `server`, `xPoweredBy`, `generator`.
- `detectionTimestamp` (unix).
- `_meta.fieldOrigins` — field-level provenance tier map (when present).

## Fields

Generated from `technology.v1.schema.json` (built from `TechnologyDatasetRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `pageId` | `string` | required | Format `uuid`. |
| `url` | `string` | required | Format `uri`. |
| `detectedTechnologies` | `object[]` | required |  |
| `detectedTechnologies[].name` | `string` | required |  |
| `detectedTechnologies[].version` | `string` | optional |  |
| `detectedTechnologies[].categories` | `string[]` | optional |  |
| `serverSignatures` | `object` | optional | Extra keys allowed (passthrough). |
| `serverSignatures.server` | `string` | optional |  |
| `serverSignatures.xPoweredBy` | `string` | optional |  |
| `serverSignatures.generator` | `string` | optional |  |
| `detectionTimestamp` | `integer` | optional |  |
| `_meta` | `object` | optional |  |
| `_meta.fieldOrigins` | `record<string, enum>` | required |  |
