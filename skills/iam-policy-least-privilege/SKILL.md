---
name: iam-policy-least-privilege
description: "Turns broad cloud IAM policies into scoped least-privilege versions based on actual usage. Use when a role has wildcard actions or a service account can do far more than its job."
---

# IAM Least-Privilege Policy Builder

Grant exactly the actions and resources a workload needs, and prove nothing else is required.

## Inputs to gather first
- Current IAM policy documents and the principal they attach to
- Access logs or a description of what the workload actually does
- Cloud provider and account structure: dev, staging, production

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Inventory granted actions and flag wildcards, admin equivalents and privilege-escalation paths
2. Compare granted permissions against actions observed in access logs
3. Scope resources to specific ARNs, buckets, prefixes or tags instead of asterisks
4. Add conditions such as source network, MFA, or resource tags where supported
5. Split human, CI and runtime roles so no single principal holds deploy plus data access
6. Provide a test plan: policy simulation cases that must pass and must be denied

## Output format
Scoped policy JSON, removed-permissions summary, and allow/deny test cases.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never leave iam:PassRole or policy-editing rights in a runtime role
- Do not break production silently; stage removals with a rollback policy ready
- Wildcard resource scope needs explicit written justification per action
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Reduce a Lambda role with s3:* on all buckets to read-only access on one prefix of one bucket.
