# CDaaS project memory

This folder is the portable, cross-tool project root for CDaaS work. It is
written for search and continuity across machines and AI assistants.

## Load these files first

1. [`AI_INSTRUCTIONS.md`](AI_INSTRUCTIONS.md) — assistant behavior and memory
   update rules.
2. [`PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md) — platform areas, working
   principles, current initiative snapshot, and known limits.
3. [`TASK_HISTORY.md`](TASK_HISTORY.md) — searchable record of work themes,
   outcomes, evidence, and unresolved validation.
4. [`SKILLS_AND_TOOLS.md`](SKILLS_AND_TOOLS.md) — skill routing and portability
   notes.
5. [`PLANNING_AND_PERFORMANCE.md`](PLANNING_AND_PERFORMANCE.md) — day/week
   planning, outcomes, and impact measures.

## Important data boundary

The `ai-mem` repository is public. This package is intentionally sanitized. It
does not contain credentials, internal URLs or hostnames, tenant or customer
identifiers, exact infrastructure coordinates, production commands, internal
ticket identifiers, or private incident details. The local workspace's
`memory.md` and company repositories hold the more detailed working record;
keep those in private, company-approved storage before using another machine or
AI service. Do not copy the private record into this public repository.

For a full internal knowledge base, create a private company-controlled
repository or approved knowledge space and put the detailed `memory.md`, source
links, runbooks, decision records, and evidence index there. Keep this public
folder as the portable index and non-sensitive operating context.

## Starting on another machine

1. Clone the `ai-mem` repository using the approved Git account.
2. Open `ai-mem/cdaas/` as a project/folder in the AI tool.
3. Add `AI_INSTRUCTIONS.md` to the tool's project-instructions feature. If it
   only loads a conventional file, copy the instructions into that tool's
   supported project file (for example, `AGENTS.md`, `CLAUDE.md`, or
   `GEMINI.md`). Keep this file as the source of truth.
4. If allowed, add private company source repositories or the private knowledge
   checkout as separate workspace folders. Keep credentials in the machine's
   secret manager and never in project files.
5. Start with the prompt in `AI_INSTRUCTIONS.md`; then ask for a PLAN, LOG,
   WEEKLY, REVIEW, or SEARCH view as needed.

Do not place proprietary source checkouts under this public repository unless
the repository owners explicitly approve that arrangement.

## Memory maintenance

When new work arrives, add a dated entry to `TASK_HISTORY.md`, update the
current snapshot in `PROJECT_CONTEXT.md` only when status changes, and record
measured outcomes in `PLANNING_AND_PERFORMANCE.md`. Link evidence using a
private-safe reference label (for example, `internal ticket — stored in private
index`) rather than pasting a restricted URL here. Preserve distinctions
between confirmed, reported, inferred, proposed, and unknown.

Templates are in [`templates/`](templates/).
