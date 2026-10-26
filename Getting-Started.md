# Getting Started

## Prerequisites

- Rust **1.88+** (the MSRV pinned in `Cargo.toml`). CI runs fmt/test/clippy on
  floating stable plus a dedicated `msrv` job that checks the crate on the
  declared `rust-version` floor.
- A Grok-1 checkpoint directory you have lawful access to (e.g.
  `/path/to/grok-1/ckpt-0`) containing `tensor*` shard files
- Current checkpoint support is centered on Grok-1 `f32` and `int8` shard
  layouts. Grok-2 weights are **not** supported by this CLI.

## Build and test

```bash
cargo build --release
cargo test
```

## First run

```bash
# Show the available commands
./target/release/xai-dissect --help
```

## Command tour

Main commands (run `xai-dissect <cmd> --help` for flags):

| Command | What it produces |
|---|---|
| `dissect` | Raw per-shard byte-table view (parser output only; no classification or grouping) |
| `inventory` | Full checkpoint inventory and architecture-oriented summary |
| `experts` | Expert atlas for MoE block structure |
| `routing-report` | Routing/gating structure inspection |
| `stats` | Offline tensor-statistics profiling |
| `saaq-readiness` | Candidate scouting for future SAAQ work |
| `pilot-plan` | Grok-1 representative block pilot selection artifact |
| `route-preservation` | Grok-1 route-preservation gate report |
| `quant-plan` | Deterministic Grok-1 conversion and policy-planning artifacts |

## Common flags

- `--family` — model family tag written into the export header. Defaults to
  `grok-1`, and `grok-1` is the only accepted value: anything else is rejected
  at argument-parse time.
- `--prefix` (default `tensor`) and `--limit N` — shard filename filter and
  "first N shards" cap for checkpoint scans.
- `--fail-on-skipped-anchors` — reject the scan if any tensor-like dtype
  anchor in a shard cannot be extracted. Without it, such anchors are recorded
  as skipped anchors in the inventory (see [Glossary](Glossary)).

`dissect` warns on stderr for each shard that fails to parse and keeps going
as long as at least one selected shard parses. If every selected shard fails,
it exits non-zero with one error naming each failed shard. A `--prefix` that
matches no files in the directory is an error (`no shards found`), while
`--limit 0` selects nothing and still succeeds (`src/cli/dissect.rs`
`run_dissect`, [#88](https://github.com/rmems/xai-dissect/pull/88), moved out of
`main.rs` in [#83](https://github.com/rmems/xai-dissect/pull/83), `959678b`).

## Typical workflow

```bash
# Full inventory → JSON + Markdown
./target/release/xai-dissect inventory /path/to/grok-1/ckpt-0 \
  --json out/inventory.json \
  --md out/inventory.md

# Stats profiling (samples up to 65536 values per tensor by default in examples)
./target/release/xai-dissect stats /path/to/grok-1/ckpt-0 \
  --sample-values 65536 \
  --json out/stats.json \
  --md out/stats.md

# Quant planning: emits conversion manifest + family-level quant plan
./target/release/xai-dissect quant-plan /path/to/grok-1/ckpt-0 \
  --sample-values 65536 \
  --json out/quant-plan.json \
  --md out/quant-plan.md \
  --conversion-manifest out/conversion-manifest.json
```

## Output families

Every run writes some of three artifact families:

- `reports/` — human-readable Markdown for inspection and review
- `exports/` — full JSON plus compact findings summaries
- `manifests/` — focused machine-readable lists for downstream selection and
  orchestration

Passing `--output-root out` produces a predictable unified tree:

```text
out/
  reports/<checkpoint_slug>/
  exports/<checkpoint_slug>/
  manifests/<checkpoint_slug>/
```

## What this tool does not do

- No forward pass, logits, decode loop, or runtime inference
- No quantization runtime, checkpoint mutation, or format conversion
- No projector logic, dashboard UI, or orchestration layer
- No redistribution of model weights

See `docs/non_goals.md` in the main repo for the full non-goals list, and
`docs/GO_NO_GO.md` for the explicit Grok-1 quantization decision-gate
checklist.

## Legal scope

Analyze only weights you have lawful access to under the original license.
This repository does not contain or mirror model weights and is not a
circumvention or scraping tool. Grok model weights remain the property of
their respective rights holders and are not covered by this repository's
license (Apache-2.0 OR MIT).

---

*Last updated: October 14, 2026 · Updated by: Wiki Keeper (Grok Bot) · Code reference: `0678ec2` (main)*
