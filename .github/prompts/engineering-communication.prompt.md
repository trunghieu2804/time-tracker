---
agent: ask
description: Turn rough engineering notes into polished English, a Jira technical specification, a standup update, a customer report, and Jira-linked Git commit/PR drafts.
---

Use the `engineering-communication` Agent Skill if it is available.

Convert the following rough engineering input into the requested deliverables. If the user does not specify a subset, generate all five:
1. Polished English requirement.
2. Structured Jira / AI technical specification.
3. Daily team standup update.
4. Customer-facing report.
5. Git commit message and pull request template with Jira linking.

Rules:
- Preserve intent and technical identifiers.
- Never invent Jira keys, root causes, owners, test results, deployment status, or implementation details.
- Mark unknown information as `[TBD]` and assumptions as `Assumption` or `Proposed`.
- Keep all deliverables consistent.
- Draft only; do not create tickets, commits, branches, or pull requests unless explicitly requested and an authorized tool is available.
- Follow repository-specific instructions and templates when present.

Rough input:
${input:engineeringNotes:Paste a feature draft, bug report, requirement, or engineering notes here}

Jira key (optional):
${input:jiraKey:Leave blank if unknown}

Jira base URL (optional):
${input:jiraBaseUrl:Leave blank if unknown}

Requested output (default: all):
${input:output:all}
