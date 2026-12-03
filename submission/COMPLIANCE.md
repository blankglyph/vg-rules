# VG Rules compliance report

Version: **0.1.5**. Submission-ready: **YES**.
Generated UTC: 2026-12-03T18:13:53.863251+00:00

Extension SHA-256: `9303b80ab8c7ece097fa7c073ff70a22e912a063b1feb1b2d5c702061f2d566d`
Gumroad SHA-256: `9bd7b353cbad02424ad4769b20682a58299769eec049146984d9b6d247efb45f`

[Hosted verification run](https://github.com/blankglyph/vg-rules/actions/runs/46963108170)

| Platform | Blender | Actual result |
| --- | --- | --- |
| linux-x64 | 4.2.1 | PASS |
| linux-x64 | 4.2.23 | PASS |
| linux-x64 | 5.2.0 | PASS |
| macos-arm64 | 4.2.1 | PASS |
| macos-arm64 | 4.2.23 | PASS |
| macos-arm64 | 5.2.0 | PASS |
| macos-x64 | 4.2.1 | PASS |
| macos-x64 | 4.2.23 | PASS |
| windows-x64 | 4.2.1 | PASS |
| windows-x64 | 4.2.23 | PASS |
| windows-x64 | 5.2.0 | PASS |
| macos-x64 | 5.2.0 | Unsupported; no official build |

Local native GUI checks:

- Windows / 4.2.1: PASS
- Windows / 4.2.23: PASS
- Windows / 5.2.0: PASS

Package and submission materials:

- PASS: exact source parity, matching metadata/credits, GPL notices, files-only permission; 9 text files in extension, 7 in legacy installer; no bundled artwork/fonts/binaries
- PASS: final-archive synthetic Preview/Apply captures, unchanged cube thumbnail, public guides and listing present

Verification scope:

- Headless checks on every required hosted platform; local GUI checks on Windows only
- Update uses a synthetic previous-version package with a marker, followed by a real process restart
- Runtime tests are offline and block Python socket/URL entry points; not an OS firewall trace
- Installer-switch checks use generated saved separate Keep/Delete rules and JSON, not personal projects
- Platform upload and moderation are subsequent release steps
