> Canonical version: [caifrazier.com/docs/atls/](https://caifrazier.com/docs/atls/)

# Atlas

An open, portable archive format for website crawls. An `.atls` file is a ZIP of Zstandard-compressed JSON Lines dataset parts plus content-addressed blobs.

## Getting started

- [Atlas archive format](Atlas-Archive-Format)
- [Repository overview](Overview)
- [Reading archives](Guide-Reading-Archives)

## Specification 1.3

- [Specification index](Spec)
- [Archive structure](Spec-Archive-Structure)
- [Storage and encoding](Spec-Storage-And-Encoding)
- [Identity and keys](Spec-Identity-And-Keys)
- [URL identity](Spec-URL-Identity)
- [Root metadata files](Spec-Root-Files)
- [Schema system](Spec-Schema-System)
- [Format versioning](Spec-Versioning)
- [Changelog](Spec-Changelog)

## Datasets reference

- [Overview and presence](Datasets)

### Datasets

- [`page_metadata`](Datasets-Page-Metadata)
- [`navigation`](Datasets-Navigation)
- [`content`](Datasets-Content)
- [`responses`](Datasets-Responses)
- [`assets`](Datasets-Assets)
- [`structured_data`](Datasets-Structured-Data)
- [`technology`](Datasets-Technology)
- [`security`](Datasets-Security)
- [`accessibility`](Datasets-Accessibility)
- [`performance`](Datasets-Performance)
- [`render_state`](Datasets-Render-State)
- [`resources`](Datasets-Resources)
- [`sitemaps`](Datasets-Sitemaps)
- [`sitemap_urls`](Datasets-Sitemap-Urls)
- [`extraction`](Datasets-Extraction)
- [`events`](Datasets-Events)
- [`pipeline_failures`](Datasets-Pipeline-Failures)
- [`pipeline_alerts`](Datasets-Pipeline-Alerts)
- [`quarantine`](Datasets-Quarantine)
- [`reconstruction_index`](Datasets-Reconstruction-Index)
- [`frontier_ledger`](Datasets-Frontier-Ledger)
- [`robots`](Datasets-Robots)


### Root file schemas

- [`manifest.json`](Schemas-Manifest)
- [`summary.json`](Schemas-Summary)
- [`capabilities.v1.json`](Schemas-Capabilities)
- [`provenance.v1.jsonl.zst`](Schemas-Provenance)

## Packages and SDK

- [@caifrazier/atls-spec](Packages-Atls-Spec)
- [@caifrazier/atls-sdk](SDK)
- [SDK API reference](SDK-API)
- [SDK quick reference](SDK-Quick-Reference)
- [SDK changelog](SDK-Changelog)

## Validation and conformance

- [Conformance suite](Conformance)
- [Validation issue codes](Conformance-Issue-Codes)

## Versioning

- [Package and format versions](Versioning)
- [Releasing](Versioning-Releasing)

## Roadmap

- [Open questions](Open-Questions)

## Project

- [Contributing](Project-Contributing)
- [Security policy](Project-Security)
- [Specification license](Project-License)
