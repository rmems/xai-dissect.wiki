# Architecture

`xai-dissect` is a CLI-first, parser/analysis-oriented tool. It is organized
as a pipeline of thin, composable layers. Each layer has one job, consumes
only the layer below it, and is individually testable against a single shard
or a full checkpoint directory. A stable export schema is favored over a
broad in-process Rust API.

## Pipeline

```text
  raw shard bytes
        |
        v
  [ parser ]        -> pickle-grammar byte scan, no unpickler
        |
        v
  [ schema ]        -> normalized tensor records
        |
        v
  [ inventory ]     -> per-checkpoint tensor table
        |
        +--> [ expert analysis ]   -> MoE expert geometry
        +--> [ routing analysis ]  -> router / gate geometry
        +--> [ stats ]             -> offline tensor-value profiling
        +--> [ planning ]          -> Grok-1 quant / pilot / route-preservation
        |
        +--> [ reports ]           -> human-readable Markdown
        +--> [ exports ]           -> full JSON + findings summaries
        |
        v
  [ manifests ]          -> focused machine-readable inventories
```

Same pipeline as Mermaid (module names from `src/`):

```mermaid
flowchart TD
    R[raw shard bytes] --> P[parser<br/>mmap + pickle-grammar scan]
    P -->|RawTensor + SkippedAnchor| SC[schema<br/>TensorInfo, ModelInventory]
    SC --> INV[inventory<br/>checkpoint table, skipped_anchors]
    FAM[families/grok1<br/>coverage gate] --> INV
    INV --> EX[experts]
    INV --> RT[routing]
    INV --> ST[stats<br/>bounded ShardCache]
    INV --> PL[planning<br/>pilot-plan, route-preservation, quant-plan]
    EX & RT & ST & PL --> REP[report → reports/ Markdown]
    EX & RT & ST & PL --> EXP[exports → JSON + findings]
    EXP --> MAN[manifests]
```

### parser

Memory-maps each shard, validates the `\x80\x04` PROTO 4 magic, and walks the
pickle byte grammar to locate every `numpy.ndarray` reduce site. Emits raw
`parser::RawTensor` records: role, dtype, shape, payload offset, and payload
length, with `QuantizedWeight8bit` pairing preserved in the role assignment.
Never decodes tensor bodies. Never depends on a Python interpreter.

### schema

Normalizes parser output into stable serializable types such as
`TensorInfo`, `ModelInventory`, `ExpertAtlas`, `RoutingReport`,
`StatsProfileReport`, and `SaaqReadinessReport`. Recorded fields include
`shard_path`, `shard_index`, `role` (`tensor` | `quant.weight` |
`quant.scales`), `dtype` (`f32` | `int8`, extensible), `shape`
(`Vec<u64>`), `offset`, `nbytes`, and optional `group_id` linking paired
quant weight + scales. This is the canonical on-disk / on-wire record format
for every other layer and every export.

### inventory

Aggregates parser records across a checkpoint directory into a single
queryable table: dedups and deterministically orders shards, verifies
`nbytes == dtype_size * prod(shape)`, builds indices by shard / role / shape
family, and detects missing/extra shards vs. an expected count. Dtype anchors the
parser could not extract are surfaced as `skipped_anchors`
(`SkippedAnchorInfo`: shard path, shard ordinal, byte offset, error) plus a
`skipped_anchor_count`, both in JSON exports and in an inventory-report
section; `--fail-on-skipped-anchors` turns any skip into a hard error. The
inventory is the single source of truth consumed by every downstream
analyzer.

### expert analysis

Identifies Mixture-of-Experts structure from inventory records alone:
per-layer expert count inferred from the leading shape dimension of expert
projections (e.g. `(8, 6144, 32768)` → 8 experts), up / gate / down
projection families and their quantization layout, expert-local parameter
counts (raw, quantized, effective), and cross-layer consistency checks.
Shape-only: no activation, no routing decision, no runtime execution.

### routing analysis

Identifies router / gate tensors and per-layer routing geometry
(router-adjacent shapes, token→expert affinity structure). TBD: full
details beyond what `docs/architecture.md` records.

### stats

Offline tensor-value profiling (sampling values per tensor, e.g.
`--sample-values 65536`) to support future SAAQ experimentation. Computes
descriptive statistics only; it does not compute SAAQ scores. Shard
memory maps are held through a bounded cache that retains at most one
mapping at a time, so profiling a full checkpoint does not keep every shard
mapped.

### planning

Grok-1 policy/planning artifacts: representative block pilot selection
(`pilot-plan`), route-preservation gating (`route-preservation`), and
deterministic conversion/policy planning (`quant-plan`), including the
`grok1-coverage.json` baseline gate with profile `grok1-map-v1-clean`.

### reports / exports / manifests

- `reports/` — human-readable Markdown (rendered per analyzer: inventory,
  experts, routing, stats, planning, saaq)
