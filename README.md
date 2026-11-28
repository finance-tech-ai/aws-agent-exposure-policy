# EvidenceBound — Read-Only AWS Agent-Exposure Scan Policy

The pinned, strictly read-only AWS IAM policy for the **[EvidenceBound Free AWS Agent-Exposure Scan](https://www.evidencebound.io/scan)**.

Before deploying AI agents (including AWS Bedrock AgentCore, MCP agents, or CI/automation workflows) into production, security and risk leaders need one baseline number: **how many non-human identities in your AWS account can change production today without a human approval?**

## What This Policy Allows (Read-Only Only)

Every action in [`gak-exposure-scan-policy.json`](./gak-exposure-scan-policy.json) is a `List`, `Get`, `Simulate`, or `Lookup` call. Nothing in this policy can create, modify, or delete any AWS resource.

| Statement | Permissions | Purpose |
|---|---|---|
| `ListRolesAndUsers` | `iam:ListRoles`, `iam:ListUsers` | Inventory IAM roles and users |
| `ReadRoles` | `iam:GetRole` | Read role trust policies (who/what can assume each role) |
| `SimulateRolesAndUsers` | `iam:SimulatePrincipalPolicy` | Check which identities can call production-mutating actions |
| `ReadUserKeysAndConsoleAccess` | `iam:ListAccessKeys`, `iam:GetAccessKeyLastUsed`, `iam:GetLoginProfile` | Flag old/unused keys and standing console access |
| `DiscoverEcsServicesAndProductionTags` | `ecs:ListClusters`, `ecs:ListServices`, `ecs:ListTagsForResource` | Focus the scan on services tagged as production |
| `LookupRecentCallers` | `cloudtrail:LookupEvents` | Optionally separate active production callers from unused paths |

Replace `<ACCOUNT_ID>` with your 12-digit AWS account ID when attaching this policy to a read-only audit role.

## Zero Data Custody

- Runs inside **your own AWS account**—no agent installed, no write permissions, no credentials shared with EvidenceBound.
- Output stays on your machine. If you want a walkthrough, the scanner also supports a **hash-only summary** containing only counts and categories (no account IDs, ARNs, role names, or policy text).

## Start With EvidenceBound (`evidencebound.io`)

- **Free AWS Agent-Exposure Scan:** https://www.evidencebound.io/scan
- **Sponsored Staging AI Red-Team Mini-Scan** *(staging only, one host, countersigned 1-page authorization first)*: https://www.evidencebound.io/red/staging
- **Verify a Sample Signed Receipt Offline (`Ed25519`):** https://www.evidencebound.io/verify
- **Interactive Synthetic Approval Demo:** https://www.evidencebound.io/demo

## Executive Guides for CISOs, CAIOs & Security Teams

- [How CISOs govern AWS Bedrock AgentCore in production](https://www.evidencebound.io/guides/aws-bedrock-agentcore-governance)
- [MCP agent security: governing risky tool calls without blocking developers](https://www.evidencebound.io/guides/mcp-agent-security-for-cisos)
- [How to find which non-human and AI agent identities can change production in AWS](https://www.evidencebound.io/guides/non-human-identity-exposure-aws)
- [AI red-teaming on staging apps: safe rules of engagement](https://www.evidencebound.io/guides/ai-agent-red-teaming-staging)
- [AI agent governance vs. LLM firewalls](https://www.evidencebound.io/guides/ai-agent-governance-vs-llm-firewalls)
- [Preparing AI agent change-management evidence for SOC 2, DORA and Five Eyes guidance](https://www.evidencebound.io/guides/ai-agent-evidence-soc2-dora-five-eyes)

---

**EvidenceBound** — *What isn't approved doesn't run.*
Official website: https://www.evidencebound.io (Trade AI Edge Group, New York, NY)
