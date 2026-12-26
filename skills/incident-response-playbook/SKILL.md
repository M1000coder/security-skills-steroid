---
name: incident-response-playbook
description: "Writes a step-by-step incident response playbook for a specific scenario with roles and comms. Use before an incident, when the team would otherwise improvise under pressure."
---

# Incident Response Playbook Builder

Give responders a rehearsed sequence for containment, eradication, recovery and communication.

## Inputs to gather first
- Scenario: ransomware, credential leak, data breach, outage with security cause
- Systems, owners and escalation contacts
- Regulatory or contractual notification duties and deadlines

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Define detection signals and severity levels that trigger the playbook
2. Assign roles: incident lead, technical lead, communications, legal liaison
3. Write containment steps that preserve evidence before wiping or rebooting
4. Sequence eradication and recovery with verification checks at each stage
5. Draft internal, customer and regulator notification templates with approval owners
6. Add a tabletop exercise script to rehearse the playbook in under an hour

## Output format
Playbook document with checklists, contact tree, message templates and a tabletop exercise.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never instruct responders to delete evidence or pay a ransom without legal involvement
- Notification deadlines must reflect actual obligations, not invented ones
- Keep credentials and personal phone numbers out of the shared playbook copy
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Build a playbook for a leaked production database credential discovered in a public repository.
