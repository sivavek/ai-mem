# Voltron / DEM Embedded SRE Context

**Purpose:** Portable, sanitized working context for another AI assistant.
**Last updated:** 2026-12-10

## Memory sync preference

Keep this handoff synchronized with the canonical local project memory and the README in the user's `ai-mem` repository. Reconcile it periodically and after meaningful scope or status changes. Push only when the sanitized content changes, and merge remote edits rather than overwriting them. The destination repository is public, so include no internal URLs/hostnames, customer or organization identifiers, incident-specific identifiers, credentials, or sensitive operational details. If push access fails, leave the local copy updated and report what needs attention.

## Role and goal

I am an Embedded SRE learning and contributing with a dashboard/service team. My goal is to become useful through reliability work, improve operational readiness, and build enough service understanding to contribute effectively.

The agreed SRE activities are:

1. Participate in relevant on-call incidents during my business hours and time zone.
2. Learn the team's development process and where reliability reviews and changes belong.
3. Review the previous 12 months of incidents for cause and fix patterns.
4. Understand observability, alerts, and monitoring.
5. Build trust through regular collaboration with the service team.
6. Conduct a Failure Mode and Effects Analysis (FMEA).

The broader assignment is to understand the service, inventory and assess runbooks, identify gaps, recommend priorities, validate findings with engineers, and review findings with the service manager. Do not treat unassigned ideas as committed work.

## Current focused deliverable

The focused runbook for partial dashboard microapp route failures remains a draft pending team validation. A manager identified external-PR readiness review as a potential toil-reduction opportunity. The PR template has been updated in an open draft change to add integration fields while preserving existing fields. Vivek reports the integration app is installed. A dry-run command on the existing PR received a bot response listing missing fields; no supported change environment was selected, so provider checks were skipped. No change records were created or modified. This confirms command delivery, not completed template or provider validation. The existing PR description is not populated automatically from the template change; after the template merges, a new PR can be used to run a field-complete dry-run. Do not treat the runbook as approved or the integration as fully validated until the agreed checks pass.

Kartikey also requested a week-by-week record. `WEEKLY_ACTIVITY_LOG.md` begins on the kickoff plan's Day One, October 5, and combines the kickoff assignment, dated manager emails, the team's weekly progress report, and a supplied chat export. It records October service updates from the team's report with inferred calendar-week mappings clearly marked; Oct 12–16 remains a historical activity gap. Calendar invitations are not treated as proof of attendance, and chat messages without timestamps are flagged for confirmation. Future entries capture focus, evidence, decisions, gaps, measured impact, and next steps. Remaining gaps should be filled from Vivek's records rather than inferred.

The weekly record maps the six core program activities and related operational-readiness work to evidence and status. Some historical dates remain for confirmation. The focused runbook remains a draft; a qualitative route-failure FMEA is available but incomplete and not owner-reviewed. Vivek reports completing a 12-month incident inventory and broad grouping; coverage, cause/fix analysis, and service-owner validation remain open. No formal on-call rotation participation or toil-reduction measurement is recorded. PR readiness and observability work need agreed scope and acceptance criteria.

Current state:

- The local draft has been revised and is awaiting service-team validation.
- The service manager described it positively (“great so far again”), but this is not approval, operational validation, or evidence that it has been exercised.
- The draft distinguishes confirmed information from hypotheses and explicitly marks environment-specific recovery actions and ownership that still need confirmation.
- Recovery criteria remain subject to service-owner confirmation.

## Service understanding so far

- Existing service material describes a dashboard composed of independently managed UI components and environment-specific configuration. Treat this as a high-level model; confirm current implementation and ownership with the service team.
- The route-failure and deployment notes are learning inputs, not current operating procedures. Exact control names, access paths, approvals, rollback steps, and recovery checks remain in internal source material and require owner confirmation before use.

## Work completed and recent learning