- `exports/` — full JSON plus compact findings summaries
- `manifests/` — focused machine-readable lists (e.g. conversion manifest,
  ranked SAAQ candidate manifest)

## `src/` layout

```text
src/
  cli/        # clap types + dispatch (command.rs, dispatch.rs), dissect handler (dissect.rs),
              # shared args and run_* handlers (mod.rs), console summaries (summary.rs)
  experts/    # MoE expert geometry analysis
  families/   # model-family profiles; grok1/coverage.rs = Grok-1 baseline coverage gate
  exports/    # JSON export assembly
  inventory/  # checkpoint aggregation
  parser/     # memory-mapped pickle-grammar shard scanner
  planning/   # pilot-plan / quant-plan / route-preservation logic
  report/     # Markdown renderers (common, experts, inventory, planning, routing, saaq, stats)
  routing/    # router/gate analysis
  schema/     # normalized record types (canonical export format)
  stats/      # tensor-value profiling + SAAQ readiness scouting
```

The crate builds both a library (`xai_dissect`, `src/lib.rs`) and the
`xai-dissect` binary. Since [#83](https://github.com/rmems/xai-dissect/pull/83)
(RM-156, `959678b`) `src/main.rs` is a thin entry point (about 90 lines): it sets
up observability, parses `cli::Cli`, and calls `Command::run()`. The clap
`Cli`/`Command` types and subcommand dispatch live in `src/cli/command.rs` and
`src/cli/dispatch.rs`, and the `dissect` handler in `src/cli/dissect.rs`. The
refactor did not change any of the nine subcommands, flags, or help text. Tests live in `tests/` (CLI help,
orchestration, export contracts, parser/inventory, pilot/route reports,
report render branches) with fixtures under `tests/fixtures/` and shared
support code under `tests/support/`.

## In-repo docs

- `docs/architecture.md` — pipeline layers (source of the diagram above)
- `docs/cli-routing.md` — maintainer CLI command → pipeline map
- `docs/export-contracts.md` — stable schema types behind the exports
- `docs/tensor-schema.md` — tensor record format
- `docs/output-conventions.md` — artifact naming conventions
- `docs/grok1-architecture.md`, `docs/grok1-coverage-manifest.md` — Grok-1 specifics
- `docs/GO_NO_GO.md` — Grok-1 quantization decision gate checklist
- `docs/quantized-weight-internals.md` — int8 layout details
- `docs/grok2-future-support.md` — Grok-2 checklist (not implemented)
- `docs/model-family-extension.md` — maintainer extension points for new families
- `docs/codebase-map.md` — maintainer codebase map
- `docs/non_goals.md`, `docs/ci.md`, `docs/run-examples.md`, `docs/metric-definitions.md`

## Sibling repos

`xai-dissect` is strictly upstream: it produces structural descriptions of a
frozen checkpoint; downstream consumers ingest its exports.

- **corinth-canal** — orchestration and hybrid-runtime glue; consumes
  `xai-dissect` exports (e.g. "what is the shape of expert 3's
  down-projection in layer 17"), never calls into this repo at runtime.
- **snn-projector** — owns projector logic, including spiking/neuromorphic
  projection; `xai-dissect` never projects, only describes tensor shapes a
  projector would consume.
- **SAAQ-latent** — owns SAAQ latent calibration and latent-space analysis;
  `xai-dissect` provides upstream reconnaissance (sampled stats,
  routing-risk flags, candidate manifests) and does not compute SAAQ scores.
- **grok-ozempic** — compression, packing, and runtime work downstream of
  the conversion manifest; pilot quantization happens here.
- **XAIDissectViz.jl** — Julia visualization package (GLMakie, optional
  CUDA.jl acceleration); consumes `xai-dissect` report bundles. Absorbing it
  into this repo is tracked in issue #54.

---

## Inventory warnings and evidence limits

`inventory-findings.json` now emits a `skipped_parser_anchors` warning when the parser skips anchors. Retain the full inventory along with the findings summary when auditing checkpoints: the inventory records the affected evidence, while its companion summary surfaces the warning. Structural analysis and report generation remain distinct from runtime route-preservation measurements.

[src/exports/mod.rs](https://github.com/rmems/xai-dissect/blob/9ec0de193f40c69712440dcc63e9fb9aac184ae8/src/exports/mod.rs) | [src/schema/mod.rs](https://github.com/rmems/xai-dissect/blob/9ec0de193f40c69712440dcc63e9fb9aac184ae8/src/schema/mod.rs) | [docs/research/audits/RM-1410-reporting-evidence-chain-audit.md](https://github.com/rmems/xai-dissect/blob/9ec0de193f40c69712440dcc63e9fb9aac184ae8/docs/research/audits/RM-1410-reporting-evidence-chain-audit.md)
