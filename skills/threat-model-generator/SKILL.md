---
name: threat-model-generator
description: "Builds a STRIDE threat model from an architecture description with concrete mitigations. Use at design time, before building a feature that handles money, identity or personal data."
---

# Threat Model Generator

Find the expensive security mistakes while they are still cheap to fix on paper.

## Inputs to gather first
- Architecture description, diagram or component list
- Data types handled and trust boundaries crossed
- Attacker profiles that matter: outsider, malicious user, insider

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Draw data flows between actors, processes, stores and external services
2. Mark every trust boundary crossing and what authentication applies there
3. Apply STRIDE per element and write threats as concrete attacker stories
4. Score each threat by impact and likelihood with stated assumptions
5. Map existing controls and name the gaps that need new mitigations
6. Convert top threats into acceptance criteria and security test cases

## Output format
Threat model document with data-flow diagram, ranked threats, mitigations and test cases.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Model the system as built, not as intended; verify assumptions against code or config
- Do not list generic threats without a specific asset and attacker path
- Keep personal data flows explicit; privacy harm is a threat category, not an afterthought
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Threat-model a password-reset flow using email links, checking token expiry, enumeration and session invalidation.
