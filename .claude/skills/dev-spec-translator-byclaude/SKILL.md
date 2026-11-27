---
name: dev-spec-translator-byclaude
description: Turn rough feature ideas, bug notes, or messy software requirements (in any English level, or mixed with another language) into polished English plus a full delivery pack - a structured Jira/AI-ready technical specification, a daily standup update, a customer-facing report, and a Git commit message and PR description linked to Jira. Use this skill whenever the user pastes a rough draft, ticket idea, bug description, requirement, "what I did today" notes, or says things like "polish this", "write a spec", "make a Jira ticket", "write my standup", "customer update", "release note", "commit message", "PR description", or "explain this feature/bug in good English" - even if they only ask for one of these outputs.
---

# Dev Spec Translator

Takes one rough input (a feature draft, a bug fix, a requirement, a pile of notes) and produces a consistent set of professional deliverables from a single source of truth. The value is consistency: the spec, standup, customer report, and PR must all say the same thing, at different levels of detail for different audiences.

## The five outputs

| # | Output | Audience | Template |
|---|--------|----------|----------|
| 1 | Polished English | Anyone | inline (below) |
| 2 | Technical spec (Jira / AI-agent ready) | Engineers, QA, AI coding agents | `references/templates.md` -> Spec |
| 3 | Daily standup update | Team, manager | `references/templates.md` -> Standup |
| 4 | Customer-facing report | Customers, non-technical stakeholders | `references/templates.md` -> Customer report |
| 5 | Git commit + PR template with Jira link | Reviewers | `references/templates.md` -> Git/PR |

Read `references/templates.md` before writing outputs 2-5; it holds the exact structures.

## Workflow

### Step 1: Extract the facts (silently)
From the rough input, pull out: what (feature/bug/requirement), why (user or business value), who is affected, current vs. expected behavior (for bugs), constraints, status (planned / in progress / done), and any identifiers (Jira key like `PROJ-123`, branch, service names).

Keep a mental split between **stated facts** and **gaps**. Never silently fill a gap with an invented detail (numbers, dates, root causes, library names, API endpoints). Invented specifics in a spec become wrong tickets; in a customer report they become broken promises.

### Step 2: Decide what to produce
- Default: produce all five outputs.
- If the user asks for specific ones ("just the standup and PR"), produce only those.
- If the input is only a rough sentence, still produce the outputs, but keep the gaps visible (see Step 4) instead of padding.

### Step 3: Write each output for its audience
- **Polished English**: fix grammar and word choice, keep the user's meaning, use plain professional English (short sentences, active voice, common words). Do not make it sound grand or add claims. Show it first, since the other outputs build on it.
- **Spec**: precise and testable. Acceptance criteria use Given/When/Then or checkable bullets. Prefer concrete wording ("returns HTTP 400 with error code `INVALID_QTY`") only when the input supports it; otherwise mark it as an assumption.
- **Standup**: Yesterday / Today / Blockers. Past tense for done work, present or future for plans. Max ~6 lines, mention the Jira key.
- **Customer report**: no jargon, no internal system names, no blame. Lead with the customer impact and the outcome. Do not promise dates unless the user gave one.
- **Git/PR**: Conventional Commits (`type(scope): summary`), imperative mood, subject <= 72 chars, Jira key in the footer and PR title so Jira auto-links.

### Step 4: Surface gaps and assumptions
End with a short **Assumptions & open questions** section listing anything you had to guess or that the user should confirm (missing Jira key, unclear acceptance criteria, unknown root cause, unspecified environment). Mark guessed items in the outputs with `[ASSUMPTION]` and missing required items with `[TBD]`. Keep this section to the items that actually matter, maximum ~5.

### Step 5: Jira key handling
- If the user gives a key (e.g. `SHOP-482`), use it everywhere: spec title, standup, commit footer, PR title/body, branch name suggestion.
- If not, use the placeholder `PROJ-XXX` and flag it once in open questions. Do not invent a key number.

## Rules of thumb
- Preserve the user's intent over elegance. If two readings are possible, pick the safer one and flag it.
- Same facts, same terminology across all outputs (one name for the feature, one description of the bug).
- Status honesty: do not say something is "fixed" or "released" unless the input says so. Use "in progress" or "ready for review" accordingly.
- Bug fixes: separate **symptom**, **root cause** (only if known, otherwise `[TBD]`), and **fix**.
- Security-sensitive details (secrets, internal hostnames, customer data) stay out of the customer report and out of commit messages. If the input contains them, leave them out and mention that you did.
- If the input is in another language or mixed language (e.g. Vietnamese + English), translate the meaning faithfully into English first; keep proper nouns and code identifiers unchanged.

## Optional: language notes
If the user says they are practicing English or asks "what did you change?", add a brief **Language notes** section after the outputs: 3-5 of the most useful corrections (original -> improved, with a few words on why) and any reusable phrase worth remembering. Skip it otherwise.

## Output format
Use clear headers for each deliverable so the user can copy one at a time. Put commit messages and PR text in code blocks for easy copying. Order: Polished English -> Spec -> Standup -> Customer report -> Git/PR -> Assumptions & open questions (-> Language notes if requested).

Keep each deliverable as short as its purpose allows. A one-line bug fix should not produce a two-page spec; scale the spec down (skip empty sections rather than filling them with "N/A" boilerplate).