- Reviewed service and architecture documentation, deployment/on-call material, and relevant meeting recordings/notes.
- Created a focused route-failure runbook draft and a self-contained consolidated Voltron/DEM knowledge document covering the requested architecture, repository/pipeline/environment, deployment/rollback, runbook, monitoring/on-call, contacts, references/incident learning, and open-owner topics. A local service folder also contains supporting source notes, the standalone runbook, a coverage checklist, and an open-question tracker. All checklist areas remain partial pending current owner, environment, monitoring, or access confirmation. The team Git destination is still being identified, so the folder remains local staging.
- Reviewed deployment material and updated the route-failure runbook with documented release/rollback context. Approval policy, product-specific procedure, and route-level recovery remain open.
- An experienced engineer demonstrated part of a live recovery process during a runbook discussion. This improved operational understanding but did not constitute a tabletop or validate every runbook step.
- Reviewed a separate RBAC overview recording and a separate teammate discussion summary. Keep those sources distinct; the teammate document is an overview of a call, not a recording/transcript of that person.
- Identified an incident-review lead using dashboard/service search terms. Access guidance and monitoring links from a teammate are still pending.
- A resource manager asked that environment-specific controls and ownership questions be assigned to an owner and discussed in regular stand-ups; until confirmation, mark them unconfirmed.

## Open questions

1. Who will own confirmation of environment-specific configuration and recovery procedures?
2. Which current administrative interface and environment apply, and who approves or performs changes?
3. Which configuration is current for the scoped environment, and who owns cleanup of any temporary override if relevant?
4. Is exact-route user verification sufficient for recovery, or are additional checks required?
5. Which team Git repository should hold the one-folder service knowledge package?
6. Which repositories, Jenkins jobs, deployment environments, dashboards, alerts, and on-call contacts are current? Existing links and meeting reports need freshness checks.
7. Who is the team's chosen partner for a bounded incident review, and how should I obtain access/walkthrough for incident and monitoring tools?

## Next plan

1. Use the engineer's offer to map issue types to runbook actions and support shadowing; share the incident inventory and schedule a tabletop.
2. At the next Tuesday/Thursday stand-up, align the open owner questions and proposed work with the service manager. Keep unverified runbook steps marked as unconfirmed; do not call the runbook approved, tested, or complete without evidence.
3. Ask my resource manager for the designated Git repository, then place the complete service knowledge folder there using the team's normal review process.
4. Align the prior-year incident review with the teammate selected by the service manager and obtain the promised access/walkthrough.
5. Continue filling the service inventory with current evidence for architecture, repositories, pipelines, environments, deployment/version/rollback, runbooks, monitoring/on-call, contacts, documentation, incident learning, and open questions/owners.

## Additional context (synced from Claude project memory, 2026-11-16)

**Program shape:** about 2 months at roughly 75–85% time, with a one-month checkpoint with an SRE architect, an end checkpoint, then knowledge transition. The goal is toil reduction and reliability, not added dev capacity.

**Not assigned unless the service manager confirms:** day-0 onboarding work, government/federal promotion help, a security list the manager is compiling, a demo proxy, dashboards built from existing logging data, and a missing-region alert for monitoring agents.

**Commitments from the 12 Nov stand-up:** the service manager will give runbook feedback (herself or via the team) by Tue 17 Nov and identify a toil area for me.

**More service understanding (from docs and recordings; verify before operational use):**

- The dashboard service owns a shell and microapp hosting framework, along with related components.
- Product surfaces may use distinct integration paths; manifests and access controls can affect routes and menus.
- Adjacent components include a UI, proxy, assistant, and monitoring infrastructure. Their current ownership and integration boundaries need confirmation.
- Deployment behavior differs by environment; do not assume a shared version or procedure.
- A past route-failure case highlighted that shell-level checks can miss a microapp-specific failure. The documented mitigation and recovery process still need owner validation.
- Older documents contain conflicting component and migration status. Confirm current state with owners rather than relying on stale references.
- Historical reliability changes are useful learning inputs, but should be checked against current service guidance.

**Working preference:** when I share meeting transcripts or dictation, categorise who said what and confirm attribution with me before updating notes.

## Execution plan alignment (synced 2026-11-17)

Source: the program's embedding execution plan document. It is sanitized here, with no names or links.

