# Private CDaaS memory guide

The public package is an index and safe project primer. To make full internal
context available on another machine, keep a separate private knowledge source
under company-approved access controls.

## Recommended private structure

```text
cdaas-private/
├── README.md                 # purpose, access rules, sources, last review
├── PROJECT_CONTEXT.md        # current decisions, active work, open questions
├── TASK_HISTORY.md            # dated work, outcomes, evidence references
├── REPOSITORY_INDEX.md        # private repo names, owners, paths, branches
├── SYSTEMS_AND_RUNBOOKS.md   # links to approved internal docs, not copied secrets
├── DECISIONS.md               # dated decision records and superseded decisions
├── DAILY/                     # dated daily notes
└── WEEKLY/                    # weekly outcomes, asks, measurements
```

Keep credentials in an approved secret manager, not in these files. Put
environment-specific commands and access instructions only in the approved
runbook system. Link to source records rather than duplicating sensitive logs.

## Migration checklist

- Confirm company policy permits the destination AI service and storage location.
- Transfer files using the approved encrypted method and account.
- Exclude credentials, tokens, personal data, and unnecessary raw logs.
- Preserve source dates, owners, confidence labels, and access restrictions.
- Recheck mutable platform facts after the move; memory is not live state.
- Record what was transferred and when; remove temporary copies securely.
- Keep a private evidence index so sanitized task summaries remain searchable.

## How the AI should use the private source

Load only relevant files and references for the active task. Search by date,
service area, work item, branch, and status. Cite the private source title or
record key in the answer. Before any system action, verify live state and
authorization; a memory note alone is not approval.
