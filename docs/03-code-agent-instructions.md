# AccessAgent — Code Agent Operating Instructions

## 1. Purpose of This Document

This document provides operating instructions for AI code agents working on AccessAgent.

The goal is to make code-agent work predictable, reviewable, and aligned with the product architecture.

Code agents should use this document together with:

* `docs/01-project-brief.md`
* `docs/02-technical-architecture.md`
* `docs/04-implementation-tasks.md`

This document is written for code agents such as Cline, Cursor, Codex, Claude Code, or similar tools.

---

## 2. Project Summary

AccessAgent is an AI-assisted accessibility triage and remediation platform.

The product scans web pages for accessibility issues, normalizes scanner results into structured records, classifies issues by severity and remediation pattern, generates human-reviewable Jira ticket drafts, and optionally generates GitHub PR drafts for low-risk remediation patterns.

The system must preserve a human-in-the-loop workflow. No external ticket, branch, commit, pull request, merge, or deployment should happen without explicit human approval.

---

## 3. Primary Engineering Goal

The first major engineering milestone is:

> Given a URL, run a Playwright + axe-core scan, store the results, normalize each issue into a structured schema, and display a dashboard grouped by severity and accessibility pattern.

Everything else should support this milestone.

Do not prioritize Jira, GitHub, advanced AI classification, or autonomous patching before the scanner, normalized issue storage, and dashboard are working.

---

## 4. Code Agent Behavior Rules

### 4.1 Work Incrementally

Make small, reviewable changes.

Prefer one coherent task at a time.

Do not rewrite large parts of the project unless explicitly instructed.

Do not introduce broad architectural changes without explaining the reason first.

### 4.2 Preserve Existing Work

Before editing, inspect the existing files.

Do not assume the file structure exactly matches the docs.

If the current repo differs from the documented structure, adapt carefully and explain the difference.

Do not delete existing code unless it is clearly unused, broken, or replaced by the requested task.

### 4.3 Keep Architecture Boundaries Clear

Respect these boundaries:

* Frontend UI code belongs in `apps/web`.
* Backend API code belongs in `apps/api`.
* Scanner logic belongs in `apps/api/app/scanner` or equivalent scanner module.
* AI logic belongs in `apps/api/app/ai`.
* Jira and GitHub logic belongs in `apps/api/app/integrations`.
* Business logic belongs in service modules, not directly inside route handlers.
* Database models belong in model modules.
* Request and response schemas belong in schema modules.

### 4.4 Prefer Deterministic Logic Before AI

Do not use AI where deterministic logic is enough.

For example:

* Use known axe rule IDs to classify common issue patterns.
* Use explicit PR eligibility rules for known patterns.
* Use scanner severity when available.
* Use static pattern mappings before asking an LLM.

AI should enhance explanations, remediation plans, ticket drafts, and ambiguous classifications. It should not be the foundation of the scanner.

### 4.5 Human Approval Is Required

Never implement behavior that automatically performs external side effects without explicit approval.

External side effects include:

* Creating a Jira issue
* Creating a GitHub branch
* Committing a file
* Creating a GitHub PR
* Updating external repositories
* Sending external notifications
* Merging code
* Deploying code

The correct flow is:

```text
Generate draft → show draft to user → user approves → external action occurs
```

### 4.6 Do Not Overclaim Accessibility Compliance

Do not write UI copy, README copy, API responses, or comments implying that AccessAgent guarantees accessibility compliance.

Use language such as:

* “Detected issues”
* “Potential accessibility issues”
* “Automated scan findings”
* “Remediation assistance”
* “Human review required”
* “May require manual testing”

Avoid language such as:

* “Fully compliant”
* “Certified accessible”
* “All accessibility issues fixed”
* “Guaranteed WCAG compliance”

---

## 5. Implementation Priorities

When unsure what to build next, prioritize in this order:

1. Local development setup
2. Database models and migrations
3. Project CRUD
4. Scan creation and status lifecycle
5. Playwright + axe-core scanner
6. Raw scan storage
7. Issue normalization
8. Issue dashboard
9. Issue detail page
10. Deterministic pattern mapping
11. Remediation plan generation
12. Ticket draft generation
13. PR draft generation
14. Jira integration
15. GitHub integration
16. Eval fixtures and eval dashboard
17. Documentation and demo polish

