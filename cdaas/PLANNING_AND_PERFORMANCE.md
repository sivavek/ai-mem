# Planning and performance tracking

Use this file to turn activity into outcomes. Do not equate tickets closed,
meetings attended, or documents written with reliability or efficiency impact.

## Daily planning

At the start of the day:

1. Read the latest daily log and current assignment/evidence in private sources.
2. Carry forward incomplete tasks with their reason and owner/dependency.
3. Pick up to three tasks, including one that produces durable evidence or
   improves operational readiness.
4. For each task, define a concrete output and a small stopping condition.
5. List one specific ask only when it removes a real dependency.

## Weekly review

Report:

- **Outcomes:** completed work and evidence, with status.
- **Findings:** risks, patterns, or decisions learned.
- **Impact:** measured change, or explicitly “not measured.”
- **Next:** no more than three priorities aligned to current assignment.
- **Asks / dependencies:** owner, question, and needed-by date when known.

## Performance measures to consider

Choose only measures tied to an agreed goal and an available, approved data
source. Define the baseline and window before comparing.

| Goal | Example measure | Guardrail |
|---|---|---|
| Reduce toil | Median manual minutes per recurring task; number of handoffs; repeated support contacts. | Sample the same task and population before and after. Keep estimate and observed time separate. |
| Improve recovery | Time to identify cause, time to restore, successful recovery rate. | Use comparable incidents and distinguish severity, detection, and response windows. |
| Improve CI reliability | Pipeline success rate, failure category, rerun rate, queue time. | Separate infrastructure failures from project/test failures. |
| Improve migration confidence | Required user paths validated, failed checks found before rollout, rollback rehearsal status. | Count checks with explicit criteria; a green page alone is not full-path validation. |
| Improve support quality | First-contact resolution, time to route to correct owner, repeat issue rate. | Do not claim causality from a small sample; preserve case privacy. |
| Improve documentation | Runbook coverage, owner review date, successful walkthrough, alert-to-runbook reachability. | “Document exists” is not equivalent to tested or approved. |

## Impact record

For each improvement, record:

`Problem → action → baseline → observed result → measurement window → evidence → confidence`

If baseline or result is missing, write **not measured** and identify the data
needed. Do not manufacture estimates from memory.

## Templates

- Daily log: [`templates/DAILY_LOG.md`](templates/DAILY_LOG.md)
- Weekly review: [`templates/WEEKLY_REVIEW.md`](templates/WEEKLY_REVIEW.md)
