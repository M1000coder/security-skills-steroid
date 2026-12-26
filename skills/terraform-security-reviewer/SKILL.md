---
name: terraform-security-reviewer
description: "Reviews Terraform for public exposure, unencrypted storage and missing logging. Use before applying infrastructure changes to a production cloud account."
---

# Terraform Security Reviewer

Catch the one-line change that makes a bucket, database or port public.

## Inputs to gather first
- Terraform files or a plan output
- Cloud provider, environments and data sensitivity
- Existing policy rules such as tagging or region restrictions

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Scan for public ingress, public buckets and databases reachable from the internet
2. Verify encryption at rest and in transit, including key management choices
3. Check logging and monitoring: flow logs, audit trails, alerting on config change
4. Flag hardcoded credentials, state files containing secrets, and overly broad security groups
5. Review IAM roles created by the code for wildcard and escalation risks
6. Suggest policy-as-code rules to prevent each finding class from returning

## Output format
Findings with file and line references, corrected Terraform snippets, and preventive policy rules.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never approve 0.0.0.0/0 ingress without a named business justification
- Treat Terraform state as secret material; it often contains plaintext credentials
- Do not suggest disabling logging or encryption to resolve an apply error
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Review a plan that adds an S3 bucket, an RDS instance and a security group before production apply.
