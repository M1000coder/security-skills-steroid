---
name: secrets-scanner-remediator
description: "Finds leaked credentials in a repo and history, then plans rotation and removal. Use when a key may have been committed or before making a repository public."
---

# Secrets Scanner and Remediator

Remove exposed secrets and make the leaked values useless, not just hidden.

## Inputs to gather first
- Repository path and whether full git history is in scope
- Types of secrets used: cloud keys, tokens, passwords, certificates
- Who owns each credential and how rotation is performed

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Scan working tree and git history with pattern and entropy checks, listing file and commit
2. Classify each finding as live credential, test fixture, or false positive with reasoning
3. Prioritize rotation by blast radius: production cloud keys before sandbox tokens
4. Write a rotation checklist per secret including dependent services to update
5. Prepare history-rewrite instructions and warn about force-push coordination
6. Add pre-commit and CI scanning config plus a .gitignore and example env file

## Output format
Findings table with locations, rotation checklist, history cleanup plan, and prevention config.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never print a full secret value in the report; show a masked prefix only
- Deleting a commit is not remediation; rotation comes first, always
- Do not test a leaked credential against a live service to check if it works
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Audit a repo about to go open source where an AWS key was committed two years ago and later removed.
