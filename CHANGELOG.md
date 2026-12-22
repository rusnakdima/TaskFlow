# Changelog

All notable changes to TaskFlow are documented here.
Earlier tags (v0.6.x–v0.7.x) belong to the retired Tauri/SvelteKit app; this file follows the Forge thin shell.

## [Unreleased]

## [0.19.0] - 2026-12-22

First Forge-era release. The Tauri/SvelteKit app is retired; TaskFlow is now a
Forge thin shell (`forge::start("com.tcs.taskflow")`) whose content lives in the
Forge hub.

### Added
- Release workflow with pinned engine refs, launchers and desktop entry.
- Chat entity and `archive.restore` action that were missing from the shell.

### Changed
- Version line continued at 0.19.0 (the shell briefly sat at 0.4.0); releases follow forge-ci through v1.16.
- Shell boots the Dioxus UI after the GPUI removal, forwards the web-server feature to forge, and delegates boot to the forge library.
- Android launcher icons moved into the app.
- Migrated from Tauri/SvelteKit to the Forge-era thin shell (2026-10-14).

## Release checklist

State verified on 2026-12-22:

- `ci/pinned-refs.env` pins pushed commits: forge `537308f1b7df0f23fa9b62b7f10fbf9c52adc80d`
  and nosql_orm `35e162fdafd817ddf47feba2ebbdd61f94ca7640`, both equal to their
  `origin/master`.
- `git -C TaskFlow status --short` is clean and
  `git -C TaskFlow log origin/master..HEAD --oneline` is empty.
- The hub `Schemas` release channel carries the content walked on 2026-12-22
  (TaskFlow release manifest, 20 screens, 15 models, 57 workflows). The walk
  fixed the chat room rail condition, the chat room link and the chat message
  filter, and gated the project-members modal on a selected project.

Exact commands:

```bash
# 1. Verify the tree is clean and everything is pushed
git -C TaskFlow status --short
git -C TaskFlow log origin/master..HEAD --oneline      # empty
git -C forge log origin/master..HEAD --oneline           # empty
git -C nosql_orm log origin/master..HEAD --oneline       # empty

# 2. Tag the release (Cargo.toml version is 0.19.0; the tag must match)
git -C TaskFlow tag v0.19.0
git -C TaskFlow push origin v0.19.0

# 3. Or rebuild an existing tag manually
gh workflow run release.yml -R rusnakdima/TaskFlow -f tag=v0.19.0
```

- Workflow inputs (`workflow_dispatch`): `tag` - the existing tag to rebuild
  (empty on a tag push).
- Repository secrets read by `.github/workflows/release.yml`:
  `FORGE_CHECKOUT_TOKEN`, `FORGE_HUB_URI`, `FORGE_HUB_DATABASE`,
  `ANDROID_KEY_BASE64`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`;
  optional `DISCORD_BOT_TOKEN`, `DISCORD_WEBHOOK_URL`.
- Hub channel: packages are built with `content_mode: hub`, so the app pulls
  its tree from `FORGE_HUB_URI`/`FORGE_HUB_DATABASE` at the default `release`
  channel on first run.

Missing preconditions (not satisfiable from this workspace):

- The `v0.19.0` tag does not exist yet - this is the first Forge-era tag.
- The repository secrets above must be configured on `rusnakdima/TaskFlow`
  (cannot be verified from here).
- The production hub must be reachable from the released app at first launch;
  `hub.env` is only staged into the package when the workflow is given the
  `hub_config` input.
