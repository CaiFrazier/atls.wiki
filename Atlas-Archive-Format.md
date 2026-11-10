> Canonical version: [caifrazier.com/docs/atls/](https://caifrazier.com/docs/atls/)

# Atlas archive format

An open, portable archive format for website crawls. An `.atls` file is a ZIP of Zstandard-compressed JSON Lines dataset parts plus content-addressed blobs. One crawled page is spread across many datasets that join on a shared `pageId`.

- **Format version:** `atlasVersion` 1.3; `formatVersion` 1.3.0
- **Schema tag:** `2026-09-04`
- **Datasets:** 22 in `ATLAS_DATASET_KEYS`
- **Package release:** `26.11.2`

## Start here

- [Specification](Spec) — Container layout, encoding, identity, URL normalization, root files, versioning.
- [Datasets reference](Datasets) — All 22 datasets with field tables generated from the Zod schemas.
- [Reading archives](Guide-Reading-Archives) — Read an archive with Python and a Zstandard decoder, or with the SDK.
- [SDK](SDK) — `@caifrazier/atls-sdk`: open, read, and validate archives in TypeScript.
- [Conformance](Conformance) — Test archives, URL and hash vectors, and every validation issue code.
- [Versioning](Versioning) — Format version 1.x versus date-based package releases `YY.M.W`.

## Inside an archive

```text
crawl.atls
├── manifest.json           authoritative archive index
├── summary.json            aggregate stats
├── capabilities.v1.json    capability declarations + seal
├── provenance.v1.jsonl.zst per-dataset lineage
├── schemas/                one JSON Schema per dataset
├── blobs/sha256/<aa>/<bb>/<hash>.zst
├── page_metadata/part-001.jsonl.zst
├── navigation/part-001.jsonl.zst
└── …                       one directory per dataset
```

Abridged from [Archive structure](Spec-Archive-Structure). There is no `data/` wrapper; datasets are top-level directories.

## Read and validate

```bash
npm install @caifrazier/atls-sdk
```

```ts
import { openAtlas, validate } from "@caifrazier/atls-sdk";

const atlas = await openAtlas("./crawl.atls");
for await (const page of atlas.readers.pageMetadata()) {
  console.log(page.url);
}
atlas.close();

const result = await validate("./crawl.atls");
console.log(result.valid, result.stats.errorsFound);
```

Requires Node.js 20 or newer. ESM only. Python readers need only `zipfile` and a Zstandard decoder.

## Three rules readers get wrong

1. **Dataset directories use the long registry names.** `page_metadata/`, `navigation/`, `pipeline_failures/`. The short names `pages/`, `edges/`, and `failed_pages/` are a reader fallback only.
2. **Join on `pageId`, not `url`.** On a redirected page, `page_metadata.url` is the final URL and `responses.url` is the requested URL. [The join model](Spec-Identity-And-Keys#the-join-model)
3. **The schema tag, the format stamps, and the package release are separate.** The package release is not stored in the archive. [Format versioning](Spec-Versioning)

When the prose and the Zod schemas in `@caifrazier/atls-spec` disagree, the schemas are authoritative.
