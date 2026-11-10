> Canonical version: [caifrazier.com/docs/atls/schemas/summary.html](https://caifrazier.com/docs/atls/schemas/summary.html)

# summary.json schema

- **Archive path:** `summary.json`
- **Zod schema:** `AtlasSummarySchema`
- **JSON Schema:** [`summary.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/summary.v1.schema.json)
- **Prose reference:** [Root metadata files: `summary.json`](Spec-Root-Files#summaryjson)

## Fields

Generated from `summary.v1.schema.json` (built from `AtlasSummarySchema`). Nested fields are listed with their parent path. Presence is relative to the parent object.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `identity` | `object` | required |  |
| `identity.seedUrls` | `string[]` | required | Format `uri`. |
| `identity.primaryOrigin` | `string` | required | Format `uri`. |
| `identity.domain` | `string` | required |  |
| `identity.publicSuffix` | `string` | required |  |
| `crawlContext` | `object` | required |  |
| `crawlContext.specLevel` | `integer` | required | Minimum 0. |
| `crawlContext.completionReason` | `enum` | required | One of `finished`, `capped`, `error_budget`, `schema_budget_exhausted`, `manual`. |
| `crawlContext.endReason` | `enum` | optional | One of `complete`, `pageCap`, `timeBudget`, `circuitOpen`, `schemaBudget`, `manualStop`, `aborted`. |
| `crawlContext.skippedByReason` | `record<string, integer> \| null` | optional |  |
| `crawlContext.frontierEmptyAtStop` | `boolean` | optional |  |
| `crawlContext.stopConditionsTriggered` | `string[]` | optional |  |
| `crawlContext.completionInputs` | `object` | optional |  |
| `crawlContext.completionInputs.errorBudgetExceeded` | `boolean` | required |  |
| `crawlContext.completionInputs.budgetStopReason` | `string` | optional |  |
| `crawlContext.completionInputs.gracefulShutdown` | `boolean` | required |  |
| `crawlContext.completionInputs.maxPages` | `integer` | required |  |
| `crawlContext.completionInputs.pageCount` | `integer` | required | Minimum 0. |
| `crawlContext.completionInputs.queueHasPending` | `boolean` | required |  |
| `crawlContext.completionInputs.enqueuedCount` | `integer` | required | Minimum 0. |
| `crawlContext.completionInputs.visitedCount` | `integer` | required | Minimum 0. |
| `crawlContext.config` | `object` | required |  |
| `crawlContext.config.maxPages` | `integer` | optional |  |
| `crawlContext.config.maxDepth` | `integer` | optional |  |
| `crawlContext.config.robotsRespect` | `boolean` | required |  |
| `crawlContext.config.followExternal` | `boolean` | required |  |
| `crawlContext.config.concurrency` | `integer` | optional |  |
| `crawlContext.config.rps` | `number` | optional |  |
| `crawlContext.config.userAgent` | `string` | optional |  |
| `crawlContext.config.paramPolicy` | `enum` | optional | One of `sample`, `strip`, `keep`. |
| `crawlContext.config.blockList` | `string[]` | optional |  |
| `crawlContext.config.allowUrls` | `string[]` | optional |  |
| `crawlContext.config.denyUrls` | `string[]` | optional |  |
| `crawlContext.captureLimits` | `object` | optional |  |
| `crawlContext.captureLimits.maxBytesPerPage` | `number` | optional | Minimum 0. |
| `crawlContext.captureLimits.maxRequestsPerPage` | `integer` | optional | Minimum 0. |
| `crawlContext.captureLimits.maxAssetsPerPage` | `integer` | optional | Minimum 0. |
| `crawlContext.captureLimits.maxStructuredDataItems` | `integer` | optional | Minimum 0. |
| `crawlContext.captureLimits.renderTimeoutMs` | `number` | optional | Minimum 0. |
| `crawlContext.captureLimits.networkIdleMs` | `number` | optional | Minimum 0. |
| `stats` | `object` | required |  |
| `stats.totalPages` | `integer` | required | Minimum 0. |
| `stats.totalEdges` | `integer` | required | Minimum 0. |
| `stats.totalAssets` | `integer` | required | Minimum 0. |
| `stats.totalResponses` | `integer` | optional | Minimum 0. |
| `stats.totalErrors` | `integer` | required | Minimum 0. |
| `stats.totalAlerts` | `integer` | optional | Minimum 0. |
| `stats.totalEvents` | `integer` | optional | Minimum 0. |
| `stats.totalAccessibilityRecords` | `integer` | optional | Minimum 0. |
| `stats.totalAxeAuditRecords` | `integer` | optional | Minimum 0. |
| `stats.totalConsoleRecords` | `integer` | optional | Minimum 0. |
| `stats.totalStyleRecords` | `integer` | optional | Minimum 0. |
| `stats.totalStyleDefinitionRecords` | `integer` | optional | Minimum 0. |
| `stats.totalPerfRecords` | `integer` | optional | Minimum 0. |
| `stats.totalVectorPerformanceRecords` | `integer` | optional | Minimum 0. |
| `stats.totalPerformanceDatasetRecords` | `integer` | optional | Minimum 0. |
| `stats.totalNavigationRecords` | `integer` | optional | Minimum 0. |
| `stats.totalSecurityRecords` | `integer` | optional | Minimum 0. |
| `stats.totalDOMSnapshots` | `integer` | optional | Minimum 0. |
| `stats.totalResourceRecords` | `integer` | optional | Minimum 0. |
| `stats.totalContentRecords` | `integer` | optional | Minimum 0. |
| `stats.totalStructuredDataRecords` | `integer` | optional | Minimum 0. |
| `stats.totalTechnologyRecords` | `integer` | optional | Minimum 0. |
| `stats.totalRenderRecords` | `integer` | optional | Minimum 0. |
| `stats.totalAccTreeRecords` | `integer` | optional | Minimum 0. |
| `stats.totalSitemapRecords` | `integer` | optional | Minimum 0. |
| `stats.totalSitemapUrlRecords` | `integer` | optional | Minimum 0. |
| `stats.totalExtractionRecords` | `integer` | optional | Minimum 0. |
| `stats.totalQuarantineRecords` | `integer` | optional | Minimum 0. |
| `stats.totalRobotsRecords` | `integer` | optional | Minimum 0. |
| `stats.statusCodes` | `record<string, integer>` | required |  |
| `stats.renderModes` | `record<string, integer>` | required |  |
| `stats.paramPolicy` | `enum` | optional | Same shape as `crawlContext.config.paramPolicy`. |
| `performance` | `object` | required |  |
| `performance.avgRenderMs` | `number` | optional | Minimum 0. |
| `performance.maxDepthReached` | `integer` | required | Minimum 0. |
| `configSnapshot` | `object` | optional |  |
| `configSnapshot.requested` | `record<string, any>` | optional |  |
| `configSnapshot.effective` | `record<string, any>` | optional |  |
| `timestamps` | `object` | required |  |
| `timestamps.crawlStartedAt` | `string` | required | Format `date-time`. |
| `timestamps.crawlCompletedAt` | `string` | required | Format `date-time`. |
| `timestamps.crawlDurationMs` | `integer` | required | Minimum 0. |
