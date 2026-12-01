<p align="center">
  <img src="assets/renderBar_icon.png" alt="renderBar" width="128" height="128">
</p>

# renderRunners

Task runner files for [renderBar](https://renderbar.db-w.com), shared as JSON.

renderBar documentation, including task runner options and command line
variables: <https://wiki.db-w.com/renderbar>.

Each application has its own directory containing one or more
`*.renderbar.json` files, a `README.md`, and optionally icon files used by the
runners.

## Layout

```text
Blender/
  README.md
  blender-render.renderbar.json
BlackmagicFusion/
  README.md
  fusion-render.renderbar.json
Guetzli/
  README.md
  guetzli.svg
  guetzli-cpu.renderbar.json
  guetzli-gpu.renderbar.json
LightWave3D/
  README.md
  lightwave3d-render.renderbar.json
Maya/
  README.md
  maya-render.renderbar.json
```

## Importing a runner

1. Open **Tools → Task Runners…** in renderBar.
2. Right-click the runner list and choose **Import Runner…**.
3. Select the JSON file.

renderBar assigns a new id on import, so the same file can be imported more than
once. Adjust the `executable` path and any version-specific arguments to match
the installed application.

## File format

A runner file wraps one task runner:

```json
{
  "application": "renderBar",
  "formatVersion": 1,
  "taskRunner": {
    "name": "Example Renderer",
    "description": "Renders example scenes.",
    "executable": "C:\\Program Files\\Example\\render.exe",
    "icon": "",
    "arguments": "-s ${framestart} -e ${frameend} \"${file}\"",
    "extensions": "exr;ex2",
    "priority": "normal",
    "workload": "cpu",
    "enabled": true,
    "fileTemplates": [
      "Frame Range %framestart% %frameend%"
    ]
  }
}
```

A bare runner object (the contents of `taskRunner`) is also accepted.

| Field | Meaning |
| --- | --- |
| `name` | Shown in the runner list and task tooltips. Required. |
| `description` | Optional note shown in tooltips and runner selection. |
| `executable` | Full path to the renderer, `.exe`, `.bat` or `.cmd`. Required. |
| `icon` | Optional icon file. Relative paths are resolved against the JSON file. |
| `arguments` | Command line template. |
| `extensions` | Semicolon-separated file extensions handled by the runner. |
| `priority` | `default`, `idle`, `belowNormal`, `normal`, `aboveNormal` or `high`. |
| `workload` | `cpu`, `gpu` or `cpuGpu`. |
| `enabled` | Whether the runner takes part in queue matching. |
| `fileTemplates` | Optional `%name%` templates for values read from ASCII files. |

### Command line variables

| Variable | Value |
| --- | --- |
| `${file}` | Full path to the file |
| `${fileDir}` | Directory containing the file |
| `${fileName}` | File name including extension |
| `${fileStem}` | File name without extension |
| `${fileExt}` | Extension without the dot |
| `${runnerName}` | Name of the task runner |
| `${runnerPath}` | Full path to the runner executable |
| `${runnerDir}` | Directory containing the runner |
| `${name}` | Any variable captured by a file template |

See the [renderBar documentation](https://wiki.db-w.com/renderbar) for details on
file variables and command line expansion.

## Adding an application

Create a directory named after the application, add one or more
`*.renderbar.json` files, and add a `README.md` that lists the runners, the
tested application version and any required adjustments. Put optional icon
files in the same directory and reference them from the runner's `icon` field.

## License

MIT. See [LICENSE](LICENSE).
