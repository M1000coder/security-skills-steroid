# Security Skills Steroid

![Security Skills Steroid](assets/hero.svg)

**Find the holes before attackers do: ten defensive skills for audits, secrets, dependencies and incident readiness.**

Ten original, ready-to-install skills. Each one is a focused procedure with inputs, steps, an output format and guardrails — not a vague persona prompt. Works in Claude Code as `/skill-name`, and each `skills/<name>/` folder can be uploaded to Claude.ai where custom skills are supported.

## Try it in 30 seconds

```bash
git clone https://github.com/M1000coder/security-skills-steroid.git
cd security-skills-steroid
./install.sh          # copies the 10 skills to ~/.claude/skills
```

Then in Claude Code type e.g. `/secrets-scanner-remediator` — or just describe the task and let the skill description trigger it.

Project-only install instead: copy `skills/*` into your project's `.claude/skills/`.

## The 10 skills

| Command | Skill | What it does |
|---|---|---|
| `/secrets-scanner-remediator` | Secrets Scanner and Remediator | Finds leaked credentials in a repo and history, then plans rotation and removal. Use when a key may have been committed or before making a repository public. |
| `/docker-hardening-checker` | Docker Hardening Checker | Reviews Dockerfiles and compose files for root users, bloated images and exposed ports. Use before shipping a container image to production or a public registry. |
| `/ci-pipeline-security-auditor` | CI Pipeline Security Auditor | Audits CI workflows for injection, unpinned actions and over-privileged tokens. Use when pull requests from forks run automation or a pipeline holds deploy credentials. |
| `/dependency-vulnerability-triager` | Dependency Vulnerability Triager | Triages dependency CVEs by reachability and exploitability instead of raw severity scores. Use when an audit report lists hundreds of findings and the team needs an order of work. |
| `/iam-policy-least-privilege` | IAM Least-Privilege Policy Builder | Turns broad cloud IAM policies into scoped least-privilege versions based on actual usage. Use when a role has wildcard actions or a service account can do far more than its job. |
| `/threat-model-generator` | Threat Model Generator | Builds a STRIDE threat model from an architecture description with concrete mitigations. Use at design time, before building a feature that handles money, identity or personal data. |
| `/log-forensics-investigator` | Log Forensics Investigator | Reconstructs an incident timeline from application, auth and infrastructure logs. Use when something suspicious happened and the team needs facts before conclusions. |
| `/terraform-security-reviewer` | Terraform Security Reviewer | Reviews Terraform for public exposure, unencrypted storage and missing logging. Use before applying infrastructure changes to a production cloud account. |
| `/api-auth-auditor` | API Authentication Auditor | Audits API authentication and authorization for broken access control and token flaws. Use when an API exposes user data or admin actions to multiple roles. |
| `/incident-response-playbook` | Incident Response Playbook Builder | Writes a step-by-step incident response playbook for a specific scenario with roles and comms. Use before an incident, when the team would otherwise improvise under pressure. |

## Also inside

- `.claude/agents/security-specialist.md` — a subagent that routes work to these 10 skills.
- `.claude/commands/security.md` — a `/security` command that picks the right skill for your task.
- `.claude-plugin/plugin.json` — plugin manifest for Claude Code plugin installs.
- `index.html` — offline catalog page listing every skill with copy-ready install commands.
- `tests/test.js` — validation suite (frontmatter rules, uniqueness, structure). Run `node tests/test.js`.

## Honest limits

Skills are instructions, not new model abilities or tools. They cannot browse, run code or access accounts unless your Claude setup already can. Quality still depends on the inputs you give; each skill says what it needs and refuses to invent the rest.

Free to use, modify and share. No account, no tracking, no uploads.
