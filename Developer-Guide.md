# Developer guide

The user guide is the wiki's primary purpose. These notes provide an entry point for contributors without replacing the repository's source-controlled technical documentation.

## Prerequisites

- Rust 1.88.0 with `rustfmt` and `clippy`.
- Node.js 22.
- pnpm 11.
- Platform build tools required by Tauri.

Install frontend dependencies and start the desktop app with:

```sh
pnpm --dir ui install
cargo tauri dev
```

Run the complete local verification suite with:

```sh
pnpm run ci:all
```

## Repository layout

| Path | Responsibility |
| --- | --- |
| `crates/domain` | Validated values, mappings, confirmed state, and pending intent |
| `crates/synchronization` | Platform-neutral state machine and side effects |
| `crates/integration` | Coordinator, serialization, and command coalescing |
| `crates/sonos` | SSDP, device descriptions, SOAP control, and GENA events |
| `crates/platform-audio` | Windows Core Audio and macOS Core Audio adapters |
| `crates/test-support` | Local Sonos mock server and fixtures |
| `src-tauri` | Application composition, configuration, runtime, tray, and commands |
| `ui` | Settings interface and frontend tests |
| `docs` | Architecture decisions, protocol notes, verification, and release details |

## Contribution workflow

The application repository uses Gitflow. Create focused `feat/`, `fix/`, or `chore/` branches from current `develop`, and target pull requests to `develop`. Keep `main` stable for completed releases.

For behavior changes:

- Add or update tests.
- Keep domain and synchronization crates independent of Tauri, OS APIs, and networking.
- Keep platform and protocol details in their adapters.
- Run the complete validation suite.
- Record hardware-specific behavior as unverified until it is tested on the actual platform and device.

Public issues and pull requests must not contain credentials, local paths, network addresses, device identifiers, raw logs, diagnostic payloads, or other sensitive environment details.

## Useful source documentation at v1.2.1

- [Architecture](https://github.com/MiguelTVMS/sonos-volume-bridge/blob/v1.2.1/docs/architecture.md)
- [Development](https://github.com/MiguelTVMS/sonos-volume-bridge/blob/v1.2.1/docs/development.md)
- [State machine](https://github.com/MiguelTVMS/sonos-volume-bridge/blob/v1.2.1/docs/state-machine.md)
- [Sonos local protocol](https://github.com/MiguelTVMS/sonos-volume-bridge/blob/v1.2.1/docs/sonos-local-protocol.md)
- [Verification matrix](https://github.com/MiguelTVMS/sonos-volume-bridge/blob/v1.2.1/docs/verification-matrix.md)
- [Release process](https://github.com/MiguelTVMS/sonos-volume-bridge/blob/v1.2.1/docs/release.md)
