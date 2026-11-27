# Templates

Contents: Spec (feature) | Spec (bug) | Standup | Customer report | Git commit + PR | Worked example

Scale templates down for small changes: omit sections that have no real content.

---

## Spec (feature)

```markdown
# [PROJ-123] <Feature title: verb + object>

**Type:** Feature  |  **Priority:** [TBD]  |  **Component:** <service/module>  |  **Labels:** <optional>

## Summary
One or two sentences: what is being built and for whom.

## Background / Problem
Why this is needed. Current behavior and the user or business pain.

## Goals
- ...

## Non-goals (out of scope)
- ...

## User story
As a <role>, I want <capability>, so that <benefit>.

## Functional requirements
1. The system shall ...
2. ...

## Acceptance criteria
- [ ] Given <context>, when <action>, then <observable result>.
- [ ] ...

## Technical notes
- Affected components / APIs / data model (only what the input supports)
- Edge cases and error handling
- Dependencies / feature flags / migrations

## Test plan
- Unit: ...
- Integration / E2E: ...
- Manual checks: ...

## Open questions
- ...
```

## Spec (bug)

```markdown
# [PROJ-123] <Bug title: what breaks, where>

**Type:** Bug  |  **Severity:** [TBD]  |  **Environment:** <prod/staging/version>

## Summary
One sentence: what is wrong and who is affected.

## Steps to reproduce
1. ...
2. ...

## Actual behavior
...

## Expected behavior
...

## Root cause
<Only if known, otherwise [TBD]>

## Proposed fix
...

## Acceptance criteria
- [ ] Steps above no longer reproduce the issue.
- [ ] Regression test added for <case>.
- [ ] No change to <related behavior>.

## Risk / rollback
- Impact area, rollback plan.
```

For AI-agent ready specs, also add at the end: **Files likely involved** (only if named in the input), **Constraints** (coding standards, do-not-touch areas), and **Definition of done** (tests pass, lint passes, docs updated).

---

## Standup

```markdown
**Yesterday**
- Done: <result, not activity> (PROJ-123)

**Today**
- <planned task> (PROJ-123)

**Blockers**
- <blocker + who/what is needed> or "None"
```

Rules: outcomes over activity ("Fixed duplicate order creation" not "Worked on orders"), one line per item, include Jira keys, no more than ~6 lines total.

---

## Customer report

```markdown
**Subject:** <Plain-language title> - <Resolved / Update / New feature>

Hello <Customer / team>,

**What happened / What's new**
<1-3 sentences in plain language, focused on the customer's experience.>

**Impact**
<Who was affected and how, or what they can now do.>

**What we did**
<Plain-language description of the fix or feature. No internal system names.>

**What you need to do**
<Action required, or "No action is needed.">

**Next steps**
<Only dates or commitments that the input provides.>

Thank you for your patience / for your feedback.
<Team name>
```

Tone: calm, direct, accountable without blame. Apologize once, briefly, for incidents; do not over-apologize. Do not include ticket numbers unless the customer uses them.

---

## Git commit + PR

### Branch name
`<type>/<PROJ-123>-<short-kebab-description>` e.g. `fix/SHOP-482-duplicate-order-on-retry`

### Commit message (Conventional Commits)
```
<type>(<scope>): <imperative summary, max 72 chars>

<Body: what changed and why, wrapped at ~72 chars. Explain the reason,
not the diff.>

Refs: PROJ-123
```
Types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `chore`, `ci`, `build`. Breaking change: add `!` after scope and a `BREAKING CHANGE:` footer. Use `Closes: PROJ-123` only if merging should complete the ticket; otherwise `Refs:`.

### PR title
`[PROJ-123] <type>(<scope>): <summary>`

### PR description
```markdown
## Jira
[PROJ-123](https://<your-domain>.atlassian.net/browse/PROJ-123)

## What
Short description of the change.

## Why
Problem or goal. Link to spec if available.

## How
Key implementation points a reviewer should know.

## Testing
- [ ] Unit tests added/updated
- [ ] Manually tested: <steps>
- [ ] Verified in <env>

## Screenshots / logs
<if UI or behavior change>

## Risk & rollback
<impact, feature flag, how to revert>

## Checklist
- [ ] Self-reviewed
- [ ] Docs updated (if needed)
- [ ] No secrets or debug code
```
If the Jira base URL is unknown, write `https://<your-domain>.atlassian.net/browse/PROJ-123` and flag it as `[TBD]`; the bare key alone still links when the Jira-GitHub/GitLab integration is on.

---

## Worked example

**Rough input:** "user cant checkout when cart have 0 quantity item, show error 500. i fix by validate qty > 0 in order api. ticket SHOP-482"

**Polished English:** "Users cannot check out when the cart contains an item with a quantity of 0; the server returns a 500 error. I fixed it by validating that quantity is greater than 0 in the order API."

**Commit:**
```
fix(order-api): reject zero-quantity items at checkout

Checkout returned HTTP 500 when the cart held an item with quantity 0.
Validate quantity > 0 in the order API and return a 400 with a clear
error instead.

Closes: SHOP-482
```

**Standup:**
- Yesterday: Fixed checkout 500 error caused by zero-quantity cart items (SHOP-482), PR ready for review.
- Today: Address review comments, add regression test.
- Blockers: None.

**Customer report (excerpt):** "Some customers saw an error when trying to check out with an invalid item quantity in their cart. This has been fixed. You can now check out normally, and if a quantity is invalid, you'll see a clear message instead of an error. No action is needed."

Note what the example does not do: it does not invent a root cause beyond what was stated, a release date, or an error code name.
