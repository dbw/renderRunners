# Maya

Rendering Maya scenes with the Maya batch renderer.

## Runners

| File | Runner | Extensions | Workload |
| --- | --- | --- | --- |
| `maya-render.renderbar.json` | Maya Render | `.ma`, `.mb` | CPU |

## Requirements

- Autodesk Maya 2025 or newer.
- The `executable` field uses the default installation path for Maya 2025.
  Adjust it to match the installed version.

## Notes

- The runner reads the frame range from a `Render Range` line in the scene
  file, for example `Render Range 1 120 1`.
- `-b` sets the frame step and `-rd` writes the rendered frames to the folder
  containing the scene.

## Import

Use **Import Runner…** in the renderBar task runner list and select
`maya-render.renderbar.json`. renderBar assigns a new id on import, so the file
can be imported more than once.
