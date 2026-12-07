# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Updated the agave client types (`solana-rpc-client-types`, `solana-transaction-status-client-types`) to 4.4, raising `solana-address` to 2.9 and `solana-epoch-schedule` to 3.4. Agave 4.4 needs rustc 1.98.1 or later ([#52](https://github.com/aursen-labs/spume/pull/52)).
- Updated `gloo-net` to 0.8 ([#52](https://github.com/aursen-labs/spume/pull/52)).

## [0.4.0] - 2026-10-04

### Added

- Added automatic reconnection to the pubsub client, re-issuing live subscriptions so their streams survive a dropped connection ([#37](https://github.com/aursen-labs/spume/pull/37)).
- Added `WasmPubsubClient::with_request_timeout`, capping how long a pubsub request waits for its response (default 60 s) so a socket that stays open but never answers can no longer hang the caller ([#39](https://github.com/aursen-labs/spume/pull/39)).
- Added `WasmClient::with_timeout` and `HttpProvider::with_timeout`, so the request timeout is reachable from the client and settable builder-style rather than only through `HttpProvider::new_with_timeout` ([#40](https://github.com/aursen-labs/spume/pull/40)).
- Added `Clone` and `Debug` for `WasmPubsubClient`; clones share the one connection, matching `PubsubProvider` ([#40](https://github.com/aursen-labs/spume/pull/40)).
- Added the `codec` module (`request_body`, `interpret_body`, `Call`) and the `rpc` module, exposing every `WasmClient` method as a transport-free builder returning a `Call<R>` that serializes its own request body and parses its own response type. Both views are generated from one table, so they cannot drift apart ([#46](https://github.com/aursen-labs/spume/pull/46)).
- Added the `http` feature (on by default) gating everything wasm; with `default-features = false` the crate builds on any target with no wasm dependencies, so hosts that own their transport — a Crux core issuing `crux_http` requests, a native client, a test harness — keep the typed method list ([#46](https://github.com/aursen-labs/spume/pull/46)).
- Added `examples/crux-balance`, a Crux core reading an account balance through `crux_http` with `spume` as a codec-only dependency, plus SwiftUI (iOS/macOS) and Jetpack Compose shells. Its tests answer the HTTP effect themselves, so the round trip runs with no network and no shell ([#46](https://github.com/aursen-labs/spume/pull/46)).
- Added `CruxClient` and `CruxPubsubClient` behind the optional `crux` feature, reusing the typed RPC and subscription methods with Crux HTTP and WebSocket effects ([#47](https://github.com/aursen-labs/spume/pull/47)).

### Changed

- Updated the agave client types (`solana-rpc-client-types`, `solana-transaction-status-client-types`) to 4.3, which raises the floor on the SDK crates they share with `spume`: `solana-address` 2.7, `solana-hash` 4.6, `solana-signature` 3.5, `solana-reward-info` 7.0, `solana-short-vec` 3.3 and `solana-epoch-schedule` 3.3 ([#48](https://github.com/aursen-labs/spume/pull/48)).
- Subscription streams now yield one `Err` per disconnect and resume instead of ending, and `Subscription::id` returns a stable client-side id rather than the server's ([#37](https://github.com/aursen-labs/spume/pull/37)).
- With `check_address` on, a rejected address now reports the offending string and the underlying parse error instead of a bare `"Invalid address"` ([#46](https://github.com/aursen-labs/spume/pull/46)).
- Pubsub frames are built by borrowing their params instead of copying them through `json!`, and a notification's `result` is moved out of the incoming frame rather than cloned — an account notification no longer deep-copies the account data on its way to the stream ([#46](https://github.com/aursen-labs/spume/pull/46)).
- HTTP responses deserialize straight into the target type instead of going through `serde_json::Value` and cloning the `result` subtree, cutting ~9% off a 1.7 MiB response ([#41](https://github.com/aursen-labs/spume/pull/41)).

### Fixed

- A resubscribe cut short by the socket dropping no longer sends a second `Err` to the consumer, restoring the documented one `Err` per disconnect ([#45](https://github.com/aursen-labs/spume/pull/45)).
- A non-2xx response carrying a parseable `result` is no longer treated as success — a regression from [#41](https://github.com/aursen-labs/spume/pull/41) ([#43](https://github.com/aursen-labs/spume/pull/43)).
- `is_connected` no longer reports `true` while the initial handshake is still in flight; it starts `false` and flips once the socket opens ([#42](https://github.com/aursen-labs/spume/pull/42)).
- `with_max_response_size` now streams the response body and cancels the transfer once the cap is passed, instead of buffering the whole body before rejecting it ([#38](https://github.com/aursen-labs/spume/pull/38)).

## [0.3.1] - 2026-08-01

### Changed

- Constrained the Solana dependencies to patch ranges so newer releases can't break the `wasm32-unknown-unknown` build, and committed `Cargo.lock` ([#35](https://github.com/aursen-labs/spume/pull/35)).

## [0.3.0] - 2026-07-23

### Added

- Added the `CheckAddress` trait for parsing and validating addresses ([#31](https://github.com/aursen-labs/spume/pull/31)).

### Changed

- Accept `impl AsRef<str>` in address-taking APIs for better dev UX with frontends ([#27](https://github.com/aursen-labs/spume/pull/27)).
- Reworked address handling to use the `CheckAddress` trait ([#32](https://github.com/aursen-labs/spume/pull/32)).
- Dropped the `http` crate in favor of a raw `u16` status check ([#26](https://github.com/aursen-labs/spume/pull/26)).
- Dropped the redundant `Content-Length` size pre-check ([#25](https://github.com/aursen-labs/spume/pull/25)).
- Updated dependencies ([#30](https://github.com/aursen-labs/spume/pull/30)).

### Fixed

- Fixed a memory and connection leak in the WebSockets client ([#29](https://github.com/aursen-labs/spume/pull/29)).

## [0.2.0] - 2026-05-19

### Added

- Added custom HTTP header support on `WasmClient` requests ([#13](https://github.com/aursen-labs/spume/pull/13)).
- Added `Clone` and `Debug` implementations for `WasmClient` ([#9](https://github.com/aursen-labs/spume/pull/9)).
- Added `#[must_use]` annotations to client, provider, pubsub connect, and unsubscribe APIs ([#16](https://github.com/aursen-labs/spume/pull/16)).
- Added a configurable HTTP response size cap to protect wasm consumers from oversized RPC payloads ([#17](https://github.com/aursen-labs/spume/pull/17)).
- Added `WasmPubsubClient::is_connected` so consumers can inspect websocket connection state ([#18](https://github.com/aursen-labs/spume/pull/18)).
- Added integration coverage for `get_blocks` and `get_leader_schedule` ([#15](https://github.com/aursen-labs/spume/pull/15)), plus coverage for response size limits ([#17](https://github.com/aursen-labs/spume/pull/17)), custom headers ([#13](https://github.com/aursen-labs/spume/pull/13)), and `is_connected` ([#18](https://github.com/aursen-labs/spume/pull/18)).

### Changed

- Pinned the Rust toolchain in `rust-toolchain.toml` for more reproducible local and CI builds ([#12](https://github.com/aursen-labs/spume/pull/12)).

### Fixed

- Fixed inconsistent imports in the pubsub provider ([#10](https://github.com/aursen-labs/spume/pull/10)).
- Fixed live subscription streams so disconnects are surfaced to consumers ([#14](https://github.com/aursen-labs/spume/pull/14)).

## [0.1.0] - 2026-05-18

### Added

- Initial release.

[Unreleased]: https://github.com/aursen-labs/spume/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/aursen-labs/spume/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/aursen-labs/spume/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/aursen-labs/spume/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/aursen-labs/spume/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/aursen-labs/spume/releases/tag/v0.1.0
