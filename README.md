# TaskFlow

A multi-user task manager - tasks, projects, comments, chat and teams in one Forge app.

Bundle id: `com.tcs.taskflow` · Platforms: Linux, Windows, macOS, Android

## Features

- Task board with projects, categories, subtasks and a calendar view
- Comments on tasks and team chat with rooms
- Two-factor authentication: TOTP setup and a login challenge
- Account, profile, settings and about pages
- Admin screen for managing users and roles
- Seed roles for a fresh install

## Install

- **KomiStore** - <https://komistore.app/>
- **GitHub Releases** - download the asset for your platform from this repository's Releases page.

## Build from source

TaskFlow is a Forge thin shell: the crate holds no application logic, it only
calls `forge::start("com.tcs.taskflow")`. Building it needs the `forge` and
`nosql_orm` checkouts beside it (private repositories; CI checks them out with
the organization's `FORGE_CHECKOUT_TOKEN`).

From the Forge workspace root:

```bash
cargo run -p taskflow
cargo run -p forge-runner -- com.tcs.taskflow
```

## License

MIT - see [LICENSE](LICENSE).