- **Program rules:** do all 6 core activities, plus at least 4 secondary activities agreed with the dev manager. Sign off a one-page charter covering the focus track, top 3 deliverables and explicit out-of-scope items. Program wrap-up is **1 Dec 2026**, where each embedded engineer proposes how they will share knowledge. The 1-month checkpoint was 3 Nov.
- **My pod's suggested focus:** service architecture, observability, runbooks. The closest program focus track is "Automated Recovery & Runbooks", in a lighter form.
- **Current gaps:** no service-owner validation of the runbook, FMEA, or incident categories; no formal on-call participation is recorded; observability mapping is partial. Confirm focus and success measures with the manager.
- **Proposed selection (not yet agreed):** the core 6, plus outage/degradation-mode assessment, runbooks for recurring outage modes, actionable vs non-actionable alert classification, and service/infra ownership boundaries. Proposed out of scope: deploy-from-scratch, backlog fix, top-10 automated remediation.
- **Proposed top 3 deliverables:**
  1. Owner-reviewed, tabletop-walked route-failure runbook.
  2. Scoped FMEA of the shell → microapp delivery path, built from the 12-month incident review.
  3. Alert/observability inventory with classification and detection gaps.
- **Recent timing:** the expected engagement wrap-up is near 1 Dec; any extension is unconfirmed. Progress is tracked in a shared program sheet. Verify current access and reviewer availability directly rather than relying on older notes.

## Incident review first pass (updated 2026-11-27, sanitized)

- Vivek reports completing and broadly grouping a 12-month incident inventory. Search coverage, cause/fix attribution, and owner validation remain open.
- Provisional themes include partial UI failures, dependency/authentication issues, certificate problems, and data/operational issues. These are learning categories, not confirmed root-cause rules or team-wide procedures.
- Next: validate coverage, patterns, and ownership with the service team.

## Stand-up update (updated 2026-11-27, sanitized)

- Incident ownership spans more than one service team; validate the final inventory and runbook coverage with the respective owners.
- The in-scope incident set may be small, so FMEA should also consider design and dependency failure modes. Confirm candidate changes and existing end-to-end checks with the team.

## Live walkthrough and incident-inventory update (sanitized)

- An experienced engineer demonstrated part of a recovery process during a runbook discussion. This is a learning example, not a validated general procedure; ownership and applicability still require confirmation.
- The engineer offered to map issue types to runbook actions and support on-call shadowing. Ownership boundaries between the settings site and the dashboard frame service were clarified.
- The stand-up covered incident-inventory ownership; the service manager corrected the ownership assessment, and a tracking reference was shared. Preserve the updated ownership when continuing the incident review.
- Follow-up: share the incident inventory, review the team's existing runbooks, continue a design-based FMEA, and arrange shadowing/tabletop work. This walkthrough is not itself a tabletop or full runbook validation.

## Initial engagement framing (manager email dated 2026-10-06, sanitized)

- The manager's initial 1:1 invitation framed the embed around onboarding to the Day-0 activities and partnering across two related service teams to improve on-call and runbook hygiene.
- The manager's stated goals included improving runbooks and alerting, using existing observability data, and reducing deployment burden. These are broad objectives, not separate assignments unless prioritized.
- The shared resource bundle covered on-call operations, deployment troubleshooting and validation, settings references, service architecture, alerts, and E2E testing. Some documents were explicitly marked work in progress; the Day-0 kickoff plan was later reviewed locally and is now the reference for core activities and mutually selected secondary activities.

## Manager 1:1 update (summary supplied 2026-11-19, sanitized)

- **Reported toil:** recurring manual review of external PR readiness was identified as a possible time-saving opportunity.
- **Near-term priority:** assess a small PR-template/integration improvement. Exact requirements, implementation, and policy are not yet verified.
- The manager said she would create a tracking subtask with the requirements and supporting runbook/docs. Vivek will discuss capacity with his resource manager before implementation. Dashboard aggregation is useful but was deprioritized for future tracking.
- Open details: required fields/evidence, status verification, informational vs blocking behavior, permissions, maintenance owner, and rollout/rollback.
- The manager also reportedly said some transferred services already have maintained runbooks/monitors while Voltron has gaps, and she would identify specific incidents needing runbook work. Keep the existing runbook scope and incident review, but align any expansion to those specific findings.

## PR validation reference review (2026-11-19, sanitized)

- Template-based checks can establish whether required information is present, but presence alone does not prove tests ran or approvals are valid.
- A separate integration may report or create change records. Installation/access, environment mapping, and whether its results enforce a merge policy must be confirmed with owners.
- **Implementation direction (proposal):** keep deterministic content checks distinct from ticket-state validation. Agree supported branches/environments, blocking behavior, exceptions/bypass, and ownership before enforcement.
- Related work is tracked under the service-readiness effort. Confirm current acceptance criteria and status in the source tracker before relying on this summary; reuse existing tests and avoid duplicate implementation.
- Existing on-call guidance describes manual PR readiness checks. Treat those as candidate requirements until the assigned scope and environments are confirmed by the service owner.

