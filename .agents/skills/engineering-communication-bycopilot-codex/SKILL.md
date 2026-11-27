---
name: engineering-communication-bycopilot-codex
description: Convert rough feature drafts, bug reports, software requirements, and engineering notes into polished English, Jira-ready technical specifications, daily standup updates, customer-facing reports, and Jira-linked Git commit and pull request drafts. Use when asked to refine requirements, create Jira tickets, write engineering updates, explain bug fixes to customers, or prepare commit/PR text.
argument-hint: "Paste rough engineering notes and optionally include a Jira key, target audience, and requested output"
---

# Engineering Communication

## Purpose

Turn incomplete engineering input into precise, polished, audience-specific communication that preserves the original facts and technical intent.

## Rules

1. Preserve requirements, business logic, constraints, priorities, and sequencing.
2. Do not invent missing requirements, Jira keys, repository names, links, dates, owners, environments, delivery status, or test results.
3. Do not claim a fix is complete or verified unless implementation and verification evidence is available.
4. Use direct verbs in technical content: "must", "must not", "implement", "validate", "return", and "display".
5. Keep assumptions explicit. Mark missing information as an open question rather than silently filling it.
6. Keep audiences separated. Never include Jira identifiers, internal paths, database details, test layers, or implementation jargon in customer-facing copy unless the user explicitly requests it.
7. Do not create Jira issues, GitHub pull requests, commits, branches, or workspace changes unless the user explicitly asks for execution.

## Workflow

### 1. Refine the input

Review the source for:

- objective and scope,
- affected actors and workflows,
- expected behavior and edge cases,
- inputs, outputs, errors, permissions, and boundaries,
- technical and non-functional constraints,
- dependencies and integrations,
- known risks or open questions.

Correct grammar and ambiguity without changing meaning. Consolidate duplicates and preserve the user's priority and sequence.

### 2. Produce a technical specification

Use this structure when a specification or Jira ticket is requested:

```markdown
### Objective
[One-sentence summary of the goal.]

### Requirements
- **[Category]:** [Actionable requirement.]
- **[Category]:** [Actionable requirement.]

### Acceptance Criteria
- [ ] [Specific, observable, testable outcome.]
- [ ] [Specific, observable, testable outcome.]

### Assumptions and Open Questions
- **Assumption:** [Only when required; explain it explicitly.]
- **Open question:** [Missing information needed before implementation.]
```

Make acceptance criteria independently verifiable. Include relevant success paths, failure paths, permissions, performance requirements, and regression coverage.

### 3. Create delivery communication

Adapt the output to the requested audience and format.

**Jira title**

```text
<Jira key if supplied or [PROJ-123]>: <Concise imperative title>
```

**Daily standup update**

Use concise past, present, or next-action language:

```text
Yesterday: [Completed work, only if evidence exists.]
Today: [Work planned or in progress.]
Blockers: [Blockers or "None."]
```

**Customer-facing report**

Write neutral, 2-4 sentence text focused on user value and workflow impact. Avoid internal implementation details, Jira keys, unverified release dates, and unsupported completion claims.

**Commit and pull request**

```markdown
**Commit Message:**
`<type>(<scope>): [PROJ-123] <short imperative summary>`

**PR Title:**
`[PROJ-123] <type>(<scope>): <short imperative summary>`

**PR Description:**
### Jira Ticket
- **Issue:** [PROJ-123]

### Summary
[1-2 sentences explaining what changed and why.]

### Changes Made
- [Key change.]
- [Key change.]

### How to Test
1. [Step-by-step verification instruction.]
2. [Step-by-step verification instruction.]
```

Use the supplied Jira key in commit and PR drafts. If no key is supplied, use `[PROJ-123]` only as an obvious placeholder.

## Output

Unless the user asks for a specific format, organize the response by only the sections needed:

1. Grammar and Clarity
2. Technical Specification
3. Jira Ticket
4. Daily Standup
5. Customer-Facing Report
6. Commit and Pull Request

For "Grammar and Clarity," summarize corrections or state:

```text
No grammatical or clarity corrections were needed.
```

## Conditional execution

If the user asks to implement the requirement:

1. Preserve the technical specification and acceptance criteria.
2. Inspect the relevant code and tests.
3. Implement the smallest complete change consistent with repository conventions.
4. Run the smallest relevant tests, then the repository-required full suite.
5. Summarize verified evidence without overstating results.

If the user asks to create or update a Jira issue or GitHub pull request, use the appropriate connected integration and return the exact returned identifier or link. If no connected integration is available, provide copy-paste-ready drafts and state that no external resource was created.
