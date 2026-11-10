> Canonical version: [caifrazier.com/docs/atls/datasets/](https://caifrazier.com/docs/atls/datasets/)

# Atlas Dataset Reference

The complete, code-verified field reference for every dataset record in an `.atls` archive. This
is the normative reference; the per-dataset `schemas/*.v1.schema.json` files in each archive are
the machine-validatable form.

_Verified against the dataset Zod schemas on 2026-11-10. Current schema tag: `2026-09-04`._

---

## Conventions

- **Casing:** dataset record fields are camelCase from schema tag `2026-07-01` onward, with the
  exceptions the schemas still spell in snake_case (notably `page_metadata.capture_degraded` and
  `page_metadata.degraded_reason`). Spec 1.2 does not rename keys. Spec 2.0 is the camelCase
  target, and 1.x readers keep accepting the snake_case keys. See
  [OPEN_QUESTIONS.md](Open-Questions).
- **Join key:** every page-scoped record carries `pageId`. Where the schema uses
  `z.string().uuid()`, any UUID version matches. Spec 1.2 writers use the versions in
  [identity-and-keys.md](Spec-Identity-And-Keys).
- **Presence:** the matrix below is producer guidance, not a validity rule. A dataset the matrix
  omits for a mode still validates if its record matches the Zod schema. The manifest must declare
  `page_metadata` (`datasets.page_metadata`, or a non-empty `parts.page_metadata`). It may contain
  zero records. Spec 1.2 does not turn the rest of the matrix into a schema constraint.

## Presence by render mode

| Dataset | raw | prerender | full | Key | Schema |
|---|:--:|:--:|:--:|---|---|
| [`page_metadata`](Datasets-Page-Metadata) | ✓ | ✓ | ✓ | `pageId` | Zod |
| [`navigation`](Datasets-Navigation) | ✓ | ✓ | ✓ | `pageId` | Zod |
| [`content`](Datasets-Content) | ✓ | ✓ | ✓ | `pageId` | Zod |
| [`responses`](Datasets-Responses) | ✓ | ✓ | ✓ | `pageId` | Zod |
| [`assets`](Datasets-Assets) | ✓ | ✓ | ✓ | `pageId`/`assetId` | Zod |
| [`technology`](Datasets-Technology) | ✓ | ✓ | ✓ | `pageId` | Zod |
| [`events`](Datasets-Events) | ✓ | ✓ | ✓ | `eventId` | Zod |
| [`pipeline_failures`](Datasets-Pipeline-Failures) | ✓ | ✓ | ✓ | `pageId?` | Zod |
| [`pipeline_alerts`](Datasets-Pipeline-Alerts) | ✓ | ✓ | ✓ | `pageId?` | Zod |
| [`quarantine`](Datasets-Quarantine) | ✓* | ✓* | ✓* | `quarantineId` | Zod |
| [`structured_data`](Datasets-Structured-Data) | ✓ | ✓ | ✓ | `pageId` | Zod |
| [`security`](Datasets-Security) | ✓ | ✓ | ✓ | `pageId` | Zod |
| [`accessibility`](Datasets-Accessibility) | ✓ (base) | ✓ (+forms/focus) | ✓ (+wcag/axe) | `pageId` | Zod |
| [`performance`](Datasets-Performance) | — | ✓ | ✓ | `pageId` | Zod |
| [`render_state`](Datasets-Render-State) | — | — | ✓ | `pageId` | Zod |
| [`resources`](Datasets-Resources) | — | — | ✓* | `resId` | Zod |
| [`sitemaps`](Datasets-Sitemaps) | ✓* | ✓* | ✓* | `sitemapId` | Zod |
| [`sitemap_urls`](Datasets-Sitemap-Urls) | ✓* | ✓* | ✓* | `loc` | Zod |
| [`extraction`](Datasets-Extraction) | ✓* | ✓* | ✓* | `pageId`+`ruleId` | Zod |
| [`reconstruction_index`](Datasets-Reconstruction-Index) | ✓† | ✓† | ✓† | `pageId` | Zod |
| [`frontier_ledger`](Datasets-Frontier-Ledger) | opt | opt | opt | `url`, `pageId?` | Zod |
| [`robots`](Datasets-Robots) | opt | opt | opt | `origin` | Zod |

`*` pruned/written only when records exist · `†` built at finalization under default replay tier · `opt` the dataset is optional and may be absent.
Every emitted dataset now has a published Zod schema in `@caifrazier/atls-spec` (see
[schema-system.md](Spec-Schema-System)).

## All 22 datasets

Each dataset page combines the prose from the dataset chapter with a field table generated from the published JSON Schema, which is generated from the Zod schema.

| Dataset | Zod schema | Key | Top-level fields |
| --- | --- | --- | --- |
| [`page_metadata`](Datasets-Page-Metadata) | `PageMetadataRecordV1Schema` | `pageId` | 11 |
| [`navigation`](Datasets-Navigation) | `NavigationDatasetRecordV1Schema` | `pageId` | 7 |
| [`content`](Datasets-Content) | `ContentDatasetRecordV1Schema` | `pageId` | 11 |
| [`responses`](Datasets-Responses) | `ResponseRecordV1Schema` | `pageId` | 29 |
| [`assets`](Datasets-Assets) | `AssetRecordSchema` | `pageId`/`assetId` | 36 |
| [`structured_data`](Datasets-Structured-Data) | `StructuredDataDatasetRecordV1Schema` | `pageId` | 14 |
| [`technology`](Datasets-Technology) | `TechnologyDatasetRecordV1Schema` | `pageId` | 6 |
| [`security`](Datasets-Security) | `SecurityDatasetRecordV1Schema` | `pageId` | 12 |
| [`accessibility`](Datasets-Accessibility) | `AccessibilityDatasetRecordV1Schema` | `pageId` | 19 |
| [`performance`](Datasets-Performance) | `PerformanceDatasetRecordV1Schema` | `pageId` | 8 |
| [`render_state`](Datasets-Render-State) | `RenderStateDatasetRecordV1Schema` | `pageId` | 7 |
| [`resources`](Datasets-Resources) | `ResourceRecordV1Schema` | `resId` | 10 |
| [`sitemaps`](Datasets-Sitemaps) | `SitemapDatasetRecordV1Schema` | `sitemapId` | 14 |
| [`sitemap_urls`](Datasets-Sitemap-Urls) | `SitemapUrlDatasetRecordV1Schema` | `loc` | 8 |
| [`extraction`](Datasets-Extraction) | `ExtractionDatasetRecordV1Schema` | `pageId`+`ruleId` | 18 |
| [`events`](Datasets-Events) | `EventRecordV1Schema` | `eventId` | 14 |
| [`pipeline_failures`](Datasets-Pipeline-Failures) | `PipelineFailureRecordV1Schema` | `pageId?` | 10 |
| [`pipeline_alerts`](Datasets-Pipeline-Alerts) | `PipelineAlertRecordV1Schema` | `pageId?` | 10 |
| [`quarantine`](Datasets-Quarantine) | `QuarantineRecordV1Schema` | `quarantineId` | 8 |
| [`reconstruction_index`](Datasets-Reconstruction-Index) | `ReconstructionIndexRecordV1Schema` | `pageId` | 16 |
| [`frontier_ledger`](Datasets-Frontier-Ledger) | `FrontierLedgerRecordV1Schema` | `url`, `pageId?` | 11 |
| [`robots`](Datasets-Robots) | `RobotsDatasetRecordV1Schema` | `origin` | 19 |

_Last verified against the dataset Zod schemas: 2026-11-10._
