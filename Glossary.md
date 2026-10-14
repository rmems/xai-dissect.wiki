# Glossary

Key terms used across `xai-dissect`, its CLI, and its exports.

- **Checkpoint** — a directory of shard files representing one frozen set of
  model weights (e.g. `/path/to/grok-1/ckpt-0`). This tool only analyzes
  checkpoints; it never mutates them.

- **Shard** — a single `tensor*` file within a checkpoint directory,
  containing pickled `numpy.ndarray` records. The parser memory-maps each
  shard and scans the pickle byte grammar directly (no Python unpickler).

- **Tensor inventory** — the normalized, per-checkpoint table of every
  tensor with its dtype, shape, role, payload offsets, and shard provenance.
  The single source of truth for all downstream analyzers.

- **Role** — a tensor's classification in the inventory: `tensor` (plain),
  `quant.weight` (int8 quantized weight), or `quant.scales` (its paired
  scales). Paired quant weight + scales share a `group_id`.

- **dtype** — the stored data type of a tensor: `f32` or `int8` in the
  current Grok-1 support (schema is extensible).

- **Shape** — a tensor's dimensions, e.g. `(8, 6144, 32768)`. Leading
  dimensions are used to infer MoE structure (8 experts here).

- **MoE (Mixture of Experts)** — the architecture family Grok-1 belongs to:
  per-block expert feed-forward networks selected by a router.

- **Expert** — one of the parallel feed-forward networks inside an MoE
  block, typically an up / gate / down projection triple. The expert atlas
  maps block-to-expert organization across layers.

- **Router / gate** — tensors that decide which experts process a given
  token. `routing-report` identifies likely routing tensors and their
  geometry.

- **Routing-critical region** — tensors (routers, norms) considered too
  risky to quantize in the slice-by-slice / pilot quantization path;
  protected by policy and reported by `route-preservation`.

- **SAAQ** — Spiking Adaptive Activity Quantization, the sibling research
  direction this tool scouts candidates for. `saaq-readiness` emits a
  grouped readiness report plus a ranked candidate manifest;
  `xai-dissect` computes sampled statistics and routing-risk flags but
  does **not** compute SAAQ scores (that belongs to `SAAQ-latent`).

- **Stats profile** — offline tensor-value profiling (`stats` command),
  sampling values per tensor (e.g. `--sample-values 65536`) for future
  SAAQ experimentation.

- **Conversion manifest** — the per-tensor machine-readable artifact
  emitted by `quant-plan` (via `--conversion-manifest`) for downstream
  conversion / packing work in `grok-ozempic`.

- **Quant plan** — the deterministic, family-level quantization
  policy-selection artifact emitted alongside the conversion manifest.

- **Pilot plan** — the planning-side Grok-1 representative block pilot
  selection artifact (`pilot-plan`).

- **Route preservation** — the planning-side Grok-1 gate report
  (`route-preservation`) protecting routing-critical tensors during pilot
  quantization.

- **Baseline gate** — the named structural baseline (`grok1-coverage.json`
  with profile `grok1-map-v1-clean`) required before `quant-plan` runs.

- **GO/NO-GO gate** — the explicit Grok-1 quantization decision checklist
  in `docs/GO_NO_GO.md`.

- **Export contracts** — the stable schema types behind JSON exports,
  documented in `docs/export-contracts.md` and pinned by `tests/`
  (including `export_contracts.rs`).

- **Output tree** — the predictable artifact layout under an
  `--output-root`: `reports/<checkpoint_slug>/`,
  `exports/<checkpoint_slug>/`, `manifests/<checkpoint_slug>/`.

- **Zero-copy** — the parser's memory-mapped approach: tensor bodies are
  located by offset/length and never decoded, so analysis runs without
  materializing weight data.

- **Skipped anchor** — a dtype anchor in a shard's pickle stream that looked
  like a tensor but could not be extracted. Recorded per inventory as
  `skipped_anchors` (shard path, shard ordinal, byte offset, error) and
  `skipped_anchor_count`; `--fail-on-skipped-anchors` makes any skip fatal.

- **Model family** — the `--family` tag written into export headers. Only
  `grok-1` is accepted today; family-specific code lives under
  `src/families/` (Grok-1 coverage gate in `src/families/grok1/coverage.rs`).

- **MSRV** — minimum supported Rust version, `rust-version = "1.88"` in
  `Cargo.toml`, enforced by the CI `msrv` job.

---

*Last updated: October 14, 2026 · Updated by: Wiki Keeper (Grok Bot) · Code reference: `0678ec2` (main)*
