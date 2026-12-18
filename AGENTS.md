# AGENTS.md

Working notes for coding agents (and humans) changing Paisa-rs.

## What this repo is

Paisa-rs is a Rust workspace that implements a double-entry ledger, payment-event ingestion, three-way reconciliation and deterministic replay, exposed through a CLI and an Axum REST API, with a React dashboard on top.

Phases 1-7 are implemented against an **in-memory** repository. PostgreSQL persistence, Kafka consumption, gRPC and OpenTelemetry are designed but not built. The README's status table and the roadmap checkboxes are the source of truth for what exists; if you implement one of the planned items, update both in the same pull request.

## Setup, build, test

```bash
cargo build --workspace
cargo test --workspace
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
```

Useful CLI runs (no database needed):

```bash
cargo run -p paisa-cli -- generate-fixtures --out-dir ./fixtures --count 100
cargo run -p paisa-cli -- reconcile --events ./fixtures/day-01.jsonl --statements ./fixtures/bank-day-01.csv
cargo run -p paisa-cli -- replay --date 2026-12-05 --source ./fixtures/day-01.jsonl --verify-determinism
cargo run -p paisa-cli -- serve --host 127.0.0.1 --port 8080 --seed 120
```

Dashboard: `cd dashboard && pnpm install && pnpm run dev`.

## Where things live

- `crates/paisa-core` - `Money` in integer minor units, `Currency`, deterministic UUIDv5 identifiers, journal and event types, `StateHash`.
- `crates/paisa-ledger` - posting engine, balances, reversals, statements, integrity verifier.
- `crates/paisa-ingestion` - JSONL/CSV/MT940 readers, normalization, deduplication, dead letters, synthetic generator.
- `crates/paisa-reconciliation` - three-way matcher and exception classification.
- `crates/paisa-replay` - shadow-ledger replay, checkpoints, hash diffing.
- `crates/paisa-storage` - atomic in-memory repository, outbox, topic/offset bus, `migrations/001_init.sql`.
- `crates/paisa-api` - Axum routes, OpenAPI document, correlation IDs.
- `crates/paisa-cli` - the `paisa` binary (`serve`, `replay`, `reconcile`, `generate-fixtures`, `verify-ledger`).
- `crates/paisa-observability` - counters, Prometheus exposition, tracing setup.
- `dashboard/` - React control plane.
- `proto/paisa.proto` - planned gRPC contract.

## Invariants to preserve

1. Money is integer minor units with checked arithmetic. Never introduce floating point into a financial path.
2. Every posted journal balances per currency; posted entries are immutable; corrections are reversals.
3. An idempotency key produces at most one posting. Duplicate delivery is expected, not exceptional.
4. Replay of the same events must produce the same state hash. Determinism is a testable property, so test it.
5. Reconciliation never mutates the ledger. Exceptions are resolved through an auditable action, not an edit.
6. Do not describe planned components as implemented, in code comments, docstrings or the README.

## Style

- `rustfmt` and `clippy -D warnings` are the bar; CI runs the workspace tests.
- Property tests (`proptest`) for ledger invariants, `criterion` for benchmarks.
- Commits: imperative subject, body explains the invariant or behaviour affected.
