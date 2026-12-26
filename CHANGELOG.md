# Changelog

All notable changes to phi-telemetry.

## [Unreleased]

## [0.10.2] - 2026-12-26

### Added
- **Cache-creation tokens ride the turn and the session.** The provider's
  cache-creation accounting now reaches the collector, so a turn's cost
  carries what the cache was built with, not only what was read.

### Fixed
- **A cancelled turn no longer taxes the turn average.** The unwind tail of
  a cancelled turn is not turn cost, so cancelled turns leave the
  turn-average alone instead of dragging it down.

### Changed
- **`RunOutcome::Stopped` maps to `cancelled`.** The framework's graceful
  stop (the guard's final-warning turn) is neither completed nor an error:
  it lands beside `Cancelled` as a non-error, non-verified turn, in both the
  turn and the session outcome maps.

## [0.10.1] - 2026-12-25

### Added
- **Provider cache reads are recorded on every turn.** The turn metrics
  carry the provider's cache-read tokens, so a cached turn is visible as
  cache work rather than as a silent zero.
- **Withheld and churn counts ride the turn custom map.** The two counters
  the engine already keeps — withheld output and tool churn — are now
  visible to the collector through the same extension point the product
  already uses for its own counters.

### Fixed
- **Cache-read tokens reach the session totals.** The session total
  previously missed the per-turn cache reads, so the session sum and the
  turn sums disagreed.

## [0.10.0] - 2026-11-20

### Added
- **A session's silent absorptions are countable after the fact.** The
  engine's turn-end context now carries `silent_retries` and
  `integrity_failures`, and they ride the custom map — the extension point
  the product already uses for its own counters. They are session-lifetime
  running totals, so the last turn's value is the session's total.

### Changed
- **Breaking (dependency):** `agent-base` requirement bumped from 0.15.0 to
  0.16.0, keeping the framework on a single agent-base version alongside
  phi-agent 0.24.0.

### License
- **Dual-licensed as MIT OR Apache-2.0.**

## [0.9.0] - 2026-11-16

### Changed
- **Breaking (dependency):** `agent-base` requirement bumped from 0.14.0
  to 0.15.0, keeping the framework on a single agent-base version alongside
  phi-agent 0.23.0. No functional changes in phi-telemetry itself.

## [0.8.0] - 2026-11-14

### Changed
- **Breaking (dependency):** `agent-base` requirement bumped from 0.13.0 to
  0.14.0, keeping the framework on a single agent-base version alongside
  phi-agent 0.22.0. No functional changes in phi-telemetry itself.



## [0.7.5] - 2026-11-09

### Changed
- **Breaking (dependency):** `agent-base` requirement bumped from 0.12.0 to
  0.13.0, keeping the framework on a single agent-base version alongside
  phi-agent 0.21.0. No functional changes in phi-telemetry itself.

## [0.7.3] — 2026-10-24

### Changed

- Bump `agent-base` requirement to 0.11.0 (per-call timeout budget,
  awaiting-human park). No functional changes in this crate.

## [0.7.2] — 2026-10-18

### Changed

- Bump `agent-base` requirement to 0.10.0. No functional changes in this crate.

## [0.7.1] — 2026-10-07

### Changed

- Relicensed Apache-2.0 → MIT (family-wide license unification; `LICENSE`,
  `Cargo.toml`, READMEs)

## [0.7.0] — 2026-09-27

### Added

- `SessionMetrics::merge_turns` + merge-on-save: a second process working over
  the same session (in-TUI `/resume`) extends the metrics instead of clobbering
  them — turns dedupe on `(turn_number, started_at)`, aggregates rebuild from
  the turn list, identity and custom fields are preserved, outcome follows the
  current writer.

### Changed

- Bump `agent-base` to 0.8.0.

## [0.6.0] — 2026-09-18

### Changed

- Bump `agent-base` to 0.7.0.

## [0.5.0] — 2026-09-11

### Changed

- Bump `agent-base` to 0.6.0.

## [0.4.0] — 2026-09-06

### Added

- `thinking_bytes` / `total_thinking_bytes` on turn metrics — reasoning-token
  byte accounting alongside the existing token counters.

## [0.3.0] — 2026-08-29

### Changed

- Bump `agent-base` to 0.4.0.

## [0.2.0] — 2026-08-14

### Changed

- Bump `agent-base` to 0.2.0 (Tool API v2). Minimal migration — telemetry types are unaffected; `TurnContext` / `AgentRuntime` / `RunOutcome` remain.

## [0.1.0] — 2026-07-30

Initial release.

### Added

- `TurnMetrics` / `SessionMetrics` / `SessionSummary` types with serde support
- `init_telemetry()` — channel-isolated observer via `on_turn_end` hook
- `ObserverHandle` with async `shutdown()` for graceful finalization
- `save_metrics()` / `load_metrics()` / `try_load_metrics()` / `list_all_metrics()` — JSON persistence
- `PHI_NODE_ID` / `PHI_METRICS_ENABLED` / `PHI_COST_PER_1K_TOKENS` env var support
- `phi metrics list` / `show` / `last` CLI commands
- Apache 2.0 license
