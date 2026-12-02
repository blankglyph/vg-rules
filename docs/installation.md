# Install VG Rules

Requires Blender **4.2.1 or later**. The **0.1.5** development build includes the
standalone worker, list-row selection fixes and Delete Prefix as the first and
default Delete match type. Blender Extensions lists
[0.1.4 as approved](https://extensions.blender.org/add-ons/vg-rules/versions/).
See the [verification guide](verification.md) for the checks on 0.1.5.
Blender 5.2.0 has no official macOS Intel build and is unsupported there.

The [5.3 report](blender-5.3.md) covers Windows x64 checks on 0.1.5 and an earlier
0.1.4 build.

## Extension package

1. [Build the extension ZIP](../README.md#build) from the current source, or use a
   ZIP verified against that source. Keep `vg_rules-0.1.5.zip` compressed.
   The extension builder writes `dist/blender_extensions/`; its output is separate
   from the Gumroad installer.
2. Open **Preferences > Get Extensions > top-right menu > Install from Disk**.
3. Select the ZIP and enable **VG Rules**.
4. In the 3D Viewport, press **N** and open **VG Rules**.

The installed folder contains `QUICK_START.txt`. The public [usage guide](usage.md)
covers the same workflow. This development build has not been submitted for platform review.
Keep all installed files together, including `regex_worker.py`. If the worker is
missing, reinstall the complete ZIP.

## Gumroad add-on package

The separate customer ZIP is under `dist/`. Install it through **Preferences >
Add-ons > menu > Install from Disk**, then enable VG Rules. Its source keeps
`bl_info`; the extension uses `blender_manifest.toml`. Both have the same runtime.
Use one installation at a time.

## Updates

Follow [updates and switching installers](migration.md), including a **full Blender restart**.
Save a `.blend` copy and export a JSON backup before changing installations.
Disable and remove the previous VG Rules installation before enabling its replacement.

## Permissions and support

The only extension permission is file access for importing/exporting presets.
The runtime needs no network connection, external dependency, registration or key.
Read-only installation directories are supported; export to a writable user folder.

For installation problems, follow [troubleshooting](troubleshooting.md), then
report through [GitHub Issues](https://github.com/blankglyph/vg-rules/issues).
