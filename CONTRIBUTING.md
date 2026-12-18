# Contributing to Paisa-rs

The most valuable contributions here are correctness properties: a failing case the ledger gets wrong, a reconciliation class it mislabels, or a replay that is not deterministic.

## Good first contributions

- A property test for a ledger invariant (balance, immutability, idempotency) that fails before your fix.
- A reconciliation case from a real settlement format: partial capture, fee deduction, aggregated payout, duplicate settlement.
- A parser for another bank statement format (CAMT.053, QIF) alongside the existing MT940 reader.

## Setup

```bash
cargo build --workspace
cargo test --workspace
```

No database or external service is required for the current phase. See `AGENTS.md` for the CLI commands that exercise reconciliation and replay.

## Pull requests

- One change per pull request, with the invariant or behaviour it affects stated in the description.
- `cargo test --workspace` and `cargo clippy --workspace --all-targets -- -D warnings` must pass.
- If you implement a planned phase (PostgreSQL storage, Kafka, gRPC, OpenTelemetry), update the status table and the roadmap in the README in the same pull request.
- Financial code needs tests that pin exact amounts and currencies, not just "it returned Ok".
- If you used an AI assistant, say so and verify the output. You are responsible for the change.

## Reporting bugs

Include the fixture or event payload that triggers it (redact real account data), the command you ran, and what the ledger or matcher produced versus what it should have.

## Code of conduct

Be direct and be kind. Critique the design, not the person.
