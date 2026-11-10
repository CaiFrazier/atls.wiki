> Canonical version: [caifrazier.com/docs/atls/conformance/issue-codes.html](https://caifrazier.com/docs/atls/conformance/issue-codes.html)

# Validation issue codes

Every issue code that `validate()` in `@caifrazier/atls-sdk` can report, extracted from `packages/atls-sdk/src/validate.ts`. The archive column lists the conformance archives whose expected default-run error codes include the code (`conformance/expected.json`). The last column links up to three documents that mention the code, specification chapters first.

| Code | Severity | Conformance archive | Documented in |
| --- | --- | --- | --- |
| `ASSET_ID_MISMATCH` | error | `writer-asset-id-1.2.atls` | [URL identity](Spec-URL-Identity), [Schema system](Spec-Schema-System), [Conformance suite](Conformance) |
| `ASSET_INVALID_REFERRER` | error | — | — |
| `BLOB_HASH_MISMATCH` | error | `corrupted-blob.atls` | [Conformance suite](Conformance) |
| `BLOB_NOT_FOUND` | error | `robots-missing-blob.atls` | [Conformance suite](Conformance) |
| `BLOB_PATH_INVALID` | error | — | — |
| `BLOB_UNREADABLE` | error | — | — |
| `CONTENT_SHA256_LOCALE_ORDER` | error | `writer-locale-order-1.2.atls` | [Storage and encoding](Spec-Storage-And-Encoding), [Schema system](Spec-Schema-System), [Conformance suite](Conformance) |
| `CONTENT_SHA256_MISMATCH` | error | `bad-content-sha256.atls` | [Conformance suite](Conformance) |
| `CONTENT_SHA256_MISSING` | error | — | — |
| `CORRUPTED_RECORDS` | error | — | — |
| `DATASET_CHECKSUM_MISMATCH` | error | — | — |
| `DATASET_SCHEMA_VIOLATION` | error | `writer-legacy-blob-ref-1.2.atls` | [Conformance suite](Conformance) |
| `DATASET_UNREADABLE` | error | — | — |
| `EDGE_BROKEN_LINK` | warning | — | — |
| `EDGE_INVALID_SOURCE` | error | — | — |
| `END_REASON_MISMATCH` | error | `end-reason-mismatch.atls` | [Conformance suite](Conformance) |
| `INTEGRITY_DEPRECATED_FIELD` | error | `writer-deprecated-digest-1.2.atls` | [Storage and encoding](Spec-Storage-And-Encoding), [Schema system](Spec-Schema-System), [Conformance suite](Conformance) |
| `LEGACY_BLOB_REF` | error | `legacy-blob-ref.atls`, `writer-legacy-blob-ref-1.2.atls`, `writer-legacy-blob-ref-1.2.atls`, `writer-legacy-blob-ref-1.2.atls`, `writer-legacy-blob-ref-1.2.atls`, `writer-legacy-blob-ref-1.2.atls`, `writer-legacy-blob-ref-1.2.atls`, `writer-legacy-blob-ref-1.2.atls` | [Storage and encoding](Spec-Storage-And-Encoding), [Schema system](Spec-Schema-System), [Conformance suite](Conformance) |
| `MANIFEST_COUNT_MISMATCH_ASSETS` | error | — | — |
| `MANIFEST_COUNT_MISMATCH_EDGES` | error | — | — |
| `MANIFEST_COUNT_MISMATCH_PAGES` | error | — | — |
| `MANIFEST_MISSING_FORMAT_VERSION` | error | — | — |
| `MANIFEST_MISSING_GENERATOR` | warning | — | — |
| `MANIFEST_MISSING_OWNER` | warning | — | — |
| `MANIFEST_MISSING_PARTS` | error | `missing-required-dataset.atls` | [Conformance suite](Conformance) |
| `MANIFEST_MISSING_VERSION` | error | — | — |
| `MANIFEST_STRICT_INVALID_FIELD` | error | — | — |
| `MANIFEST_STRICT_MISSING_FIELD` | error | — | — |
| `MANIFEST_UNSUPPORTED_FORMAT_VERSION` | error | — | — |
| `PART_CHECKSUM_MISMATCH` | error | `corrupted-part-checksum.atls` | [Conformance suite](Conformance) |
| `PART_CHECKSUM_MISSING` | error | — | — |
| `PART_CHECKSUM_UNEXPECTED` | error | — | — |
| `PART_FILE_MISSING` | error | — | — |
| `ROBOTS_BLOCKED_NO_COPY` | error | `robots-blocked-no-copy.atls` | [Conformance suite](Conformance) |
| `ROBOTS_DUPLICATE_ORIGIN` | error | `robots-duplicate-origin.atls` | [Conformance suite](Conformance) |
| `STRICT_BLOB_REF_INVALID_TYPE` | error | — | — |
| `STRICT_BLOB_REF_MISSING` | error | — | — |
| `STRICT_BLOB_REF_NON_CANONICAL` | error | — | — |
| `STRICT_NULL_FORBIDDEN` | error | — | — |
| `TRAILING_SLASH_DECLARATION` | error | `writer-trailing-slash-1.2.atls` | [URL identity](Spec-URL-Identity), [Schema system](Spec-Schema-System), [Conformance suite](Conformance) |
| `VALIDATION_FATAL` | error | — | — |

Behavior of each check is described in [Schema system: validation behavior](Spec-Schema-System#validation-behavior) and in the [SDK API reference](SDK-API).