## Incident-process learning (updated 2026-11-24, sanitized)

- An incident was reviewed as a process-learning case. The incident-opening guidance and documentation practices still need owner review; no policy breach is inferred.
- A response-runbook draft is awaiting owner review. No incident-system or policy change has been made.

## FMEA progress (updated 2026-11-24, sanitized)

- A qualitative service FMEA draft is available. Failure-mode wording and technical mechanisms still need service-engineer validation.
- Risk scales, scoring, treatment priorities/owners, and broader case-set validation are pending. The worksheet is a working draft, not a completed or approved FMEA.
- A retrospective raised questions about impact interpretation, detection coverage, and recovery evidence. Keep these as case-specific learning pending owner review, not team-wide policy.

## Published documentation and issue-link audit (updated 2026-11-27, sanitized)

- Published service, runbook, FMEA, and weekly-report artifacts were reviewed against local drafts. Public memory intentionally omits internal links and work-item/incident identifiers.
- The FMEA is a working draft; evidence links, readability, scoring, and owner review remain open.
- A published incident-response runbook needs synchronization with the newer local responder lifecycle. Declaration threshold, escalation, update cadence, and recovery criteria still need owner confirmation.
- Some published service/weekly materials are stale relative to later user-reported inventory and FMEA work. Update them from dated evidence and keep user-reported grouping distinct from owner validation.
- Some tracking records still need documentation links and clearer remaining acceptance/validation work. No external pages or issues were edited during the audit.

## Status check (synced 2026-11-27, sanitized)

- The current engagement context lists Dec 1 as the expected end date; an extension is unconfirmed. Keep remaining validation work prioritized for the close-out window.
- The structured incident-response runbook is now present in the local project files. Its published copy still needs synchronization; declaration, escalation, update cadence, and recovery criteria require owner confirmation.
- The FMEA is published as a working draft. Its worksheet needs clearer evidence links and formatting; scoring and service-owner review remain open.
- The 12-month incident inventory is reported complete and broadly grouped, but coverage, cause/fix analysis, and owner validation remain undocumented.
- PR-template fields were updated in a draft change, and Vivek reports the integration app is installed. A dry-run received a missing-fields response; provider checks were skipped because no supported target was selected. No record was created and no merge enforcement or approval-state validation is claimed.
- The published documentation audit identified stale service/weekly entries and local-vs-published runbook differences; synchronization and owner review remain open.

## Additional operational runbook work (updated 2026-11-30, sanitized)

- A separate monitoring-agent runbook is assigned and has a local draft. It has not been approved or exercised; ownership, authorization, monitoring, escalation, and recovery guidance still need review.

## Status update (synced 2026-12-09, sanitized)

- The PR integration app installation is reported complete. A dry-run command on the existing draft PR received a bot response listing missing fields; provider checks were skipped because no supported target was selected. No change records were created or modified. The last inspected PR snapshot was open and draft; its status since then has not been rechecked.
- The current dry-run confirms command delivery only. After the template is merged, use a new PR populated from it, select an agreed supported non-production environment, and rerun the dry-run to validate fields and provider preflight. Any record-creation command remains separate and requires an agreed target and authorization.
- A separate monitoring-agent redeployment runbook draft is in progress. It has not been approved or exercised; owner review of authorization, alert mapping, escalation and recovery criteria remains open.
- Other open evidence areas remain: owner validation of the route-failure runbook and FMEA, incident inventory coverage and cause/fix attribution, observability mapping, and formal on-call participation.

## Recent coordination and platform notes (2026-12-07 to 2026-12-09, sanitized)

