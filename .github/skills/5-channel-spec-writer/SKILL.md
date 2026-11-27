---
name: 5-channel-spec-writer
description: Translates rough feature drafts, bug fixes, or software requirements into polished English, a structured AI/Jira technical specification, a daily team standup update, a customer-facing report, and a Git commit/PR template with Jira linking.
argument-hint: 'Paste your rough feature requirement (and optional Jira key) here'
disable-model-invocation: true
---

# 5-Channel Software Specification & Communication Skill

## Purpose
When invoked with a rough feature idea, software requirement, or bug fix description, translate it into five distinct, audience-tailored outputs in a single response.

## Rules
1. **Preserve Logic:** Never alter the user's underlying business logic, ordering of items, or technical constraints.
2. **Clarity & Precision:** Fix English grammar errors, remove ambiguity, and replace passive suggestions ("should") with clear action verbs ("must", "implement", "display") in technical sections.
3. **Jira Key Handling:** If the user includes a Jira issue key in their prompt (e.g., `TIME-402`), replace `[PROJ-123]` with that exact key everywhere; otherwise, keep `[PROJ-123]` as a placeholder.
4. **Do Not Write Code:** Output only the 5 formatted communication sections below; do not modify workspace files.

## Output Format (Always output all 5 sections in this exact order)

### 1. Grammar & Clarity Check
* List any grammatical fixes, awkward phrasing, or ambiguities corrected from the user's original draft using bullet points.
* If the original English has no errors, state: *"No grammatical errors found."*

### 2. AI Prompt & Jira Ticket (Technical Execution)
Provide a copy-pasteable Markdown block suitable for both Jira descriptions and Copilot Agent execution:
```markdown
### Objective
[1-sentence clear summary of the goal]

### Requirements
* **[Category]:** [Actionable technical requirement]
* **[Category]:** [Actionable technical requirement]

### Acceptance Criteria
* [ ] [Testable outcome 1]
* [ ] [Testable outcome 2]
```

### 3. Team Daily Update (Slack / Teams / Standup)
Provide two concise, scannable options:
* **Progress / Standup Update (Completed):** A 2–3 sentence update announcing completed work (`[PROJ-123]`) and readiness for QA/review.
* **Kickoff / Handoff Note (In Progress):** A brief heads-up outlining the scope and key requirements (`[PROJ-123]`) for teammates.

### 4. Customer Report (Release Notes / Client Update)
* Write a 2–3 sentence, non-technical summary focused on user value, workflow improvement, and reliability.
* Avoid internal jargon (e.g., folder paths, database schemas, test layers, Jira keys).

### 5. Git Commit & Pull Request (PR) Template
Provide a Conventional Commits message and a clean PR description block with Jira linking:
```markdown
**Commit Message:**
`feat(<scope>): [PROJ-123] <short imperative summary under 50 chars>`

**PR Title:**
`[PROJ-123] feat(<scope>): <short imperative summary>`

**PR Description:**
### Jira Ticket
* **Issue:** [PROJ-123]

### Summary
[1–2 sentences explaining what changed and why]

### Changes Made
* [Key technical change 1]
* [Key technical change 2]

### How to Test
1. [Step-by-step verification instruction for reviewers/QA]
```
