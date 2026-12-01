# Blackmagic Fusion

Rendering Fusion compositions with the Fusion Render Node.

## Runners

| File | Runner | Extensions | Workload |
| --- | --- | --- | --- |
| `fusion-render.renderbar.json` | Blackmagic Fusion Render | `.comp`, `.dfq` | CPU + GPU |

## Requirements

- Blackmagic Design Fusion 21 or newer, including the Fusion Render Node.
- The `executable` field uses the default installation path for Fusion Render
  Node 21. Adjust it to match the installed version.

## Notes

- The runner uses the first and last frame and the frame step extracted from
  the composition or a sidecar text file.
- Render output is written to the folder containing the project file.

## Import

Use **Import Runner…** in the renderBar task runner list and select
`fusion-render.renderbar.json`. renderBar assigns a new id on import, so the
file can be imported more than once.
