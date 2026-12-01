# Guetzli

Convert PNG and JPEG images to Guetzli-compressed JPEG files.

This uses either the original Guetzli command line compressor or a GPU
optimised version. The converted image is saved as a JPEG next to the source
image with a `_guetzli` suffix.

## Runners

| File | Runner | Extensions | Workload |
| --- | --- | --- | --- |
| `guetzli-cpu.renderbar.json` | Guetzli | `.png`, `.jpg` | CPU |
| `guetzli-gpu.renderbar.json` | Guetzli GPU | `.png`, `.jpg`, `.tif`, `.tiff` | GPU |

## Requirements

- CPU version:
  <https://github.com/google/guetzli/releases>
- GPU version:
  <https://github.com/doterax/guetzli-cuda-opencl/releases>

The `executable` fields use `C:\Tools`. Adjust them to the folder where you
installed `guetzli_windows_x86-64.exe` and `guetzli.exe`. The optional
`guetzli.svg` icon is loaded relative to the runner file.

## Notes

- Both runners write `<fileStem>_guetzli.jpg` next to the source image.
- The GPU version also loads TIFF images.
- Guetzli is slow by design; the GPU version is considerably faster.

## Import

Use **Import Runner…** in the renderBar task runner list and select either or
both JSON files. renderBar assigns a new id on import, so a file can be
imported more than once.
