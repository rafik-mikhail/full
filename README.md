# Agent Skills (`full`)

This repository aggregates all standalone agent skills into a single collection. Each skill lives in its own top-level directory containing its `SKILL.md` definition, `README.md`, and any evaluation guides (`TESTING.md`) or design notes (`NOTES.md`).

## General Skills

| Skill | Directory | Description | Source Repo |
|---|---|---|---|
| Clear Communication | [`clear-communication/`](clear-communication/) ([`SKILL.md`](clear-communication/SKILL.md)) | Help agents communicate clearly, preserve material information, and support user decisions without unnecessary cognitive effort. | [clear-communication](https://github.com/rafik-mikhail/clear-communication) |
| Write Agent Skill | [`write-agent-skill/`](write-agent-skill/) ([`SKILL.md`](write-agent-skill/SKILL.md)) | Design, write, revise, and evaluate reusable agent skills. | [write-agent-skill](https://github.com/rafik-mikhail/write-agent-skill) |

## Security-Scan Triage Workflow

A six-step workflow taking received security-scan reports from ingestion to traceable fix pull requests:

`Normalize` → `Deduplicate` → `Prioritize` → `Validate` → `Decide` → `Batch`

| Step | Skill | Directory | Description | Source Repo |
|---|---|---|---|---|
| 1 | Normalize Scan Report | [`normalize-scan-report/`](normalize-scan-report/) ([`SKILL.md`](normalize-scan-report/SKILL.md)) | Convert existing security-scan reports (SARIF and scanner-native exports) into common finding records without changing scanner claims. | [normalize-scan-report](https://github.com/rafik-mikhail/normalize-scan-report) |
| 2 | Deduplicate Scan Findings | [`deduplicate-scan-findings/`](deduplicate-scan-findings/) ([`SKILL.md`](deduplicate-scan-findings/SKILL.md)) | Link normalized findings reporting the same issue into clusters without deleting records, tag mechanical fix targets, and count findings per rule. | [deduplicate-scan-findings](https://github.com/rafik-mikhail/deduplicate-scan-findings) |
| 3 | Prioritize Scan Findings | [`prioritize-scan-findings/`](prioritize-scan-findings/) ([`SKILL.md`](prioritize-scan-findings/SKILL.md)) | Order findings into a work queue using CERT/CC SSVC, KEV, EPSS, exposure, and reachability, and route each finding (`fix-first`, `sample-rule`, `validate`, or `defer-track`). | [prioritize-scan-findings](https://github.com/rafik-mikhail/prioritize-scan-findings) |
| 4 | Validate Scan Finding | [`validate-scan-finding/`](validate-scan-finding/) ([`SKILL.md`](validate-scan-finding/SKILL.md)) | Validate one existing finding of any category against authorized evidence and return an evidence-backed disposition (`confirmed`, `refuted`, `dependent`, or `unresolved`). | [validate-scan-finding](https://github.com/rafik-mikhail/validate-scan-finding) |
| 5 | Decide Finding Action | [`decide-finding-action/`](decide-finding-action/) ([`SKILL.md`](decide-finding-action/SKILL.md)) | Recommend and record one action for a finding along with rationale, owner, timing, approval state, and a canonical fix key for batching. | [decide-finding-action](https://github.com/rafik-mikhail/decide-finding-action) |
| 6 | Batch Finding Fixes | [`batch-finding-fixes/`](batch-finding-fixes/) ([`SKILL.md`](batch-finding-fixes/SKILL.md)) | Batch approved fix decisions by fix key, write a plan for approval, and open one traceable branch and draft pull request per batch. | [batch-finding-fixes](https://github.com/rafik-mikhail/batch-finding-fixes) |

## SAST Finding Review Helpers

Used standalone for single-finding static-analysis review, or invoked by `validate-scan-finding` for SAST findings.

| Skill | Directory | Description | Source Repo |
|---|---|---|---|
| Prepare Scan Slice | [`prepare-scan-slice/`](prepare-scan-slice/) ([`SKILL.md`](prepare-scan-slice/SKILL.md)) | Collect a traceable source evidence slice (`handoff.md`) for one existing security-scan finding without deciding validity. | [prepare-scan-slice](https://github.com/rafik-mikhail/prepare-scan-slice) |
| Investigate Scan Issue | [`investigate-scan-issue/`](investigate-scan-issue/) ([`SKILL.md`](investigate-scan-issue/SKILL.md)) | Review one existing static-analysis finding from source evidence and produce a scoped disposition (`confirmed`, `refuted`, `dependent`, or `unresolved`). | [investigate-scan-issue](https://github.com/rafik-mikhail/investigate-scan-issue) |

## Retired Skills

| Skill | Directory | Status & Notes | Source Repo |
|---|---|---|---|
| Group Findings by Root Cause | [`group-findings-by-root-cause/`](group-findings-by-root-cause/) ([`SKILL.md`](group-findings-by-root-cause/SKILL.md)) | **Retired.** Archived because grouping before validation guessed at shared causes from unvalidated findings. Its responsibilities moved into `deduplicate-scan-findings`, `decide-finding-action`, and `batch-finding-fixes`. | [group-findings-by-root-cause](https://github.com/rafik-mikhail/group-findings-by-root-cause) |

## Usage

Copy any skill directory (or the entire repository) into your agent's skills directory so each skill is loaded from `<skill-name>/SKILL.md`. See each skill's own `README.md` for required inputs, outputs, instruction-file gists, and testing instructions.
