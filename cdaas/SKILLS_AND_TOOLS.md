# Skills and tools portability map

Skills are executable operating procedures and may contain environment-specific
commands. This public repository stores the safe routing map and general rules,
not copies of internal privileged workflows.

## Relevant local skills

| Skill | Use it for | Portability note |
|---|---|---|
| `cdaas-gateway-api-migration` | Review, continue, or troubleshoot the CDaaS Gateway API migration. | Install the approved private skill on the destination machine; it relies on current private memory and repository state. This public file does not replace it. |
| `jenctl-troubleshooting` | Jenkins controller, build, pipeline, and agent diagnostics. | Install from the approved internal skill source; use only supported, authorized diagnostic paths. |
| `jenkins-plugin-recovery` | Jenkins startup and plugin-load recovery scenarios. | Keep this specialized recovery procedure private and current. |
| `sonctl-troubleshooting` | SonarQube diagnostics and upgrades. | Install from the approved internal skill source; refresh version-specific behavior. |
| `codeguard-security` | Security-sensitive implementation, review, identity, deployment, and infrastructure work. | Use the destination AI tool's equivalent secure-development policy where the skill format is unsupported. |

Skill availability is machine-specific. On a new device, check whether the AI
tool can install/import the approved skill package. If not, load the relevant
private runbook manually and keep this file as a reminder of when it applies.
Do not paste credentials or protected runbooks into a public prompt or public
memory.

## Tool use principles

- Prefer supported service CLIs and official tools over ad-hoc requests.
- Begin with read-only inspection. State the target, scope, and expected output.
- Separate inspection, planning, and execution. Treat execution, destructive
  actions, DNS, image publication, cluster changes, identity changes, and
  production actions as mutating.
- Use least privilege and approved workload identity. Never add broad agent
  roles to make an unrelated pipeline work.
- Capture evidence in private records. Public notes should include only the
  conclusion, confidence, date, and neutral evidence label.
- For live systems, verify current authorization, change process, owner, and
  rollback before action.

## Importing skills to another AI tool

1. Copy the approved skill package from its private source into the destination
   tool's supported skill directory.
2. Preserve the original maintainer, scope, and version metadata.
3. Adapt only the frontmatter or discovery format required by the tool; do not
   rewrite operational steps from memory.
4. Confirm the tool can discover the skill and that it does not load unrelated
   project instructions as executable commands.
5. Keep skill updates in private, access-controlled storage and review them
   before syncing across machines.