---

## 6. Coding Standards

### 6.1 General

Use clear, boring, maintainable code.

Prefer explicit names over clever abstractions.

Keep functions small.

Handle expected errors.

Log useful operational details.

Avoid global mutable state unless clearly justified.

Avoid adding dependencies unless they solve a real problem.

### 6.2 Backend Python

Use:

* Python 3.11+
* FastAPI
* Pydantic
* SQLAlchemy or SQLModel
* Alembic
* pytest

Backend guidelines:

* Keep route handlers thin.
* Put business logic in service modules.
* Use Pydantic schemas for request and response models.
* Use database sessions through dependency injection.
* Use enums for stable states such as scan status and issue status.
* Validate inputs at API boundaries.
* Return useful error messages without leaking secrets.
* Add tests for normalization, pattern mapping, and API routes where practical.

### 6.3 Frontend TypeScript

Use:

* TypeScript
* React
* Next.js
* Tailwind CSS
* Component-level organization

Frontend guidelines:

* Keep pages focused on routing and layout.
* Put reusable UI in components.
* Put feature-specific UI in feature folders.
* Keep API calls in a dedicated API client module.
* Use consistent loading, empty, and error states.
* Avoid hardcoded mock data once real API endpoints exist.
* Use clear badges for severity, pattern, and PR eligibility.

### 6.4 Scanner

Scanner code should:

* Be isolated from route handlers.
* Accept clear scan input.
* Return structured scan output.
* Preserve raw axe output.
* Capture enough context for debugging.
* Handle timeouts.
* Close browser resources.
* Avoid crashing the worker on a single page failure.

The scanner should not:

* Create tickets.
* Create PRs.
* Call AI directly unless explicitly routed through a service.
* Mutate unrelated database records.
* Make compliance claims.

### 6.5 AI Service

AI service code should:

* Use structured output schemas.
* Include prompt version identifiers.
* Store model name when generating persisted output.
* Handle parsing failures.
* Have deterministic fallbacks where possible.
* Avoid sending unnecessary page data to the model.
* Avoid leaking secrets or credentials into prompts.
* Clearly label generated content as AI-assisted.

AI service code should not:

* Certify compliance.
* Automatically approve PRs.
* Override deterministic safety rules.
* Generate high-risk code patches without marking them as ticket-only.

---

## 7. Required Domain Concepts

Code agents should preserve these core domain concepts.

### 7.1 Project

A project represents a website, application, or repo being scanned.

A project may have:

* name
* base URL
* repo URL
* Jira project key

### 7.2 Scan

A scan represents one accessibility scan of one URL.

A scan has a lifecycle:

```text
queued → running → completed
queued → running → failed
```

A scan stores:

* target URL
* status
* raw scanner output
* issue counts
* screenshot path
* error message if failed

### 7.3 Issue

An issue represents one normalized accessibility finding from a scan.

An issue has:

* rule ID
* source
* severity
* WCAG mapping
* issue type
* remediation pattern
* affected selector
* HTML snippet
* recommendation
* PR eligibility
* manual review requirement

### 7.4 Remediation Plan

A remediation plan explains how to fix an issue.

It may include:

* summary
* root cause
* recommended fix
* validation steps
* risk level
* code patch if safe
* confidence
* model and prompt metadata

### 7.5 Ticket Draft

A ticket draft is reviewable output intended for Jira.

It must be editable before creation.

Creating a draft is not the same as creating a Jira issue.

### 7.6 Pull Request Draft

A PR draft is reviewable output intended for GitHub.

It must be editable before external PR creation.

Creating a PR draft is not the same as creating a GitHub PR.

---

## 8. Stable Enums and States

Prefer these enums.

### Scan Status

```text
queued
running
completed
failed
```

### Issue Status

```text
open
ticket_drafted
ticket_created
pr_drafted
pr_created
resolved
ignored
```

### Severity

```text
critical
serious
moderate
minor
```

### Risk Level

```text
low
medium
high
```

### Ticket Status

```text
draft
created
failed
```

### Pull Request Status

```text
draft
created
failed
```

