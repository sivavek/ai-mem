# CDaaS project context

**Updated:** 2026-12-11
**Purpose:** Sanitized portable context for CDaaS engineering and SRE work.

## Role and outcomes

The work spans a shared CI/CD platform and its supporting infrastructure,
Jenkins controllers and agents, build images, platform tooling, SonarQube,
deployment automation, and service support. The recurring goals are reliable
platform operations, safer upgrades and migrations, clear support boundaries,
reduced manual toil, and evidence-backed documentation.

Use this memory to build continuity across investigations and identify trends.
Do not treat the list of historical tasks as a current commitment. Confirm the
latest assignment, owner, acceptance criteria, and due date from current private
evidence.

## Platform and work areas

- **Jenkins platform:** controllers, shared libraries, agents, plugins,
  credentials integration, storage/capacity, network paths, and job support.
- **Agent fleet and images:** standard and specialized agent definitions,
  autoscaling, image build pipelines, patching, hardening, provenance, and
  retirement/cleanup tooling.
- **Infrastructure automation:** Terraform and legacy configuration used to
  manage the platform. For the Gateway API migration, the local migration skill
  identifies Terraform as the supported path; do not revive a retired path.
- **Gateway API migration:** staged migration from ingress controllers to a
  Gateway API implementation, with isolation, explicit state ownership,
  validation, and rollback boundaries. The available local memory describes a
  development canary; refresh status before planning any action.
- **Jenkins/AWS authentication:** distinguish the credentials-provider use
  case from pipeline access to AWS resources. The recorded guidance prefers
  Streamline IAM service-to-service authentication for pipeline access; do not
  grant broad cross-account access to agents as a shortcut.
- **SonarQube:** instance operations, onboarding/access workflows, scanners,
  integrations, and automation. Check server and scanner requirements against
  current authoritative documentation.
- **Shared tooling and observability:** platform CLI tools, usage insights,
  monitoring, alerting, dashboards, and operational runbooks.
- **Service support and triage:** gather symptoms and logs, identify the owning
  platform boundary, search for prior cases, and distinguish confirmed fix from
  workaround or incomplete report.

The local workspace contains repositories grouped around these areas. Their
names and exact checkout paths are deliberately omitted here because this
repository is public. Use the private workspace index to locate source repos.

## Recorded engineering decisions and lessons

These are useful working rules; re-check current policy before operational use.

1. Use the dedicated Gateway API/Terraform workflow for the current migration
   work. Keep it isolated from existing ingress resources and DNS until the
   approved stage explicitly includes them.
2. Treat plan and inspection as read-only. Treat apply, destroy, DNS, Jenkins,
   image publication, and cluster changes as mutating and approval-gated.
3. Keep Terraform state boundaries explicit. Review the current plan and
   ownership before changing or deleting resources; do not adopt unrelated
   resources just to produce a clean plan.
4. Validate the full user path after a migration: controller reachability,
   agent scheduling, authenticated access, source checkout/webhooks, telemetry,
   and required agent protocols. A successful page load does not establish all
   these paths.
5. For image hardening, separate controller and data-plane runtime contracts.
   Confirm approved sources, provenance, signatures, scanning policy, runtime
   behavior, and publication authority before building or publishing images.
6. A Jenkins agent's role should not be expanded into arbitrary cross-account
   access for unrelated job needs. Use the approved service-to-service identity
   pattern and scope permissions to the job's purpose.
7. Troubleshoot controller-side branch indexing separately from agent-side Git
   checkout. A success in one path does not prove the other works.
8. Treat team chat and meeting summaries as partial evidence. Record what was
   directly observed, what was reported, and what remains unresolved.
9. A workaround is not a verified fix. Confirm the affected user workflow with
   a successful retry and capture the working configuration in an approved
   private record.
10. Route requests to the team that owns the platform boundary. Tenant-owned
    pipeline logic and platform-owned service failures require different
    responders.

## Current snapshot (as reported in local memory, 2026-12-11)

### Gateway API migration and image work

- A development canary and a separate image-hardening scaffold were recorded.
- A browser-level route check and agent execution path had evidence, but several
  integration paths remained unverified, including authenticated access,
  source-control integration, monitoring, and an agent protocol requirement.
- Production image publication remained behind provenance, security-policy,
  repository, and runtime-validation decisions.
- Do not infer that any of these states are still current. Reinspect the private
  repositories, branch status, infrastructure plan, and owner decisions.

### Support and operational learning

- Past support examples covered controller plugins, repository credentials,
  agent capacity/storage, SonarQube onboarding and scanner compatibility, and
  build-image selection.
- Several reports lacked verified resolution. Reopen the private ticket or
  source conversation before using a case as a precedent.
- One investigation distinguished a persistent agent configuration problem
  from controller-side API authentication failure; test both paths independently
  when symptoms overlap.

### Scope triage

- A past case raised a boundary between commercial shared-platform services and
  regulated deployment environments. Requests affecting separately owned
  systems must be directed to their current platform owners.
- Historical guidance about agent labels, package sets, or workload suitability
  is not policy. Confirm the current environment configuration and approval.

### Engagement and output tracking

- Work has included platform migration research, Jenkins and agent support,
  image-hardening analysis, tool documentation, and service-support triage.
- The local working memory contains project-specific branches, issue history,
  exact infrastructure state, and dated evidence. Keep that source private and
  use it to populate this public task log only after review.
- No single organization-wide performance baseline is captured here. Measure
  toil reduction, lead time, reliability, and support volume from approved
  sources before claiming improvement.

## Source-of-truth order

1. Current approved platform configuration, runbook, or owner decision.
2. Current change record, build output, and infrastructure plan.
3. Dated ticket or team record.
4. Private local memory and older project notes.
5. This sanitized public summary.

When sources conflict, state the conflict and date; do not silently merge them.
