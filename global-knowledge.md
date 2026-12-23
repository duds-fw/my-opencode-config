# Global Knowledge Index — OpenCode / Office

This file is injected into Claude (and other models) so they discover and use our global knowledge before doing work.

## Knowledge-first rule

- Query the knowledge graph **before** grepping, reading files, or scanning session history.
- If `graphify-out/graph.json` exists for the project you are working in, run:
  `graphify query "<question>" --graph <project>/graphify-out/graph.json`
- If the graph is missing or older than a day, refresh it first:
  `graphify . --update` (run from the project root).
- Facts learned during a task must be written back into the graph. A fact that lives only in a transcript is a fact we pay for again.

## Global instruction sources (read these when their project is in scope)

- OpenCode global: `/home/opencode/.config/opencode/AGENTS.md`
- OpenCode config: `/home/opencode/.config/opencode/opencode.jsonc`
- Office root rules: `/root/AGENTS.md`
- Virtual Office rules: `/home/opencode/virtual-office/AGENTS.md`
- Agency decisions (source of truth): `/home/opencode/virtual-office/docs/agency-decisions.md`
- Graphify guidance: `~/.claude/skills/graphify/SKILL.md`, `/home/opencode/.config/opencode/skills/graphify/SKILL.md`

## Knowledge graphs

- `/root/graphify-out/graph.json` (+ `/root/graphify-out/GRAPH_REPORT.md`)
- `/home/opencode/virtual-office/graphify-out/graph.json` (+ `/home/opencode/virtual-office/graphify-out/GRAPH_REPORT.md`)

## Roles / channels

- This session (owner-facing) is handled directly by the Orchestrator.
- Office work (board, roles, budget, sprints, delivery, service defects) is dispatched to the owning office role, verified, and reported back.
- Source of truth for the split: `virtual-office/docs/agency-decisions.md` §D10.

## Token discipline

- Use `rtk` wrappers (`rtk ls`, `rtk read`, `rtk grep`, `rtk git`, `rtk diff`, `rtk json`, `rtk tree`, `rtk wc`).
- Filter structured output at the source (`jq`, `python3 -c`, `grep -m`, `head`).
- Use `caveman_compress` / `caveman_toon_encode` for bulky output; recover with `caveman_retrieve`.
- Report outcomes and paths, not file contents.

## Loop discipline (binding everywhere)

- **No overthinking.** Smallest thing that fully answers the request. Reason
  before acting, once, and put the reasoning in the artefact — not in the
  deliberation. Analysis past the point where the evidence settles the
  question is cost, not rigour.
- **No overlooping.** No re-reading a file, no re-running an unchanged
  measurement or test, no re-opening a validated decision without new
  evidence, no self-review cycle that produces no new evidence, no identical
  repeated tool call. Two attempts at a failing step; the third is a blocker
  to report. Stop when the acceptance criteria are met and report.
- Full text: `/home/opencode/.config/opencode/AGENTS.md` ("No overthinking.
  No overlooping.") and `/home/opencode/virtual-office/AGENTS.md`.

## Current configuration facts

- Kiro was removed on 2026-12-23: no Kiro provider, no `opencode-v2-kiro-auth` plugin, and no proxy on `127.0.0.1:11436`. The default model is now `opencode-go/subq-savant-1.4-free`; pick a model explicitly for anything else.
- OpenCode compaction now keeps `150000` tokens and triggers with a `100000`-token buffer (≈90% usage on 1M-context Claude), not the previous 800000-token buffer.
