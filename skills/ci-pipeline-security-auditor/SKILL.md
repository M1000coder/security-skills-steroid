---
name: ci-pipeline-security-auditor
description: "Audits CI workflows for injection, unpinned actions and over-privileged tokens. Use when pull requests from forks run automation or a pipeline holds deploy credentials."
---

# CI Pipeline Security Auditor

Close the supply-chain holes that turn a pull request into production access.

## Inputs to gather first
- Workflow files such as GitHub Actions YAML
- Which jobs hold secrets or deploy permissions
- Whether fork pull requests trigger any workflow

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Map each job's token permissions and reduce them to least privilege per job
2. Flag unpinned third-party actions and pin them to full commit SHAs
3. Search for script injection via untrusted context values in run steps
4. Check pull_request_target usage and whether it checks out untrusted code with secrets
5. Verify artifact and cache handling cannot poison later privileged jobs
6. Add dependency review, secret scanning and signed provenance steps where missing

## Output format
Findings ranked by exploitability, patched workflow files, and a permissions matrix.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never run untrusted fork code in a job that can read production secrets
- Treat workflow titles, branch names and issue text as attacker-controlled input
- Do not weaken branch protection to make a pipeline pass
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Audit workflows where a pull_request_target job checks out fork code and runs npm install with deploy keys present.
