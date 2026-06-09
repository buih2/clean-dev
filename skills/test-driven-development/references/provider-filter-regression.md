# Provider/filter regression testing notes

Use when changing scanner, ingestion, or dashboard pipelines that apply common filters across multiple providers/sources.

## Durable pattern

1. Extract or export pure filter builders where possible (for example `buildLocationFilter`, `buildPostedDateFilter`) so tests can exercise policy without live network calls.
2. Add a RED test for the actual policy regression before editing production code:
   - allowed location passes
   - blocked location fails
   - remote exception behavior is explicit
   - within-window timestamps pass
   - older timestamps fail
   - missing provider metadata behavior is explicit (usually pass for manual review unless the user requested strict exclusion)
3. For provider-specific metadata, add a fixture test proving normalized jobs preserve the field the shared filter needs (for example `postedAt` from `first_published`, `createdAt`, `published_on`, etc.).
4. Apply the shared filter in the central aggregation loop, not separately in each provider, unless the source requires API-side filtering.
5. Add scan summary counters for any new filter dimension so operators can tell whether jobs were removed by title, location, date/time, dedup, etc.
6. Verify with:
   - targeted filter/provider tests
   - syntax checks for changed provider files
   - the project’s quick/full suite
   - one representative dry-run when it is safe and non-mutating

## Pitfalls

- Do not assume provider metadata names are consistent. Normalize to a common field and keep conservative fallbacks.
- Do not filter out jobs with missing posted dates unless explicitly required; many ATS feeds omit posting timestamps.
- Avoid duplicating location/time logic inside each provider. Providers should normalize data; the scanner/aggregator should enforce shared policy.
- If a dashboard or report is rebuilt from retained scan history, reapply the same filters there too; otherwise old pre-filter rows can reappear even after scanner filters are fixed.
- Be explicit about remote-location precedence: remote should not automatically override hard foreign-location blocks (US/UK/EU), even if it can allow Canadian remote roles outside the primary province.
