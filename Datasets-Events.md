> Canonical version: [caifrazier.com/docs/atls/datasets/events.html](https://caifrazier.com/docs/atls/datasets/events.html)

# events

- **Directory:** `events/`
- **Key:** `eventId`
- **Presence by render mode:** raw ✓ · prerender ✓ · full ✓
- **Zod schema:** `EventRecordV1Schema`
- **JSON Schema:** [`events.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/events.v1.schema.json)

## Description


Operational telemetry. Schema: `EventRecordV1Schema`. Key: `eventId` (`z.string()`, not a UUID
check). Optional `pageId` (`z.string().uuid()`). The reference producer always writes this dataset.

- `eventId` · `crawlId` · `occurredAt` · `eventType` (enum) · `severity`
  (`info|warn|error|critical`) · `message`.
- `url`, `hostname`, `pageId`, `details` (record).
- `metrics`: `durationMs`, `memoryRssMb`, `queueDepth`, `concurrentRequests`.
- `rateLimit`, `challenge`, `resourceUsage` — free-form context maps on the relevant events.

`eventType` values include `crawl.*`, `page.*`, `render.*`, `rateLimit.*`, `backpressure.*`,
`resource.*`, `network.*`, `validation.*`, `checkpoint.*`, `observability.*` (full enum in
`types.ts`).

## Fields

Generated from `events.v1.schema.json` (built from `EventRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `eventId` | `string` | required |  |
| `crawlId` | `string` | required |  |
| `occurredAt` | `string` | required | Format `date-time`. |
| `eventType` | `enum` | required | One of `crawl.started`, `crawl.paused`, `crawl.resumed`, `crawl.completed`, `crawl.aborted`, `page.fetch_started`, `page.fetch_completed`, `page.render_started`, `page.render_completed`, `page.extract_completed`, `page.write_completed`, `page.write_skipped`, `asset.write_completed`, `render.success`, `render.failure`, `render.timeout`, `render.challenge_detected`, `render.challenge_resolved`, `render.degraded_capture`, `rate_limit.hit`, `rate_limit.backoff`, `rate_limit.resumed`, `backpressure.engaged`, `backpressure.lifted`, `backpressure.applied`, `backpressure.released`, `resource.limit_exceeded`, `resource.memory_pressure_high`, `resource.memory_pressure_normal`, `resource.browser_context_recycled`, `network.error`, `network.dns_failed`, `network.ssl_error`, `network.connection_timeout`, `validation.warning`, `validation.error`, `extraction.failed`, `checkpoint.saved`, `checkpoint.loaded`, `checkpoint.failed`, `observability.heartbeat`, `observability.metrics_snapshot`. |
| `severity` | `enum` | required | One of `info`, `warn`, `error`, `critical`. |
| `url` | `string` | optional |  |
| `hostname` | `string` | optional |  |
| `pageId` | `string` | optional | Format `uuid`. |
| `message` | `string` | required |  |
| `details` | `record<string, JSON value>` | optional |  |
| `metrics` | `object` | optional |  |
| `metrics.durationMs` | `number` | optional | Minimum 0. |
| `metrics.memoryRssMb` | `number` | optional | Minimum 0. |
| `metrics.queueDepth` | `integer` | optional | Minimum 0. |
| `metrics.concurrentRequests` | `integer` | optional | Minimum 0. |
| `rateLimit` | `object` | optional |  |
| `rateLimit.host` | `string` | required |  |
| `rateLimit.statusCode` | `integer` | optional |  |
| `rateLimit.retryAfter` | `number` | optional |  |
| `rateLimit.backoffMs` | `number` | optional |  |
| `rateLimit.attempts` | `integer` | optional |  |
| `challenge` | `object` | optional |  |
| `challenge.provider` | `string \| null` | optional |  |
| `challenge.detectionConfidence` | `enum` | required | One of `high`, `medium`, `low`. |
| `challenge.resolutionAttempted` | `boolean` | required |  |
| `challenge.resolutionSuccess` | `boolean` | optional |  |
| `challenge.waitDurationMs` | `number` | optional |  |
| `resourceUsage` | `object` | optional |  |
| `resourceUsage.cpuPercent` | `number` | optional |  |
| `resourceUsage.memoryHeapMb` | `number` | optional |  |
| `resourceUsage.memoryExternalMb` | `number` | optional |  |
| `resourceUsage.gcDurationMs` | `number` | optional |  |
