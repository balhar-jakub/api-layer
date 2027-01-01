# Refinement source data

This branch is an orphan on purpose. It carries the source data of feature refinement for
`zowe/api-layer` and never merges into `v3.x.x`.

A tracker on the product manager's machine reads it, adds what GitHub knows (issue, branches,
pull requests, checks) and publishes a snapshot to a private dashboard. The text fields are in
Czech because that dashboard is.

## Layout

| Path | Content |
|---|---|
| `process.yaml` | The refinement process: stages, lanes and gates, with their labels and who moves each gate. |
| `features/gh<N>.yaml` | One file per issue in refinement. Only what GitHub cannot tell. |

## No stored state

No file says which stage a feature is in. Every gate in `process.yaml` is evaluated from evidence,
and a feature sits at the first unmet gate of its lane. What cannot be shown does not count.

## Feature file

| Field | Meaning |
|---|---|
| `issue` | Issue number in `zowe/api-layer`. |
| `short` | Short name shown in lists. |
| `lane` | `kontrakt`, `rychla`, `inzenyrska` or `velke`. A proposal until `lane_confirmed` is set. |
| `lane_confirmed` | `{at, via, by}` once the PM confirmed the lane; `null` before. |
| `today` | `{waiting, total, note}`: scenarios that fail against today's build because the feature is missing. |
| `green` | `{kind, result}`. `branch` = the prototype that made the tests pass is on `hermes/gh<N>-prototype`; `local` = it passed locally and the prototype was not kept; `inconclusive`; `missing`. |
| `decisions` | `{id, text, status, owner, answer}`; `status` is `open` or `closed`. |
| `findings` | What the probe found that the issue does not say. |
| `attempts` | Earlier implementation pull requests. |
| `story_url` | Engineering lane: link to the story handed to the engineer. |
| `split_into` | Too-big lane: the issues this one was split into. |
| `round_closed` | `true` closes the async round before its 48 hours are over. |
| `frozen_sha` | Head of `hermes/gh<N>-tests` at the moment the contract was frozen. |
| `impl_pr` | Implementation pull request in `zowe/api-layer`. |
| `manual_ac` | `{text, verified}`: acceptance criteria no test can assert. |

## Who writes here

- The agent, when a probe produces or changes evidence.
- The tracker, one commit per lane confirmed on the dashboard (`lane_confirmed.via: web`).

The history of this branch is the audit trail.

## Related branches in this fork

| Branch | Content |
|---|---|
| `hermes/gh<N>-tests` | The contract: tests only. |
| `hermes/gh<N>-prototype` | One throwaway commit on top of the tests that makes them pass. Proof of reachability, not a design. |
| `hermes/visualizations` | Review walkthroughs. |
