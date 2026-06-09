# Static dashboard state-regeneration debugging pattern

Use when a web dashboard has client actions that update JSON/state files but the visible dashboard is generated static HTML/JSON.

## Symptom

- Browser actions return success and persisted state files change.
- Refresh still shows old counts, old tabs, or stale job status.
- Direct inspection shows state files newer than `index.html` / generated `jobs.json`.

## Investigation recipe

1. Compare modification times and counts across layers:
   - persisted state files, e.g. `applied-jobs.json`, `unsuitable-jobs.json`
   - generated artifacts, e.g. `index.html`, `jobs.json`
   - served HTTP response size/content
2. Reproduce through the real POST endpoint, not just by editing files.
3. Verify whether the endpoint only writes state or also rebuilds generated artifacts.
4. Add a regression test around the HTTP handler or state-changing function: after a POST, assert the generator/regeneration hook ran and the generated artifact changed.

## Fix pattern

After every state-changing endpoint:

1. Save the canonical state file(s).
2. Regenerate static dashboard artifacts under a lock to avoid concurrent writes.
3. Return JSON that clearly indicates regeneration succeeded, e.g. `{ "ok": true, "regenerated": true }`.
4. If regeneration fails after state was saved, return a clear 500 message saying state was saved but static regeneration failed.

## Verification

- Run the targeted server/handler regression test.
- Run the dashboard generator tests.
- Hit the real local endpoint with a temporary record, verify:
  - state file contains the temporary record after add
  - generated `jobs.json` / `index.html` reflect it
  - removing/restoring also regenerates
  - no temporary fixture remains
