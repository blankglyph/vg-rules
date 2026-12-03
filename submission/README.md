# VG Rules submission materials

Version **0.1.5** passed the release gate for the exact installers built by
[GitHub Actions run 46963108170](https://github.com/blankglyph/vg-rules/actions/runs/46963108170).
It requires Blender **4.2.1 or later**. Blender Extensions lists
**0.1.4** as approved. [Compliance report](COMPLIANCE.md) ·
[Blender version history](https://extensions.blender.org/add-ons/vg-rules/versions/)

The listing and bundled quick start link to the guides on the canonical `main`
branch.

| Material | Use |
| --- | --- |
| [LISTING.md](LISTING.md) | Public description, included features, limitations, installation and support links |
| [images/thumbnail.png](images/thumbnail.png) | Existing cube icon, reused unchanged; 1920 × 1920 PNG |
| [images/preview.png](images/preview.png) | Preview Rule from the installed 0.1.5 extension |
| [images/apply.png](images/apply.png) | Apply Rule from the same installed extension |
| [capture.json](capture.json) | 0.1.5 extension hash, synthetic scene results and screenshot hashes |
| [COMPLIANCE.md](COMPLIANCE.md) | Passing platform and GUI report for both 0.1.5 installer hashes |
| [compliance.json](compliance.json) | Machine-readable 0.1.5 release-gate result |
| [verification-results.json](verification-results.json) | Eleven hosted 0.1.5 stage records |
| [gui-results.json](gui-results.json) | Three 0.1.5 Windows GUI records with checkpoint screenshot hashes |
| [QUICK_START.txt](QUICK_START.txt) | Rendered 0.1.5 quick start |

Upload the verified `dist/blender_extensions/vg_rules-0.1.5.zip` as a new
version of the existing VG Rules listing. The [compliance report](COMPLIANCE.md)
records the required SHA-256.

See the [0.1.4 submission snapshot](https://github.com/blankglyph/vg-rules/tree/875530d765a71b694ec3a39a47b816fec3c1bfc9/submission)
and [0.1.2 archive](history/0.1.2/ARCHIVE.md) for earlier results and screenshots.

## Screenshot captions

**Preview:** A synthetic eight-vertex Demo Shell with an X Mirror modifier.
Keep protects `DEF-` groups and `cloth_pin`. Delete matches `MCH-` and `_backup`.
Preview reports two deletions, one full-weight assignment and zero warnings;
all original groups and 0.25 weights remain unchanged.

**Apply:** The same rule removes `MCH-temp` and `weights_backup`, assigns
`DEF-Demo.L` weight 1.0 on all eight source vertices, empties `DEF-Demo.R` and
enables Mirror vertex-group mirroring. `cloth_pin` retains its original weights.
The active group's weight colors show the actual before/after data.

The native 3D Viewport capture excludes Blender's global top bar and logo.
The geometry, rules and results are real; no external model or rendered mock UI
is used. Images show only functionality included in the packaged extension.

## Reproduce

Place the candidate extension ZIP in `dist/blender_extensions/`, then run
with Python 3.11 or newer:

```sh
python submission/capture.py --blender /path/to/blender
```

The capture script starts its own offline Blender GUI session with a disposable
profile. It installs that ZIP into an extension namespace and checks installed
bytes against the archive. It checks Preview does not mutate the scene, verifies
Apply's weights and deletions, captures the editor directly, and quits that
session. Temporary profiles and logs stay in ignored `tests/.artifacts/`.
No scene binaries are committed. See the public [guides](../docs/installation.md).

## Copyright, credits and packaging

The five bundled Python files carry `Copyright (C) 2026 Blank Glyph` and
`SPDX-License-Identifier: GPL-3.0-or-later`. The manifest credits `2026 Blank Glyph`
and the same GPL license; its maintainer agrees with `bl_info`'s author.
`NOTICE.txt` supplies the copyright and warranty notice; `COPYING.txt` contains
the complete GPL text. No third-party runtime modules or bundled media are used.

The current source packages contain nine text files in the extension and seven
in the classic add-on. `regex_worker.py` is a required runtime script launched
directly by Blender's Python with `bpy.app.python_args`; normal add-on imports
do not execute it. It uses only the standard library and communicates with JSON.

The thumbnail is the existing project-supplied cube icon, reused unchanged for
the listing. No new CC0 grant is asserted for that supplied image. The screenshots
use only generated geometry and the application's own interface. These separate
submission images are excluded from both installers; no fonts or binary assets
are bundled. The extension ZIP contains only five Python files, the manifest,
quick start and two license/notice text files.

Any future assets included inside an extension must have documented CC0 rights
and appropriate credits before packaging, as required by the
[platform terms](https://extensions.blender.org/terms-of-service/). Keep the name
VG Rules, avoid the Blender logo in submission images, and keep advertising out
of the application. Support goes to
[GitHub Issues](https://github.com/blankglyph/vg-rules/issues).
