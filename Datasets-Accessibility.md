> Canonical version: [caifrazier.com/docs/atls/datasets/accessibility.html](https://caifrazier.com/docs/atls/datasets/accessibility.html)

# accessibility

- **Directory:** `accessibility/`
- **Key:** `pageId`
- **Presence by render mode:** raw ✓ (base) · prerender ✓ (+forms/focus) · full ✓ (+wcag/axe)
- **Zod schema:** `AccessibilityDatasetRecordV1Schema`
- **JSON Schema:** [`accessibility.v1.schema.json`](https://caifrazier.com/docs/atls/schemas/json/accessibility.v1.schema.json)

## Description


WCAG audit. Schema: `AccessibilityDatasetRecordV1Schema`. Key: `pageId` (`z.string().uuid()`). Field depth grows
with render mode.

**Base (all modes):** `pageId`, `pageUrl`, `missingAltCount`, `headingOrder[]`,
`landmarks` (`header`, `nav`, `main`, `aside`, `footer` booleans), `roles` (ARIA role → count),
`missingAltSources[]`.

**Prerender additions:** `contrastViolations[]` (`{selector, fg, bg, ratio, level (AA|AAA)}`),
`ariaIssues[]`, `lang`, `focusOrder[]` (`{selector, tabindex}`),
`formControls` (`totalInputs`, `missingLabel`, `inputsMissingLabel[]`, autocomplete/constraint
counts, `elements[] {selector, tag, type, required, hasLabel, autocomplete, hasConstraint}`).

**Full additions:** `wcagData` (full WCAG dict), `axe` (complete axe-core result:
violations/passes/incomplete/inapplicable), `auditEngine {name, version}`, `wcagVersion`,
`auditProfile` (`basic|essential|full|custom`), `auditedAt`, `_meta`.

> Known issue: `contrastViolations` over-reports (~87% false positives) because the detector
> ignores transparent backgrounds and mis-pairs foreground color. Prefer `axe` contrast rules.

## Fields

Generated from `accessibility.v1.schema.json` (built from `AccessibilityDatasetRecordV1Schema`). Nested fields are listed with their parent path. Presence is relative to the parent object. Cross-field rules written as Zod refinements do not appear in JSON Schema and are described above.

| Field | Type | Presence | Constraints |
| --- | --- | --- | --- |
| `pageId` | `string` | required | Format `uuid`. |
| `pageUrl` | `string` | required | Format `uri`. |
| `missingAltCount` | `integer` | required | Minimum 0. |
| `headingOrder` | `enum[]` | required | One of `H1`, `H2`, `H3`, `H4`, `H5`, `H6`. |
| `landmarks` | `object` | required |  |
| `landmarks.header` | `boolean` | optional |  |
| `landmarks.nav` | `boolean` | optional |  |
| `landmarks.main` | `boolean` | optional |  |
| `landmarks.aside` | `boolean` | optional |  |
| `landmarks.footer` | `boolean` | optional |  |
| `roles` | `record<string, integer>` | required |  |
| `missingAltSources` | `string[]` | optional |  |
| `contrastViolations` | `object[]` | optional |  |
| `contrastViolations[].selector` | `string` | required |  |
| `contrastViolations[].fg` | `string` | optional |  |
| `contrastViolations[].bg` | `string` | optional |  |
| `contrastViolations[].ratio` | `number` | required | Minimum 0. |
| `contrastViolations[].level` | `enum` | required | One of `AA`, `AAA`. |
| `ariaIssues` | `string[]` | optional |  |
| `lang` | `string \| null` | optional |  |
| `focusOrder` | `object[] \| null` | optional |  |
| `focusOrder[].selector` | `string` | required |  |
| `focusOrder[].tabindex` | `integer` | required |  |
| `formControls` | `object \| null` | optional |  |
| `formControls.totalInputs` | `integer` | required | Minimum 0. |
| `formControls.missingLabel` | `integer` | required | Minimum 0. |
| `formControls.inputsMissingLabel` | `string[]` | required |  |
| `formControls.missingAutocomplete` | `integer` | optional | Minimum 0. |
| `formControls.inputsMissingAutocomplete` | `string[]` | optional |  |
| `formControls.requiredInputs` | `integer` | optional | Minimum 0. |
| `formControls.requiredWithoutConstraint` | `integer` | optional | Minimum 0. |
| `formControls.inputsWithPattern` | `integer` | optional | Minimum 0. |
| `formControls.elements` | `object[]` | optional |  |
| `formControls.elements[].selector` | `string` | required |  |
| `formControls.elements[].tag` | `enum` | required | One of `input`, `textarea`, `select`. |
| `formControls.elements[].type` | `string` | optional |  |
| `formControls.elements[].required` | `boolean` | required |  |
| `formControls.elements[].hasLabel` | `boolean` | required |  |
| `formControls.elements[].autocomplete` | `string` | optional |  |
| `formControls.elements[].hasConstraint` | `boolean` | required |  |
| `wcagData` | `record<string, JSON value> \| null` | optional |  |
| `axe` | `object` | optional |  |
| `axe.pageUrl` | `string` | required |  |
| `axe.pageId` | `string` | required |  |
| `axe.normalizedUrl` | `string` | optional |  |
| `axe.auditEngine` | `enum` | required | One of `cartographer`, `axe`, `hybrid`. |
| `axe.axeVersion` | `string` | required |  |
| `axe.renderMode` | `enum` | required | One of `raw`, `import`, `prerender`, `full`. |
| `axe.auditedAt` | `string` | required |  |
| `axe.summary` | `object` | required |  |
| `axe.summary.violations` | `integer` | required | Minimum 0. |
| `axe.summary.passes` | `integer` | required | Minimum 0. |
| `axe.summary.incomplete` | `integer` | required | Minimum 0. |
| `axe.summary.inapplicable` | `integer` | required | Minimum 0. |
| `axe.summary.impact` | `object` | required |  |
| `axe.summary.impact.critical` | `integer` | required | Minimum 0. |
| `axe.summary.impact.serious` | `integer` | required | Minimum 0. |
| `axe.summary.impact.moderate` | `integer` | required | Minimum 0. |
| `axe.summary.impact.minor` | `integer` | required | Minimum 0. |
| `axe.testEngine` | `object` | required |  |
| `axe.testEngine.name` | `string` | required |  |
| `axe.testEngine.version` | `string` | required |  |
| `axe.testRunner` | `object` | optional |  |
| `axe.testRunner.name` | `string` | required |  |
| `axe.testRunner.version` | `string` | required |  |
| `axe.testEnvironment` | `record<string, string \| number \| boolean \| null>` | optional |  |
| `axe.toolOptions` | `record<string, JSON value>` | optional |  |
| `axe.violations` | `object[]` | required |  |
| `axe.violations[].id` | `string` | required |  |
| `axe.violations[].impact` | `enum \| null` | optional | One of `minor`, `moderate`, `serious`, `critical`. |
| `axe.violations[].description` | `string` | required |  |
| `axe.violations[].help` | `string` | required |  |
| `axe.violations[].helpUrl` | `string` | required |  |
| `axe.violations[].tags` | `string[]` | optional |  |
| `axe.violations[].nodes` | `object[]` | required |  |
| `axe.violations[].nodes[].target` | `string[]` | required |  |
| `axe.violations[].nodes[].html` | `string` | optional |  |
| `axe.violations[].nodes[].impact` | `enum \| null` | optional | Same shape as `axe.violations[].impact`. |
| `axe.violations[].nodes[].failureSummary` | `string` | optional |  |
| `axe.violations[].nodes[].any` | `object[]` | optional |  |
| `axe.violations[].nodes[].any[].id` | `string` | required |  |
| `axe.violations[].nodes[].any[].impact` | `enum \| null` | optional | Same shape as `axe.violations[].impact`. |
| `axe.violations[].nodes[].any[].message` | `string` | required |  |
| `axe.violations[].nodes[].any[].data` | `JSON value \| null` | optional |  |
| `axe.violations[].nodes[].any[].relatedNodes` | `object[]` | optional |  |
| `axe.violations[].nodes[].any[].relatedNodes[].target` | `string[]` | required |  |
| `axe.violations[].nodes[].any[].relatedNodes[].html` | `string` | optional |  |
| `axe.violations[].nodes[].all` | `object[]` | optional | Same shape as `axe.violations[].nodes[].any[]`. |
| `axe.violations[].nodes[].none` | `object[]` | optional | Same shape as `axe.violations[].nodes[].any[]`. |
| `axe.passes` | `object[]` | optional | Same shape as `axe.violations[]`. |
| `axe.incomplete` | `object[]` | optional | Same shape as `axe.violations[]`. |
| `axe.inapplicable` | `object[]` | optional | Same shape as `axe.violations[]`. |
| `auditEngine` | `object` | optional |  |
| `auditEngine.name` | `string` | required |  |
| `auditEngine.version` | `string` | required |  |
| `wcagVersion` | `string` | optional |  |
| `auditProfile` | `enum` | optional | One of `basic`, `essential`, `full`, `custom`. |
| `auditedAt` | `string` | optional | Format `date-time`. |
| `_meta` | `object` | optional |  |
| `_meta.fieldOrigins` | `record<string, enum>` | required |  |
