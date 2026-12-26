---
name: api-auth-auditor
description: "Audits API authentication and authorization for broken access control and token flaws. Use when an API exposes user data or admin actions to multiple roles."
---

# API Authentication Auditor

Prove that every endpoint checks who you are and what you may touch.

## Inputs to gather first
- API routes or OpenAPI specification
- Authentication mechanism: sessions, JWT, API keys, OAuth
- Roles and the resources each role should access

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Inventory endpoints and mark which require authentication and which are public by design
2. Test object-level authorization: can user A read or modify user B resources by changing an ID
3. Inspect token handling: expiry, signature algorithm, storage, revocation and refresh rotation
4. Check rate limiting and lockout on login, reset and one-time-code endpoints
5. Verify error responses do not leak account existence or internal details
6. Produce a test matrix of role, endpoint and expected allow or deny result

## Output format
Authorization matrix, findings with reproduction steps, and fixes per endpoint.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Test only with accounts and data you own or are authorized to use
- Never accept client-supplied role or user ID as proof of authorization
- Do not log tokens, passwords or full authorization headers while auditing
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Audit a REST API where changing the invoice ID in the URL might expose another customer billing records.
