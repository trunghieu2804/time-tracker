---
name: spec-writer
description: Translates rough feature drafts into polished English specs, creates a Jira ticket via MCP, implements the feature, and opens a GitHub PR with Jira Smart Commits. Use when the user asks to spec, ticket, and ship a feature or bug fix.
argument-hint: 'Paste your rough feature requirement (and optional Project Key, e.g., PROJ)'
---

# Autonomous Spec-to-PR Workflow Skill

## Purpose
When the user provides a rough feature idea or bug fix description, translate it into clear English, create the tracking ticket in Jira, implement the changes (if requested), and open a linked Pull Request in GitHub.

## Execution Workflow (Follow Strictly in Order)

### Step 1: Refine & Validate the Specification
1. Fix any English grammar errors, remove ambiguity, and replace passive suggestions ("should") with strict action verbs ("must", "implement", "display").
2. Preserve all underlying business logic, ordering of items, and technical constraints.
3. Structure the refined specification into:
   * **Objective:** 1-sentence clear summary.
   * **Requirements:** Actionable bullet points grouped by category.
   * **Acceptance Criteria:** Testable `- [ ]` checklist items.

### Step 2: Create the Jira Ticket (MCP Tool Call)
1. Check if the user provided an existing Jira issue key (e.g., `TIME-402`).
   * **If an issue key is provided:** Call the Jira MCP tool (`jira_update_issue` or `jira_get_issue`) to attach/verify the refined specification on that ticket.
   * **If no issue key is provided:** Call the Jira MCP tool (`jira_create_issue`) using the project key specified by the user (or ask for the Jira Project Key if unknown) to create a new Task/Story with the refined specification as the description.
2. Capture the **exact returned Jira issue key** (e.g., `PROJ-123`) for all subsequent steps.

### Step 3: Code Implementation (Conditional)
* **If the user only asked to "spec" or "create ticket":** Stop here and output the summary below.
* **If the user asked to "implement", "build", or "ship" the feature:**
  1. Implement the required code changes in the workspace following all Acceptance Criteria.
  2. Run existing unit/integration tests in the terminal to verify nothing is broken.

### Step 4: Git Commit & Pull Request (Terminal + GitHub MCP Tool Call)
*Execute this step only after code changes are complete and verified:*
1. Create a new feature branch named `feat/<jira-key>-<short-kebab-slug>` (e.g., `feat/PROJ-123-pdf-timesheet`).
2. Stage and commit changes using Conventional Commits with the real Jira key:
   `feat(<scope>): [<JIRA-KEY>] <short imperative summary under 50 chars>`
3. Push the branch to origin and call the GitHub MCP tool (`create_pull_request`) with:
   * **Title:** `[<JIRA-KEY>] feat(<scope>): <short imperative summary>`
   * **Body:**
     ```markdown
     ### Jira Ticket
     * **Issue:** [<JIRA-KEY>]

     ### Summary
     [1–2 sentences explaining what changed and why]

     ### Changes Made
     * [Key technical change 1]
     * [Key technical change 2]

     ### How to Test
     1. [Step-by-step verification instruction for reviewers/QA]
     ```

### Step 5: Final Chat Summary
Output a concise confirmation message containing:
1. **Grammar Fixes Made:** Bullet list of English improvements from the original prompt.
2. **Jira Ticket Link / Key:** Confirmation of the created/updated ticket.
3. **Pull Request Link:** Link to the opened PR (if implemented).
4. **Team Standup Snippet:** A 2-sentence Slack/Teams update ready to share.
