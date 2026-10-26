# xai-dissect Wiki

![Banner](images/banner.jpg)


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

*Last updated: October 26, 2026 · Updated by: Wiki Keeper (Grok Bot) · Code reference: `959678b` (main)*
