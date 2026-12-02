# VG Rules compliance report

Version: **0.1.5**. Submission-ready: **YES**.
Generated UTC: 2026-12-02T16:24:16.947366+00:00

Extension SHA-256: `fb5e4e4f86e5715999d2fa597854cdb683aad00465825ce282163a0a4befe5d4`
Gumroad SHA-256: `044213d8d8bd4fddd2bc144f112857bce61b3ee826f3c9f86e2d6078fceda600`

[Hosted verification run](https://github.com/blankglyph/vg-rules/actions/runs/46825106705)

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
