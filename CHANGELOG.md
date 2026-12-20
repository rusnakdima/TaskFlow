# Changelog

All notable changes to TaskFlow are documented here.
Earlier tags (v0.6.x–v0.7.x) belong to the retired Tauri/SvelteKit app; this file follows the Forge thin shell.

## [Unreleased]

### Added
- Release workflow with pinned engine refs, launchers and desktop entry.
- Chat entity and `archive.restore` action that were missing from the shell.
### Changed
- Version line continued at 0.19.0 (the shell briefly sat at 0.4.0); releases follow forge-ci through v1.16.
- Shell boots the Dioxus UI after the GPUI removal, forwards the web-server feature to forge, and delegates boot to the forge library.
- Android launcher icons moved into the app.
- Migrated from Tauri/SvelteKit to the Forge-era thin shell (2026-10-14).
