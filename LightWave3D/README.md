# LightWave 3D

Rendering LightWave scenes with the LightWave render node.

## Runners

| File | Runner | Extensions | Workload |
| --- | --- | --- | --- |
| `lightwave3d-render.renderbar.json` | LightWave 3D Render | `.lws` | CPU |

## Requirements

- LightWave 3D 2020 or newer, including the render node (`lwsn.exe`).
- The `executable` field uses the default installation path for LightWave
  2020.0.3. Adjust it to match the installed version.

## Notes

- The runner reads `FirstFrame`, `LastFrame` and `FrameStep` from the scene
  file. These values must be present in the file and match the templates in the
  runner.
- Adjust the variable names if your scene files use different labels.

## Import

Use **Import Runner…** in the renderBar task runner list and select
`lightwave3d-render.renderbar.json`. renderBar assigns a new id on import, so
the file can be imported more than once.
