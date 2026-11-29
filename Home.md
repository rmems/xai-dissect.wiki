# xai-dissect Wiki

![An exploded view of expert tensor layers with a magnifying lens isolating one organized inventory section](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/xai-dissect?branch=main)

Static structural analysis of Grok-family open-weight checkpoints.

`xai-dissect` is a read-only checkpoint dissector. It parses raw xAI shard
files, builds a normalized tensor inventory, and emits structural reports for
experts, routing, and future SAAQ-oriented profiling. It does not run the
model, mutate weights, or act as an inference runtime.

## Current status

- **Grok-1**: supported now — full inventory, experts, routing, stats, SAAQ
  readiness, conversion-manifest, quant-plan, pilot-plan, and
  route-preservation.
- **Grok-2**: public weights exist, but this CLI does not support Grok-2 yet.

Only open/public weights are in scope. The repo analyzes weights you already
have lawful access to and does not redistribute them.

## Pages

- [Getting Started](Getting-Started) — build, test, and run your first commands
- [Architecture](Architecture) — pipeline layers, `src/` layout, and sibling repos
- [Glossary](Glossary) — key terms used across the project

---

## Latest documentation refresh

- [Inventory warnings and evidence limits](Architecture#inventory-warnings-and-evidence-limits)
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/xai-dissect?branch=main)
- [Repository revision reviewed](https://github.com/rmems/xai-dissect/tree/9ec0de193f40c69712440dcc63e9fb9aac184ae8)

*Wiki updates by Codex (OpenAI).*
