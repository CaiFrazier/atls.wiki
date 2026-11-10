> Canonical version: [caifrazier.com/docs/atls/schemas/manifest.html](https://caifrazier.com/docs/atls/schemas/manifest.html)

# manifest.json schema

- **Archive path:** `manifest.json`
- **Zod schema:** `AtlasManifestV1Schema`
- **JSON Schema:** [`manifest.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/manifest.v1.schema.json)
- **Prose reference:** [Root metadata files: `manifest.json`](Spec-Root-Files#manifestjson)

## Fields

Generated from `manifest.v1.schema.json` (built from `AtlasManifestV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `datasetId` | `string` | optional |  |
| `crawlId` | `string` | optional |  |
| `mode` | `enum` | optional | One of `raw`, `import`, `prerender`, `full`. |
| `atlasVersion` | `string` | required | Pattern `^v?\d+(\.\d+)?$`. |
| `formatVersion` | `string` | required |  |
| `specVersion` | `string` | optional |  |
| `schemaVersion` | `string` | optional |  |
| `incomplete` | `boolean` | optional |  |
| `owner` | `object` | required |  |
| `owner.name` | `string` | required |  |
| `consumers` | `string[]` | required |  |
| `source` | `object` | optional | Extra keys allowed (passthrough). |
| `source.sourceType` | `enum` | required | One of `warc`, `native`. |
| `packs` | `(record<string, any>)[]` | optional |  |
| `identity` | `object` | optional | Extra keys allowed (passthrough). |
| `identity.primary_origin` | `string` | optional |  |
| `identity.primaryOrigin` | `string` | optional |  |
| `identity.domain` | `string` | optional |  |
| `identity.publicSuffix` | `string` | optional |  |
| `identity.seed_urls` | `string[]` | optional |  |
| `identity.seedUrls` | `string[]` | optional |  |
| `siteRoot` | `string` | optional |  |
| `scope` | `object` | optional | Extra keys allowed (passthrough). |
| `scope.seeds` | `string[]` | optional |  |
| `scope.allow` | `string[]` | optional |  |
| `scope.deny` | `string[]` | optional |  |
| `scope.block_params` | `string[]` | optional |  |
| `scope.follow_external` | `boolean` | optional |  |
| `scope.max_pages` | `number` | optional |  |
| `scope.max_depth` | `number` | optional |  |
| `crawlerSettings` | `object` | optional | Extra keys allowed (passthrough). |
| `crawlerSettings.render_mode` | `string` | optional |  |
| `crawlerSettings.robots_policy` | `string` | optional |  |
| `crawlerSettings.robots_override` | `boolean` | optional |  |
| `crawlerSettings.user_agent` | `string` | optional |  |
| `crawlerSettings.concurrency` | `number` | optional |  |
| `crawlerSettings.rps` | `number` | optional |  |
| `crawlerSettings.replay_tier` | `string` | optional |  |
| `crawlerSettings.cpu_slowdown_multiplier` | `number` | optional |  |
| `crawlerSettings.network_conditions` | `enum` | optional | One of `none`, `mobile-4g`, `mobile-3g`, `mobile-2g`, `slow-2g`. |
| `urlNormalization` | `object` | optional | Extra keys allowed (passthrough). |
| `urlNormalization.lowercase_host` | `boolean` | optional |  |
| `urlNormalization.remove_default_port` | `boolean` | optional |  |
| `urlNormalization.strip_fragment` | `boolean` | optional |  |
| `urlNormalization.remove_trailing_slash` | `boolean` | optional |  |
| `urlNormalization.trailing_slash` | `string` | optional |  |
| `urlNormalization.sort_query_params` | `boolean` | optional |  |
| `urlNormalization.querystring_policy` | `string` | optional |  |
| `urlNormalization.blocked_query_params` | `string[]` | optional |  |
| `crawlContext` | `object` | optional | Extra keys allowed (passthrough). |
| `crawlContext.mode` | `enum` | optional | One of `raw`, `import`, `prerender`, `full`. |
| `crawlContext.robots` | `boolean` | optional |  |
| `crawlContext.maxPages` | `number` | optional |  |
| `crawlContext.maxDepth` | `number` | optional |  |
| `crawlContext.followExternal` | `boolean` | optional |  |
| `crawlContext.concurrency` | `number` | optional |  |
| `crawlContext.rps` | `number` | optional |  |
| `crawlContext.userAgent` | `string` | optional |  |
| `crawlContext.urlNormalization` | `string` | optional |  |
| `crawlContext.urlNormalizationRules` | `string[]` | optional |  |
| `crawlContext.paramPolicy` | `enum` | optional | One of `keep`, `sample`, `strip`. |
| `crawlContext.parameterBlockList` | `string[]` | optional |  |
| `crawlContext.allowUrls` | `string[]` | optional |  |
| `crawlContext.denyUrls` | `string[]` | optional |  |
| `crawlStartedAt` | `string` | optional |  |
| `crawlCompletedAt` | `string` | optional |  |
| `producer` | `object` | optional | Extra keys allowed (passthrough). |
| `producer.name` | `string` | required |  |
| `producer.version` | `string` | required |  |
| `producer.build` | `string` | required |  |
| `producer.git_hash` | `string` | optional |  |
| `producer.command_line` | `string` | optional |  |
| `environment` | `object` | optional | Extra keys allowed (passthrough). |
| `environment.device` | `enum` | required | One of `desktop`, `mobile`. |
| `environment.viewport` | `object` | required |  |
| `environment.viewport.width` | `number` | required |  |
| `environment.viewport.height` | `number` | required |  |
| `environment.user_agent` | `string` | required |  |
| `environment.locale` | `string` | required |  |
| `environment.timezone` | `string` | required |  |
| `environment.accept_language` | `string` | required |  |
| `environment.cpu_throttling` | `number \| null` | optional |  |
| `environment.network_conditions` | `enum` | optional | One of `none`, `mobile-4g`, `mobile-3g`, `mobile-2g`, `slow-2g`. |
| `environment.network_profile` | `object` | optional | Extra keys allowed (passthrough). |
| `environment.network_profile.name` | `string` | required |  |
| `environment.network_profile.download_kbps` | `number` | required |  |
| `environment.network_profile.upload_kbps` | `number` | required |  |
| `environment.network_profile.latency_ms` | `number` | required |  |
| `environment.consent_state` | `object` | optional | Extra keys allowed (passthrough). |
| `environment.consent_state.cookies_enabled` | `boolean` | required |  |
| `environment.consent_state.do_not_track` | `boolean` | required |  |
| `environment.consent_state.gdpr_mode` | `boolean` | optional |  |
| `environment.browser` | `object` | required | Extra keys allowed (passthrough). |
| `environment.browser.name` | `string` | required |  |
| `environment.browser.version` | `string` | required |  |
| `environment.browser.headless` | `boolean` | required |  |
| `environment.platform` | `object` | required | Extra keys allowed (passthrough). |
| `environment.platform.os` | `string` | required |  |
| `environment.platform.arch` | `string` | required |  |
| `environment.platform.node_version` | `string` | required |  |
| `privacyPolicy` | `object` | optional |  |
| `privacyPolicy.stripCookies` | `boolean` | required |  |
| `privacyPolicy.stripAuthHeaders` | `boolean` | required |  |
| `privacyPolicy.redactInputs` | `boolean` | required |  |
| `privacyPolicy.redactPii` | `boolean` | required |  |
| `privacyPolicy.redactForms` | `boolean` | optional |  |
| `robotsPolicy` | `object` | optional |  |
| `robotsPolicy.respect` | `boolean` | optional |  |
| `robotsPolicy.overridesUsed` | `boolean` | optional |  |
| `robotsPolicy.overrideReason` | `string` | optional |  |
| `robotsPolicy.mode` | `enum` | optional | One of `lenient`, `strict`. |
| `robotsPolicy.modeSource` | `enum` | optional | One of `default`, `config`, `flag`. |
| `robotsPolicy.failClosed` | `boolean` | optional |  |
| `robotsPolicy.retryAttempts` | `integer` | optional | Minimum 0. |
| `robotsPolicy.keepLastGood` | `boolean` | optional |  |
| `compareCompatibility` | `record<string, any>` | optional |  |
| `crawlConfigHash` | `string` | optional |  |
| `hashing` | `object` | required |  |
| `hashing.algorithm` | `string` | required |  |
| `hashing.urlKeyAlgo` | `string` | required |  |
| `hashing.rawHtmlHash` | `string` | required |  |
| `hashing.domHash` | `string` | required |  |
| `parts` | `record<string, string[]>` | required |  |
| `schemas` | `record<string, string>` | required |  |
| `datasets` | `record<string, object>` | optional |  |
| `datasets.<key>.name` | `string` | optional |  |
| `datasets.<key>.partCount` | `integer` | optional | Minimum 0. |
| `datasets.<key>.recordCount` | `integer` | optional | Minimum 0. |
| `datasets.<key>.bytes` | `integer` | optional | Minimum 0. |
| `datasets.<key>.schema` | `string` | optional |  |
| `datasets.<key>.schemaVersion` | `string` | optional |  |
| `datasets.<key>.schemaHash` | `string` | optional |  |
| `datasets.<key>.present` | `boolean` | optional |  |
| `datasets.<key>.parts` | `integer` | optional | Minimum 0. |
| `datasets.<key>.sidecarUri` | `string` | optional |  |
| `datasets.<key>.sidecarSha256` | `string \| null` | optional |  |
| `datasets.<key>.integrity` | `object` | optional |  |
| `datasets.<key>.integrity.algorithm` | `string` | required |  |
| `datasets.<key>.integrity.checksums` | `record<string, string>` | required |  |
| `capabilities` | `object` | optional | Extra keys allowed (passthrough). |
| `capabilities.renderModes` | `enum[]` | required | One of `raw`, `import`, `prerender`, `full`. |
| `capabilities.modesUsed` | `enum[]` | required | One of `raw`, `import`, `prerender`, `full`. |
| `capabilities.specLevel` | `enum` | required | One of `1`, `2`, `3`. |
| `capabilities.dataSets` | `string[]` | required |  |
| `capabilities.robots` | `object` | required | Extra keys allowed (passthrough). |
| `capabilities.robots.respectsRobotsTxt` | `boolean` | required |  |
| `capabilities.robots.overrideUsed` | `boolean` | required |  |
| `coverage` | `object` | optional | Extra keys allowed (passthrough). |
| `coverage.matrix` | `object[]` | required |  |
| `coverage.matrix[].part` | `string` | required |  |
| `coverage.matrix[].expected` | `boolean` | required |  |
| `coverage.matrix[].present` | `boolean` | required |  |
| `coverage.matrix[].rowCount` | `integer` | required | Minimum 0. |
| `coverage.matrix[].coveragePct` | `number` | optional |  |
| `coverage.matrix[].reasonIfAbsent` | `string` | optional |  |
| `coverage.totalPages` | `integer` | required | Minimum 0. |
| `coverage.totalEdges` | `integer` | required | Minimum 0. |
| `coverage.totalAssets` | `integer` | required | Minimum 0. |
| `coverage.successfulPages` | `integer` | required | Minimum 0. |
| `coverage.failedStatusPages` | `integer` | required | Minimum 0. |
| `coverage.pagesWithErrors` | `integer` | required | Minimum 0. |
| `coverage.incomplete` | `boolean` | required |  |
| `coverage.truncatedParts` | `string[]` | optional |  |
| `sitemapCoverage` | `enum` | optional | One of `absent`, `failed`, `partial`, `complete`. |
| `configIncluded` | `boolean` | required |  |
| `redactionApplied` | `boolean` | required |  |
| `storage` | `object` | optional | Extra keys allowed (passthrough). |
| `storage.compression` | `object` | optional |  |
| `storage.compression.algorithm` | `string` | required |  |
| `storage.compression.level` | `integer` | optional |  |
| `storage.blobFormat` | `enum` | optional | One of `zst`, `tar.zst`. |
| `storage.replayTier` | `enum` | optional | One of `html`, `html+css`, `full`. |
| `storage.contentAddressing` | `enum` | optional | One of `on`, `off`. |
| `storage.imagePolicy` | `enum` | optional | One of `none`, `dimensions`, `full`. |
| `storage.maxImageBytes` | `integer` | optional | Minimum 0. |
| `storage.media` | `object` | optional | Extra keys allowed (passthrough). |
| `storage.media.location` | `string` | required |  |
| `storage.media.formats` | `string[]` | required |  |
| `storage.blobs` | `object` | optional |  |
| `storage.blobs.enabled` | `boolean` | required |  |
| `storage.blobs.format` | `string` | optional |  |
| `notes` | `string[]` | required |  |
| `integrity` | `object` | required | Extra keys allowed (passthrough). |
| `integrity.algorithm` | `string` | optional |  |
| `integrity.contentSha256` | `string` | optional |  |
| `integrity.archiveSha256` | `string` | optional |  |
| `integrity.auditHash` | `string` | optional |  |
| `integrity.files` | `record<string, string>` | required |  |
| `createdAt` | `string` | required |  |
| `generator` | `string` | required |  |
