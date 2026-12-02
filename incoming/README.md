# Import BakeryProduction releases

## Current: v29 — one model / three operating scenarios

Upload **Bakery_v29_ONE_MODEL.zip** into this `incoming/` directory via GitHub **Add file → Upload files** and commit it to `main`. The file must keep this exact name.

The workflow [Import BakeryProduction v29 one-model release](../.github/workflows/import-v29.yml) validates:
- exactly one ALP file (`Bakery_v29_ONE_MODEL.alp`),
- at least 20 PNG resources beside it,
- 165 embedded Main objects, 161 connectors and 48 semantic labels.

After validation it commits the entire model to `releases/v29/`.

If GitHub Actions cannot push, enable **Settings → Actions → General → Workflow permissions → Read and write permissions** and rerun.

**v23 (historical):** its own workflow still supports `Bakery_v23_FINAL_COMPLETE.zip`. Do not confuse this historical archive with v29.

AnyLogic compilation and actual run results are **not** verified by these XML checks.
