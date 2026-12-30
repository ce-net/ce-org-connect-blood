# Changelog

All notable changes to `ce-org-connect-blood` are documented in this file.

## [v1.0.1] - 2026-12-30

### Fixed
- Hardened `load_state()` in `main.blood` to fail closed with `OrgError.StateCorrupt` on unreadable, malformed, or schema-mismatched `--state` files instead of silently resetting to empty state (preserving 0-byte placeholder compatibility).
- Added `encode_state_json` / `decode_state_json` helpers in `src/org_connect.blood` with explicit `ce.org_connect.state@1` schema verification.
- Added dedicated VM unit test in `src/org_connect_tests.blood` covering multi-step JSON round-trip persistence (`create_org` -> `issue_peer_grant` -> `attenuate_peer_grant` -> `EscalationDenied` -> `authorize_peer_access` -> cascading `revoke_peer_grant` -> `RevokedGrant` + `StateCorrupt` fail-closed).

### Rollback Target
- Previous release: `git checkout v1.0.0`.

## [v1.0.0] - 2026-12-30

### Added
- Pure Blood 0.0.26 org-connect cell (`main.blood`, `src/org_connect.blood`, tests), `.cell/` manifest, and onboarding web observatory.
- Dual open-source license (`MIT OR Apache-2.0`), `.gitignore`, and clean version control.

### Pending Port to Pure Blood / Rust (`src-commit` Gate)
- `installer/ce-cap-init` (held untracked locally pending Blood/Rust port per `src-commit` script gate)
- `installer/ce-cap-validate` (held untracked locally pending Blood/Rust port per `src-commit` script gate)
- `installer/ce-net-up.sh` (held untracked locally pending Blood/Rust port per `src-commit` script gate)
- `site/ce-cap-init` (held untracked locally pending Blood/Rust port per `src-commit` script gate)
- `site/ce-cap-validate` (held untracked locally pending Blood/Rust port per `src-commit` script gate)
- `site/up.sh` (held untracked locally pending Blood/Rust port per `src-commit` script gate)

### Verification
- Pre-push security scan: `0` real secrets, `0` personal paths, `0` large binaries, `src-commit` pre-commit hook PASSED without `--no-verify`.

### Rollback Target
- Initial release (`v1.0.0`). Revert via `git checkout v1.0.0`.
