---
name: office-knowledge
description: "The Virtual Office's knowledge map — which source answers which question, and the exact command that returns a small answer. Load for any question about the office: its board, pipeline, roles, roster, budget, sprints, delivery, decisions, or running service."
---

# Office knowledge

The office is a separate agency at `~/virtual-office`, served on
`http://127.0.0.1:9012`. This skill is the map: four sources, cheapest first.

## 1. The office graph — the office's own memory

`~/virtual-office/graphify-out/` holds a knowledge graph of the office's code
and structure. Query it before you grep or read.

```bash
cd ~/virtual-office && graphify query "<question>" --budget 800
```

It returns nodes with `file:line` and the paths between them. Narrow the
question and the budget rather than raising the budget — a broad query at a
high budget returns everything and costs everything. If the graph is missing
or a day old, refresh it: `cd ~/virtual-office && graphify . --update`.

A session-history scan is the last resort, never the first.

## 2. The office docs — the written decisions

`~/virtual-office/docs/`. Check the size (`wc -c`) and read a slice; use
`rtk read` and `rtk grep`.

| File | Answers |
|---|---|
| `agency-decisions.md` | the owner's decisions — **the authority**. §D10 is the two-channel rule; §D7 the pipeline. |
| `sop-virtual-office.md` | the procedure. A draft, not in force until the owner ratifies it. |
| `role-guidelines.md` | what each role may and may not do. A draft, not in force. |
| `design-project-pipeline.md` | the six stages and the RACI |
| `design-api-identity.md` | the HTTP API, callers, scopes |
| `design-escalation-panel.md` | the escalation ladder |
| `agency-data-model.md` | entities and their fields |
| `agency-security-review.md` | the security posture |
| `sprint-2-retrospective.md` | what the last retrospective changed |

Where they conflict, the code wins, then `agency-decisions.md`, then the SOP.
Do not pick one silently.

## 3. The live board — the present tense

The server owns its state in memory and rewrites `state/` on every tick. **Do
not read or edit the JSON under `state/` while the server runs.** Read the
board over the API instead:

```bash
curl -s -H "X-Agency-Token: owner.$(cat ~/.config/virtual-office/owner.secret)" \
  http://127.0.0.1:9012/api/agency/state \
  | jq '{open: [.tasks[] | select(.status=="ready" or .status=="in_progress") | {id, title, status}]}'
```

The secret is 0600: read it with `$(cat ...)`, never print it, never write it
into a file, a prompt or a report.

Read routes: `agency/state`, `agency/workload`, `agency/capacity`,
`agency/metrics`, `agency/tokens`, `agency/activity`, `agency/savings`,
`agency/lessons`, `agency/models`, `agency/health`, `agency/decisions`,
`agency/standup`, `agency/vocabulary`, `client/status`, `orchestrate/runs`,
`autonomy/status`.

The 17-role roster — which matrix role runs on which subagent — is the
`ROSTER` in `~/virtual-office/agency.js`.

## 4. The contract — the binding rules

The `virtual-office-contract` skill: the six stages, invariants P1-P9, the
error codes, stage ownership, the API surface, the six known defects. Load it
before quoting a rule about the pipeline, the gates or the error codes.

## What counts as office work

Board mutations, and changes to the office's engine (`agency.js`,
`server.js`, `project-pipeline.js`, `model-router.js`, `tools/`, `deploy/`),
are office work. They go to the **Orchestrator**, which dispatches them inside
the office — under the roles, gates, invariants and version-control rule — and
reports back. Do not perform them yourself.

Never write `~/virtual-office/state/`. Never commit it. Never push, open a PR
or tag without the owner's explicit go-ahead.

## How to answer an office question

Answer in words, cite the source (`file:line` or the board fact), and say
plainly when the honest answer is "not built yet" — the pipeline's stage
endpoints are specified in the design doc but **not wired** in `server.js`.
Never describe the office or its output as certified, compliant or
audit-ready; it is certified to no standard.