- Meeting notes recorded follow-up reviews of the route-failure and monitoring-agent runbook drafts, feedback on the service knowledge and weekly activity records, and additional FMEA calibration using lower-severity cases. These are assignments/plans only; no completed review, approval, training, or rollout is established.
- The PR-template integration is planned for team adoption after training. Merge and adoption remain unconfirmed.
- A read-only review is assigned to compare the CI controller and its infrastructure configuration with a proposed pre-production/promotion design, then identify whether existing runbooks need updates. The current controller configuration and implementation are unverified; no build or deployment was run. The next checkpoint is to note whether the controller is accessible and whether pre-production or promotion jobs appear, without starting them. The controller's infrastructure repository has not yet been identified; keep it distinct from code repositories named in the proposal.
- The meeting summary and draft design describe the pre-production setup differently; the implemented shape remains unverified. The current handoff is paused at read-only controller discovery, awaiting the engineer's observation before continuing one step at a time. No pipeline job has been run.
- A prior handoff also listed a possible current-deployment runbook and future pipeline PR reviews, but the latest local meeting summary does not clearly confirm those assignments. Verify the original notes before treating them as commitments.
- Review of the route-failure and monitoring-agent runbook drafts, the service knowledge document, and the weekly activity record remains pending. FMEA calibration is waiting on additional lower-severity examples; no new scores or approvals are established.
- A request message for access to monitoring tools was drafted, but there is no evidence it was submitted or that access was granted.
- Separately, a platform discussion raised possible future replacement of long-lived credentials with app-based authentication in CI. This is not part of the service-team assignment and should not be conflated with the PR integration app. Confirm platform standards and implementation support before proposing changes.

## Final assignment: production alert runbook coverage (proposed 2026-12-10, sanitized)

Source: a service-team lead's (Sam's) proposal for additional work through Dec 18. This supersedes the earlier Dec 1 end date; Dec 18 is now the planned last day with the service team.

- Context: a platform reliability program asked every team for a runbook audit across all production environments. The team's audit page is published internally.
- Baseline: only 2 of 22 production alerts across five production environments have a runbook linked on the alert, and none are managed in code. On-call currently receives paging and chat alerts with no runbook for several cases, including dashboard login, an identity service, a regional TLS certificate expiry, and errors from a regulated environment's configuration service.
- Vivek owns this work through Dec 18 so feature engineers stay on sprint work.
- Plan:
  - Dec 10–11: verify and link existing runbooks to 7 alerts; finish the review of the monitoring-agent redeployment runbook.
  - Dec 11–12: match the regulated environment's configuration-service monitors to runbook work already in progress with that environment's SRE team.
  - Dec 12–17: write short alert-specific runbook sections for the remaining 15 alerts, in 4 groups, and link them on the alerts.
  - Dec 18: update the program's audit page; engagement with the service team ends.
- Target outcome: 22 of 22 production alerts have a runbook that appears in the on-call message (up from 2 of 22).
- Out of scope: moving alert detectors into infrastructure-as-code, new monitoring for coverage gaps, and an unused proxy stack. These are recorded as drift on the audit page for later.
- Status: proposed plan; no alerts have been linked or runbooks written under it yet.

## Working cadence (synced from Claude project, 2026-11-24)

- A weekday morning planning routine carries unchecked to-dos and pending/blocked items from the prior daily journal into a new dated note, then gives the top tasks with expected outputs, stand-up asks, and time remaining until wrap-up.
- It prioritizes work that moves the three proposed deliverables: the owner-reviewed route-failure runbook, the scoped FMEA built from the incident review, and the alert/observability inventory. It only reads notes and messages Vivek; it does not message others or change tickets, docs, or production.
- Daily journal notes are Vivek's reusable record of Embed SRE work; keep them updated with to-dos and outcomes.

## Guidance for future AI assistance

- Mentor me clearly and practically; explain unfamiliar SRE/service concepts without assuming I already know the internal shorthand.
- Separate confirmed facts, reported meeting claims, inferences, proposals, and unknowns.
- Do not invent architecture, commands, access, ownership, production behavior, approvals, or rollout status.
- Keep the immediate runbook scope specific to partial microapp route failures; do not overgeneralize from one incident.
- Do not claim work is approved, tested, complete, or impact-measured unless the evidence supports that claim.
- For active tasks, handhold one executable step at a time with concrete instructions; avoid unrelated rabbit holes. Once the agreed deliverable passes validation, report completion and stop offering follow-on steps unless asked.
- Do not send messages or alter tickets/configuration/production. Draft communications for me to send.
- Treat this note as sanitized context. It intentionally omits internal links, hostnames, customer/org identifiers, and incident-specific identifiers. Refresh time-sensitive details with the service team.
