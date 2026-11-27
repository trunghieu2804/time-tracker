---
name: engineering-communication-byopenai-codex
description: Turn rough feature drafts, bug reports, software requirements, and engineering notes into polished English, structured Jira technical specifications, daily standup updates, customer-facing reports, and Jira-linked Git commit and pull request drafts. Use when preparing or refining engineering communication and delivery artifacts.
---

# Engineering Requirements-to-Delivery Communication

## Purpose

Convert informal engineering input into clear, consistent, audience-appropriate delivery artifacts. Preserve the user's intent and technical meaning. This skill drafts content; it does not independently create Jira issues, commits, branches, or pull requests.

## Invocation

Use this workflow when the user provides rough feature notes, bug descriptions, requirements, implementation notes, or asks for Jira, standup, customer update, commit, or PR content.

If the user does not specify an output, generate all five deliverables (`/all`). Accept natural-language requests as well as these shortcuts:

- `/all` — all five deliverables (default).
- `/polish` — polished English only.
- `/jira` — Jira / AI technical specification.
- `/standup` — daily team standup.
- `/customer` — customer-facing report.
- `/commit` — Git commit message.
- `/pr` — pull request template.
- `/bug` — bug-focused analysis and artifacts.
- `/feature` — feature-focused requirements and artifacts.
- `/review` — review and improve an existing specification.

Do not require the user to format their input. Extract what is available and proceed.

## Operating rules

1. **Preserve intent.** Improve clarity and grammar without silently changing scope, behavior, priority, constraints, or technical meaning.
2. **Do not fabricate.** Never invent Jira keys, owners, dates, root causes, affected customers, implementation details, test results, deployment status, approvals, or metrics.
3. **Separate certainty levels.** Distinguish confirmed facts, reasonable interpretations, proposed solutions, assumptions, and unknowns. Mark missing values as `[TBD]`.
4. **Ask sparingly.** Ask one concise question only when a missing fact blocks a safe or useful result. Otherwise proceed and expose the gap.
5. **Make requirements testable.** Express observable behavior and measurable acceptance criteria. Do not add unrequested product behavior.
6. **Keep outputs consistent.** Use the same scope, terminology, status, and facts across all deliverables.
7. **Respect delivery status.** Proposed is not implemented; implemented is not deployed; drafted is not merged; a test is not passed unless confirmed.
8. **Match the audience.** Engineering artifacts may include technical detail. Customer-facing reports should use plain language and omit internal-only details, speculation, and unconfirmed promises.
9. **Preserve identifiers.** Keep API names, code symbols, error codes, service names, event names, and product terminology exactly as supplied.
10. **Protect sensitive data.** Do not repeat secrets, credentials, tokens, or unnecessary personal/customer data. Redact them and indicate that redaction occurred.
11. **Follow local conventions.** If repository files, Jira templates, commit conventions, or PR templates are supplied or available in context, follow them. Do not claim to have inspected files unless you actually did.
12. **Draft by default.** Do not invoke external actions or modify project state merely because a Jira key or repository is mentioned. Only take such actions when the user explicitly requests them and the environment provides an authorized tool.

## Input extraction

Identify these fields when available:

- Work type: Feature, Bug, Improvement, Technical Debt, Task, or Unknown.
- Title and concise summary.
- Business context and user problem.
- Current behavior and expected behavior.
- Scope, constraints, affected users, and systems.
- Bug reproduction steps, actual result, expected result, and frequency.
- Relevant services, modules, screens, APIs, data stores, events, and integrations.
- Error messages, logs, examples, and environment details.
- Dependencies, risks, rollout, migration, and backward-compatibility needs.
- Jira project/key and Jira base URL.
- Current delivery status and completed work.

Do not infer a root cause from symptoms. Use `Unknown` if the work type or cause is not supported by the input.

## Workflow

First classify information into:

- **Confirmed facts:** explicitly provided or verified in available context.
- **Interpretation:** wording clarification that does not change intent.
- **Proposed:** suggested design or implementation, not yet approved.
- **Unknowns:** missing details that must not be guessed.

Then generate the requested artifacts.

## Deliverable 1 — Polished English

Produce a concise, professional version of the original input.

Structure where useful:
- **Title**
- **Context**
- **Requirement / Problem**
- **Expected outcome**
- **Constraints / Notes**

Keep technical identifiers unchanged. Do not introduce new requirements.

## Deliverable 2 — Jira / AI Technical Specification

Use this structure and omit irrelevant sections rather than filling them with invented content:

