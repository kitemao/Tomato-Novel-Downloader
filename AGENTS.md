# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

Tomato Novel Downloader (番茄小说下载器) — a single-binary Rust application for downloading novels from the Chinese "Tomato Novel" platform. It provides TUI, legacy CLI, and Web UI (`--server` mode on port 18423) interfaces.

### Rust Toolchain

- Edition 2024 requires Rust **>= 1.85.0**. Dependencies (e.g. `time` crate) may require even newer versions; use `rustup default stable` to stay current.

### Build Modes

The project has a **private** dependency `tomato-novel-official-api` (expected at `../Tomato-Novel-Official-API`). In Cloud Agent environments this crate is unavailable, so you **must** build with:

```sh
cargo build --no-default-features --features no-official-api
```

A stub crate must exist at `/Tomato-Novel-Official-API` for Cargo to resolve the manifest (even though the dependency is optional). The update script creates this stub automatically.

### Lint / Test / Run

| Action | Command |
|--------|---------|
| **Build** | `cargo build --no-default-features --features no-official-api` |
| **Clippy** | `cargo clippy --no-default-features --features no-official-api` |
| **Test** | `cargo test --no-default-features --features no-official-api` |
| **Run (Web UI)** | `TOMATO_WEB_ADDR=127.0.0.1:18423 cargo run --no-default-features --features no-official-api -- --server` |

### Known Issues

- **Tests fail to compile in `no-official-api` mode**: Some tests in `src/download/downloader.rs` reference `ContentFetchReport`, `map_report_to_deferred`, and `should_escalate_full_group_retry` which only exist under the `official-api` feature. These tests lack `#[cfg(feature = "official-api")]` guards, so `cargo test` will not compile. This is a codebase issue, not an environment issue.
- **Search disabled**: In `no-official-api` mode, the search endpoint returns an error message. This is expected behavior.
- **No external services required**: The application is self-contained (no database, no message queue). It only needs internet access to fetch novel data from `fanqienovel.com` at runtime.
