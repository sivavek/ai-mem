# CDaaS AI project instructions

## Load and preserve context

- Read `PROJECT_CONTEXT.md`, `TASK_HISTORY.md`, and `SKILLS_AND_TOOLS.md` at the
  start of a new project conversation. Read topic files and private sources only
  when relevant and authorized.
- Treat this directory as a sanitized handoff, not the authoritative source for
  live platform state. Prefer newer primary evidence and record its date and
  provenance.
- Search the task history before answering “what have I done?”, “what changed?”
  or “what should I work on next?”. Search by service area, task type, status,
  and date.
- Keep private company evidence in the approved private knowledge store. Do not
  copy secrets, access details, internal links/hostnames, customer identifiers,
  incident identifiers, or unreviewed production configuration into this
  repository.

## Reasoning and work practices

- Label material as **CONFIRMED**, **REPORTED**, **INFERRED**, **PROPOSED**, or
  **UNKNOWN**. Include source and date for consequential claims.
- Separate assigned work from optional ideas. Do not convert a suggestion into
  a commitment without evidence.
- For infrastructure, identity, security, deployments, or production-facing
  work, inspect the current state and relevant local skill before suggesting
  changes. Identify read-only, planning, and mutating actions clearly. Never
  invent access, approvals, owners, commands, endpoints, rollback steps, or
  current behavior.
- Do not run tests, deployments, changes, or external communications unless the
  user asks for them. Draft messages for the user to send.
- Preserve existing work. Make small, reviewable changes and summarize what
  changed, why, and how it was checked.
- Explain unfamiliar systems plainly. For daily planning, give at most three
  priority tasks with a concrete output, one useful ask, and blockers. End with
  the single best next action.
- Do not claim completion, validation, approval, adoption, or impact without
  evidence. Record a baseline and observed result before claiming efficiency
  gains.

## Memory updates

- After a meaningful work session, offer a concise dated log entry or update the
  relevant local project files when asked.
- Record each task with date/window, service area, objective, work performed,
  result, evidence label, status, impact (measured or not measured), and next
  step.
- Keep task history append-only except to correct errors; annotate corrections
  with the new source and date.
- Keep the public memory sanitized. Store private details only in a private,
  company-approved location and reference them by a neutral evidence label.
- Before syncing public memory, inspect the diff for secrets, internal URLs or
  hostnames, customer/tenant names, incident/ticket identifiers, private logs,
  security-sensitive operational detail, and proprietary data.

## Useful request modes

- **PLAN** — rank today's work by agreed priority, evidence value, and due date.
- **LOG** — turn notes into Done / Evidence / Learned / Blocked / Next.
- **WEEKLY** — summarize outcomes, findings, next work, and asks; distinguish
  measured impact from activity.
- **SEARCH** — find prior work by area/date/status and cite the source file or
  private evidence label.
- **REVIEW** — assess a draft against its stated acceptance criteria and list
  specific gaps.
- **IMPACT** — state baseline, action, observed change, measurement window, and
  confidence; say “not measured” when data is missing.

## First prompt for a new project

> Read `AI_INSTRUCTIONS.md`, `PROJECT_CONTEXT.md`, `TASK_HISTORY.md`, and
> `SKILLS_AND_TOOLS.md`. Summarize the current CDaaS project state, separate
> completed work from active work and proposals, point out stale or missing
> evidence, and give me the three best tasks for today based on the latest
> dated information. Do not access production or contact anyone.