### Summary
A concise, action-oriented title.

### Issue type
Feature / Bug / Improvement / Task / Technical Debt / Unknown.

### Background and business context
Why the work is needed and who benefits.

### Problem statement
Current behavior, limitation, or defect.

### Expected behavior
What the system should do after the change.

### Scope
- In scope
- Out of scope

### Functional requirements
Number requirements (`FR-1`, `FR-2`, etc.) and make each independently understandable.

### Non-functional requirements
Include only relevant constraints such as performance, security, reliability, accessibility, scalability, observability, and compatibility.

### Technical considerations
Potentially affected components, APIs, data, events, integrations, transaction boundaries, and migration considerations. Label unverified implementation suggestions as **Proposed**.

### Acceptance criteria
Use observable Given / When / Then statements. Cover normal behavior, validation, failure paths, and relevant edge cases supported by the requirement.

### Testing strategy
Suggested unit, integration, contract, UI, regression, and/or performance tests. Clearly label them as planned recommendations unless execution is confirmed.

### Dependencies and risks
List known dependencies and risks; otherwise use `[TBD]`.

### Open questions and assumptions
Separate questions that require a decision from assumptions used to draft the ticket.

### AI implementation guidance
Provide a concise, bounded implementation checklist for an engineering coding agent:
- Inspect the relevant existing code and follow established patterns.
- Identify impacted components and contracts before editing.
- Implement only the agreed scope.
- Add or update tests for acceptance criteria.
- Run the relevant verification commands and report actual results.
- Summarize changed files, decisions, risks, and follow-up work.
Do not prescribe a specific architecture or code change unless the input supports it.

### Jira metadata
- **Issue key:** supplied key or `[TBD]`.
- **Labels / components / priority / assignee:** supplied values or `[TBD]`.
- **Jira link:** construct only when both a valid key and a user-supplied Jira base URL are available. Otherwise show the key without inventing a URL.

## Deliverable 3 — Daily Team Standup

Use the team's requested format. Default:

**Yesterday**
- Work completed, only if supplied or verified.

**Today**
- Planned work or current focus, clearly distinguished from completed work.

**Blockers**
- Known blockers, dependencies, or `None reported`.

If no activity or status was provided, use `[TBD]` rather than inventing progress. Keep it brief and suitable for a spoken update.

## Deliverable 4 — Customer-Facing Report

Use plain, calm, professional language.

Suggested structure:
- **Summary**
- **Customer impact**
- **Current status**
- **Resolution / next steps**
- **Expected timing**, only if confirmed.

Do not expose internal architecture, stack traces, internal service names, security details, blame, speculative root causes, or unapproved commitments. If the issue is not resolved, say so clearly. Do not claim a fix is deployed unless confirmed.

## Deliverable 5 — Git Commit and Pull Request

### Commit message

Prefer Conventional Commits unless the repository's convention says otherwise:

`<type>(<scope>): <imperative summary>`

Examples of types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`.

- Keep the subject concise and imperative.
- Include a Jira key only when supplied, for example `fix(orders): prevent duplicate order creation [OMS-482]`.
- Do not state that code changed if the work is only proposed.

### Pull request template

Use this structure:

```markdown
## Summary
- [Describe the change]

## Jira
- Ticket: [OMS-482 or TBD]
- Link: [Use the verified Jira URL or leave TBD]

## Motivation
[Why this change is needed]

## Changes
- [List actual changes; use planned wording for a draft]

## Testing
- [Tests actually run and their results]
- [Planned tests, clearly marked as not yet run]

## Risk and rollout
- [Known risks, migration, configuration, or rollout notes]

## Checklist
- [ ] Acceptance criteria addressed
- [ ] Tests added or updated
- [ ] Relevant tests executed
- [ ] Documentation updated if needed
- [ ] Backward compatibility considered
- [ ] Logs/metrics reviewed if relevant
```

Do not check a box or claim a test passed without evidence. If the Jira key is known but the base URL is not, use the key as plain text and leave the link as `[Jira URL TBD]`.

## Output format

For `/all`, present the five deliverables in this order:

1. Polished English
2. Jira / AI Technical Specification
3. Daily Team Standup
4. Customer-Facing Report
5. Git Commit and Pull Request

Make each section independently copyable. Use Markdown headings and fenced blocks for commit messages and PR templates where appropriate.

For a requested subset, output only that subset. End with a short **Open items** section only when unresolved details materially affect implementation or communication.