---

## 9. Pattern Mapping Rules

Start with deterministic pattern mapping.

Initial mappings:

```text
axe rule: button-name
issue_type: missing_accessible_name
pattern: missing_accessible_name
pr_eligible: true
manual_review_required: true

axe rule: link-name
issue_type: missing_accessible_name
pattern: missing_accessible_name
pr_eligible: true
manual_review_required: true

axe rule: image-alt
issue_type: missing_alt_text
pattern: missing_alt_text
pr_eligible: false
manual_review_required: true

axe rule: label
issue_type: missing_form_label
pattern: missing_form_label
pr_eligible: false
manual_review_required: true

axe rule: aria-valid-attr
issue_type: invalid_aria_attribute
pattern: invalid_aria_attribute
pr_eligible: false
manual_review_required: true

axe rule: aria-valid-attr-value
issue_type: invalid_aria_attribute
pattern: invalid_aria_attribute
pr_eligible: false
manual_review_required: true

axe rule: color-contrast
issue_type: color_contrast_failure
pattern: color_contrast_failure
pr_eligible: false
manual_review_required: true

axe rule: heading-order
issue_type: heading_structure_issue
pattern: heading_structure_issue
pr_eligible: false
manual_review_required: true
```

Additional custom patterns may be detected outside axe if implemented later:

```text
target_blank_without_rel
new_window_warning_missing
decorative_svg_not_hidden
unclear_link_purpose
focus_trap
hidden_focus_target
keyboard_inaccessible_control
missing_live_region
invalid_aria_state
```

---

## 10. PR Eligibility Rules

PR eligibility must be conservative.

### Eligible for PR Drafts

The system may generate PR drafts for:

```text
missing_noopener_noreferrer
decorative_svg_not_hidden
new_window_warning_missing
missing_accessible_name
```

But only when the context is clear.

### Not Eligible for PR Drafts

The system should not generate PR drafts for:

```text
color_contrast_failure
heading_structure_issue
focus_trap
keyboard_inaccessible_control
missing_live_region
hidden_focus_target
invalid_aria_state
ambiguous_alt_text
complex_form_labeling
dynamic_content_behavior
```

### Rule

When uncertain, set:

```text
pr_eligible = false
manual_review_required = true
```

---

## 11. Accessibility Ticket Writing Standards

Generated tickets should be clear, specific, and useful to engineers.

A good ticket includes:

* concise title
* affected URL
* affected element
* issue summary
* actual result
* expected result
* user impact
* WCAG mapping if known
* severity
* recommended fix
* validation steps

Avoid vague ticket text.

Bad:

```text
Accessibility issue on page.
```

Good:

```text
The cart icon button on the product page does not expose an accessible name. Screen reader users may hear only “button” without knowing the button opens the cart.
```

---

## 12. PR Writing Standards

Generated PRs should be conservative and reviewable.

A good PR includes:

* concise title
* linked issue
* summary of issue
* summary of code change
* WCAG mapping
* validation checklist
* before/after scan note if available
* risk note
* AI-assisted human-review disclaimer

Every generated PR body must include:

```text
This pull request was generated by AccessAgent and requires human engineering review before merge.
```

---

## 13. Error Handling Requirements

Handle these errors gracefully:

* Invalid URL
* Unsupported URL scheme
* Page load timeout
* DNS failure
* SSL failure
* Page requires authentication
* axe-core injection failure
* Scanner worker unavailable
* Database unavailable
* AI provider unavailable
* AI response parsing failure
* Jira credentials missing
* GitHub credentials missing
* External API failure

Error messages should help the developer understand what happened.

Do not expose secrets in errors.

---

## 14. Logging Requirements

Log useful operational events:

* scan queued
* scan started
* scan completed
* scan failed
* number of issues found
* normalization completed
* AI generation started
* AI generation failed
* ticket draft created
* PR draft created
* external ticket created
* external PR created

Avoid logging:

* API keys
* tokens
* secrets
* full credentials
* unnecessary full page content

---

## 15. Testing Expectations

Add tests when implementing core logic.

At minimum, test:

* deterministic pattern mapping
* PR eligibility rules
* issue normalization
* scan status transitions
* ticket draft generation
* PR draft generation
* API endpoint happy paths
* error handling for failed scans

