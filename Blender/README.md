# Blender

Batch rendering for Blender scenes.

## Runners

| File | Runner | Extensions | Workload |
| --- | --- | --- | --- |
| `blender-render.renderbar.json` | Blender | `.blend` | CPU + GPU |

## Requirements

- Blender 4.2 or newer.
- The `executable` field uses the default installation path for Blender 4.2.
  Adjust it to match the installed Blender version.

## Notes

- The runner starts Blender in background mode and renders the complete frame
  range with `-a`.
- Output files are written next to the `.blend` file using the
  `<fileStem>_####` naming pattern.

## Import

Use **Import Runner…** in the renderBar task runner list and select
`blender-render.renderbar.json`. renderBar assigns a new id on import, so the
file can be imported more than once.