Fixture-driven tests are preferred.

Use broken sample pages with known accessibility issues.

---

## 16. Demo Fixture Requirements

Create a local broken ecommerce page that includes intentionally bad accessibility patterns.

The fixture should include:

* icon-only button without accessible name
* external link with `target="_blank"` and no `rel`
* external link with no new-window warning
* decorative SVG not hidden
* image missing alt text
* form input without label
* low contrast text
* skipped heading level
* repeated “Learn more” links
* invalid ARIA attribute

The fixture should be simple and deterministic.

Do not rely on external websites for the initial demo.

---

## 17. Documentation Requirements

When adding meaningful functionality, update relevant documentation.

Important docs:

* README
* architecture notes
* setup instructions
* pattern taxonomy
* eval plan
* demo script

The README should include:

* what the project does
* what it does not do
* local setup
* architecture overview
* demo flow
* limitations
* human-in-the-loop design
* tech stack

---

## 18. Security and Safety Requirements

Do not commit secrets.

Do not hardcode API keys.

Use environment variables.

Validate URLs before scanning.

Avoid scanning internal/private networks by default unless explicitly configured.

Do not execute arbitrary remote code.

Do not allow external side effects without approval.

Do not allow generated patches to be merged automatically.

---

## 19. Cline-Specific Workflow Guidance

When using Cline or another code agent, ask it to work from one task at a time.

Recommended prompt pattern:

```text
Read docs/01-project-brief.md, docs/02-technical-architecture.md, and docs/03-code-agent-instructions.md.

Then complete only the task described below.

Before editing, inspect the current repo structure and summarize the relevant existing files.

Implement the smallest clean version of the requested task.

After implementation, summarize:
1. Files changed
2. What was implemented
3. How to run or test it
4. Any known limitations

Task:
[INSERT SINGLE TASK HERE]
```

Avoid prompts like:

```text
Build the whole app.
```

Use prompts like:

```text
Create the initial FastAPI app structure with health check endpoint, database config placeholder, and project router skeleton. Do not implement scanner logic yet.
```

---

## 20. Agent Stop Conditions

The code agent should stop and ask for direction if:

* The task requires external credentials.
* The task conflicts with existing architecture.
* The task requires deleting large parts of existing code.
* The task requires choosing between major framework alternatives.
* The task cannot be completed without making assumptions about product behavior.
* The task would create external side effects.
* The task would significantly expand scope beyond the requested milestone.

When in doubt, implement a safe stub and document the limitation.

---

## 21. Good First Tasks for Code Agents

Good first tasks:

```text
Create the monorepo structure and placeholder docs.
```

```text
Create the FastAPI app with health check endpoint and config loading.
```

```text
Create SQLAlchemy models and Alembic migration for projects, scans, and issues.
```

```text
Create a local broken ecommerce fixture page with known accessibility issues.
```

```text
Implement deterministic axe rule-to-pattern mapping.
```

```text
Implement a Playwright scanner that runs axe-core against a URL and returns raw findings.
```

```text
Implement issue normalization from axe-core output.
```

```text
Build the scan results dashboard using mock API data.
```

Bad first tasks:

```text
Build the full AI agent.
```

```text
Create GitHub PRs automatically.
```

```text
Implement the entire Jira integration.
```

```text
Build a full marketplace.
```

```text
Make the scanner guarantee WCAG compliance.
```

---

## 22. Quality Bar

A change is acceptable when:

* It matches the product scope.
* It respects human-in-the-loop requirements.
* It keeps scanner, API, AI, and integration boundaries clean.
* It uses deterministic logic where possible.
* It has readable names and clear structure.
* It handles common errors.
* It does not introduce unnecessary dependencies.
* It does not commit secrets.
* It is documented enough for the next task.
* It can be run or tested locally.

A change is not acceptable when:

* It hides major assumptions.
* It creates external side effects without approval.
* It claims full accessibility compliance.
* It couples route handlers directly to scanner internals.
* It uses AI when simple deterministic logic would work.
* It silently ignores scanner failures.
* It skips persistence for important scan data.
* It introduces broad scope creep.
