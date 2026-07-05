# AccessAgent — Implementation Task Plan & Cline Prompts

## 1. Purpose of This Document

This document breaks AccessAgent into small implementation tasks suitable for use with Cline or another AI code agent.

Each task should be completed independently.

Do not ask the code agent to build the entire application in one prompt.

The recommended workflow is:

```text
Read docs → complete one task → review changes → run tests → commit → continue
```

The goal is to build a working MVP in controlled stages:

```text
Foundation → Data Model → Scanner → Normalization → Dashboard → Remediation → Ticket Drafts → PR Drafts → Evals → Polish
```

---

## 2. Global Cline Prompt Template

Use this template for each task.

```text
Read the following project documents before making changes:

- docs/01-project-brief.md
- docs/02-technical-architecture.md
- docs/03-code-agent-instructions.md
- docs/04-implementation-tasks.md

Then complete only the task described below.

Before editing, inspect the current repo structure and summarize the relevant existing files.

Implement the smallest clean version of the requested task.

Respect these constraints:

- Do not build features outside the requested task.
- Do not create external Jira or GitHub side effects.
- Do not hardcode secrets.
- Do not claim full accessibility compliance.
- Keep scanner logic separate from API route logic.
- Keep AI calls behind service boundaries.
- Prefer deterministic logic before AI.
- Preserve human approval before external actions.

After implementation, summarize:

1. Files changed
2. What was implemented
3. How to run or test it
4. Any known limitations

Task:
[PASTE TASK HERE]
```

---

## 3. Phase 1 — Foundation

### Task 1.1 — Create Monorepo Structure

#### Goal

Create the initial repository structure for AccessAgent.

#### Cline Prompt

```text
Create the initial monorepo structure for AccessAgent.

Use this structure as the target:

access-agent/
  apps/
    web/
    api/
  packages/
    shared/
    patterns/
  fixtures/
    broken-pages/
    eval-cases/
  docs/
  README.md
  docker-compose.yml
  .env.example
  .gitignore

Do not implement application logic yet.

Create placeholder README files where useful so empty folders are tracked.

Make sure the structure supports a Next.js frontend in apps/web and a FastAPI backend in apps/api.

After creating the structure, summarize the files and directories added.
```

#### Acceptance Criteria

* Root folders exist.
* `apps/web` exists.
* `apps/api` exists.
* `packages/patterns` exists.
* `fixtures/broken-pages` exists.
* `fixtures/eval-cases` exists.
* `.env.example` exists.
* `.gitignore` exists.
* `README.md` exists.

---

### Task 1.2 — Create Root README

#### Goal

Create the initial root README explaining the project.

#### Cline Prompt

```text
Create or update the root README.md for AccessAgent.

The README should include:

- Project name
- One-line product description
- What the project does
- What the project does not do
- Human-in-the-loop design
- Planned tech stack
- Local development overview
- MVP milestone
- Limitations
- Portfolio positioning

Use careful wording. Do not claim the tool guarantees WCAG compliance. Position it as an accessibility QA and remediation assistant.

Do not implement code in this task.
```

#### Acceptance Criteria

* README clearly explains the project.
* README includes limitations.
* README mentions human review.
* README does not overclaim accessibility compliance.

---

### Task 1.3 — Create Environment Example

#### Goal

Create a useful `.env.example`.

#### Cline Prompt

```text
Create or update .env.example for local development.

Include placeholders for:

DATABASE_URL
REDIS_URL
API_BASE_URL
WEB_BASE_URL
OPENAI_API_KEY
ANTHROPIC_API_KEY
AI_PROVIDER
AI_MODEL
JIRA_BASE_URL
JIRA_EMAIL
JIRA_API_TOKEN
JIRA_PROJECT_KEY
GITHUB_TOKEN
GITHUB_DEFAULT_OWNER
GITHUB_DEFAULT_REPO
SCAN_TIMEOUT_MS
PLAYWRIGHT_HEADLESS
SCREENSHOT_STORAGE_PATH
RAW_SCAN_STORAGE_PATH

Do not include real secrets.

Add brief comments where helpful.
```

#### Acceptance Criteria

* All expected variables exist.
* No real credentials are included.
* Variables are grouped clearly.

---

## 4. Phase 2 — Backend Foundation

### Task 2.1 — Create FastAPI App Skeleton

#### Goal

Create a minimal FastAPI backend.

#### Cline Prompt

```text
Create the initial FastAPI app in apps/api.

Implement:

- app/main.py
- app/config.py
- app/database.py
- app/routers/health.py
- pyproject.toml or requirements.txt

Add a health check endpoint:

GET /api/health

The response should be:

{
  "status": "ok",
  "service": "access-agent-api"
}

Do not implement database models yet.

Make sure the app can be run locally with uvicorn.
```

#### Acceptance Criteria

* FastAPI app starts.
* `/api/health` returns the expected response.
* Config loads environment variables safely.
* No scanner logic exists yet.

---

### Task 2.2 — Add Backend Folder Structure

#### Goal

Create backend module folders.

#### Cline Prompt

```text
Create the backend folder structure described in docs/02-technical-architecture.md.

Inside apps/api/app, create these folders with __init__.py files:

models
schemas
routers
services
scanner
ai
integrations
workers
utils

Do not add full implementation logic yet.

If some folders already exist, preserve them.
```

#### Acceptance Criteria

* Backend folders exist.
* Existing files are preserved.
* App still runs.

---

### Task 2.3 — Add Database Setup

#### Goal

Configure SQLAlchemy database connection.

#### Cline Prompt

```text
Add SQLAlchemy database setup to the FastAPI backend.

Implement:

- database engine creation
- session factory
- Base declarative model
- get_db dependency

Use DATABASE_URL from environment config.

Do not create application models yet except what is necessary to support Base.

Do not run migrations in this task.
```

#### Acceptance Criteria

* Database connection module exists.
* `get_db` dependency exists.
* No hardcoded database URL.
* App still starts without requiring a live database for the health endpoint.

---

## 5. Phase 3 — Core Data Model

### Task 3.1 — Create SQLAlchemy Models

#### Goal

Create initial database models.

#### Cline Prompt

```text
Create SQLAlchemy models for the core MVP tables:

- Project
- Scan
- Issue
- RemediationPlan
- Ticket
- PullRequest
- EvalCase
- EvalRun

Follow the schema in docs/02-technical-architecture.md.

Use UUID primary keys where appropriate.

Use enums for:

- scan status
- issue status
- severity
- risk level
- ticket status
- pull request status

Do not implement API routes in this task.

Do not implement migrations unless the project already has Alembic configured.
```

#### Acceptance Criteria

* Model files exist.
* Relationships are defined where appropriate.
* Enums are represented clearly.
* Models match the architecture doc closely.

---

### Task 3.2 — Create Pydantic Schemas

#### Goal

Create API schemas for core models.

#### Cline Prompt

```text
Create Pydantic schemas for:

- Project
- Scan
- Issue
- RemediationPlan
- Ticket
- PullRequest
- EvalCase
- EvalRun

Include create, update, and read schemas where useful.

Use Pydantic v2 style if the project is configured for Pydantic v2.

Do not implement route handlers yet.

Keep response schemas suitable for frontend consumption.
```

#### Acceptance Criteria

* Schemas exist.
* Schemas are typed.
* Schemas avoid exposing unnecessary internals.
* Schemas match the data model.

---

### Task 3.3 — Add Alembic Migrations

#### Goal

Configure migrations.

#### Cline Prompt

```text
Set up Alembic for the FastAPI backend.

Configure Alembic to use the SQLAlchemy Base metadata from the app.

Create an initial migration for the core tables:

- projects
- scans
- issues
- remediation_plans
- tickets
- pull_requests
- eval_cases
- eval_runs

Do not add seed data in this task.

Make sure migration configuration reads DATABASE_URL from environment config.
```

#### Acceptance Criteria

* Alembic is configured.
* Initial migration exists.
* Migration includes core tables.
* No secrets are hardcoded.

---

## 6. Phase 4 — Project and Scan APIs

### Task 4.1 — Project CRUD API

#### Goal

Create project endpoints.

#### Cline Prompt

```text
Implement project CRUD endpoints.

Required endpoints:

GET /api/projects
POST /api/projects
GET /api/projects/{project_id}
PATCH /api/projects/{project_id}
DELETE /api/projects/{project_id}

Use the Project model and schemas.

Keep route handlers thin. Put database logic in a project service if appropriate.

Add basic error handling for missing projects.

Do not implement scans in this task.
```

#### Acceptance Criteria

* Project CRUD works.
* Missing project returns a useful error.
* Route handlers are not bloated.
* API responses use schemas.

---

### Task 4.2 — Scan Creation API

#### Goal

Create scan records.

#### Cline Prompt

```text
Implement initial scan endpoints without running the scanner yet.

Required endpoints:

POST /api/projects/{project_id}/scans
GET /api/projects/{project_id}/scans
GET /api/scans/{scan_id}
GET /api/scans/{scan_id}/issues

For POST /api/projects/{project_id}/scans:

- Validate that the project exists.
- Create a scan record with status "queued".
- Store URL, viewport, scan mode, and timestamps as appropriate.
- Do not run Playwright yet.
- Return the created scan.

GET /api/scans/{scan_id}/issues should return an empty list until issue creation is implemented.

Do not implement background workers in this task.
```

#### Acceptance Criteria

* Scan records can be created.
* Scans belong to projects.
* Scan list endpoint works.
* Issue list endpoint exists.

---

### Task 4.3 — Scan Status Lifecycle Service

#### Goal

Add scan lifecycle helpers.

#### Cline Prompt

```text
Create a scan service that manages scan status transitions.

Support these transitions:

queued → running
running → completed
running → failed

Add helper methods for:

- mark_scan_running
- mark_scan_completed
- mark_scan_failed

When completed, update:

- completed_at
- total_issues
- critical_count
- serious_count
- moderate_count
- minor_count

When failed, update:

- error_message
- completed_at

Do not implement Playwright scanner yet.
```

#### Acceptance Criteria

* Scan lifecycle helpers exist.
* Invalid transitions are avoided or handled.
* Counts can be updated on completion.
* Failed scans store error messages.

---

## 7. Phase 5 — Demo Fixture Pages

### Task 5.1 — Create Broken Ecommerce Fixture

#### Goal

Create a local page with known accessibility issues.

#### Cline Prompt

```text
Create a broken ecommerce fixture page at:

fixtures/broken-pages/ecommerce-product-page/

Include:

- index.html
- styles.css
- app.js if needed

The page should intentionally include these accessibility issues:

- icon-only cart button without accessible name
- icon-only search button without accessible name
- external link with target="_blank" and no rel
- external link that opens in a new window without screen-reader warning text
- decorative SVG not hidden from assistive technology
- image missing alt text
- form input without label
- low contrast text
- skipped heading level
- repeated "Learn more" links with unclear purpose
- invalid ARIA attribute

Keep the page simple, deterministic, and easy for Playwright to scan.

Add a README in the fixture folder explaining the intentional issues.

Do not fix the accessibility issues in this task.
```

#### Acceptance Criteria

* Fixture page exists.
* Intentional issues are documented.
* Page can be opened locally.
* Issues are stable and deterministic.

---

## 8. Phase 6 — Scanner

### Task 6.1 — Add Playwright and axe-core Scanner

#### Goal

Create scanner capable of scanning a URL.

#### Cline Prompt

```text
Implement a Playwright-based scanner service.

Create scanner modules under apps/api/app/scanner.

The scanner should:

1. Launch Chromium headless.
2. Open the target URL.
3. Wait for page readiness with a timeout.
4. Inject axe-core into the page.
5. Run axe-core.
6. Capture page title.
7. Capture screenshot path if configured.
8. Return a structured scan result containing:
   - url
   - page_title
   - raw axe results
   - screenshot_path if available
   - errors if any

Do not persist results to the database yet.

Add a small script or test helper that can scan the local broken ecommerce fixture.

Make sure browser resources are closed correctly.
```

#### Acceptance Criteria

* Scanner can run against a URL.
* axe-core results are returned.
* Page title is captured.
* Browser closes after scan.
* Errors are handled cleanly.

---

### Task 6.2 — Implement Issue Normalizer

#### Goal

Normalize axe findings into internal issue records.

#### Cline Prompt

```text
Implement issue normalization from axe-core output.

Create or update:

apps/api/app/services/issue_normalizer.py

The normalizer should convert axe violations and nodes into normalized issue dictionaries with:

- rule_id
- source
- wcag_criteria
- wcag_level
- severity
- issue_type
- pattern
- element_selector
- html_snippet
- impact
- recommendation
- confidence
- pr_eligible
- manual_review_required

Start with deterministic mapping for common axe rules:

button-name → missing_accessible_name
link-name → missing_accessible_name
image-alt → missing_alt_text
label → missing_form_label
aria-valid-attr → invalid_aria_attribute
aria-valid-attr-value → invalid_aria_attribute
color-contrast → color_contrast_failure
heading-order → heading_structure_issue

When no mapping exists, use:

issue_type = "unknown"
pattern = "unknown"
pr_eligible = false
manual_review_required = true

Do not call AI in this task.

Add unit tests for the normalizer.
```

#### Acceptance Criteria

* Normalizer handles axe violations.
* Known rules map correctly.
* Unknown rules fail safely.
* Tests cover mapping behavior.
* No AI calls exist.

---

### Task 6.3 — Connect Scanner to Scan Job

#### Goal

Run scanner when a scan is created.

#### Cline Prompt

```text
Connect the Playwright scanner to the scan lifecycle.

For now, implement a simple synchronous scan execution path behind the scan creation endpoint or a service method.

When a scan is created:

1. Mark scan as running.
2. Run scanner for the submitted URL.
3. Store raw axe results on the scan.
4. Normalize issues.
5. Persist issues.
6. Update severity counts.
7. Mark scan as completed.

If scanner fails:

1. Store error message.
2. Mark scan as failed.

Do not add Redis or background workers yet unless already present.

Keep the code structured so it can be moved to a worker later.
```

#### Acceptance Criteria

* Creating a scan runs scanner.
* Raw results are stored.
* Issues are persisted.
* Counts are updated.
* Failed scans are marked failed.
* Code can later be moved to async worker.

---

### Task 6.4 — Add Async Worker

#### Goal

Move scanning into background jobs.

#### Cline Prompt

```text
Add background scan job support.

Use the queue system already configured in the project, or add a simple Redis-backed worker using Celery, RQ, or Dramatiq.

Move scan execution out of the request-response path.

When POST /api/projects/{project_id}/scans is called:

1. Create scan with status queued.
2. Enqueue scan job.
3. Return scan immediately.

Worker should:

1. Mark scan running.
2. Run scanner.
3. Store raw results.
4. Normalize and persist issues.
5. Update counts.
6. Mark scan completed or failed.

Update docs or README with how to run the worker locally.
```

#### Acceptance Criteria

* Scan endpoint returns quickly.
* Worker processes queued scans.
* Scan status updates correctly.
* README explains worker command.

---

## 9. Phase 7 — Frontend Foundation

### Task 7.1 — Create Next.js App

#### Goal

Create frontend app.

#### Cline Prompt

```text
Create the Next.js frontend app in apps/web.

Use:

- TypeScript
- Tailwind CSS
- app router

Create a basic app shell with:

- header
- sidebar or simple navigation
- home page
- projects link
- evals link placeholder

Do not implement scan dashboard yet.

Add API base URL configuration using environment variables.
```

#### Acceptance Criteria

* Next.js app runs.
* Basic layout exists.
* TypeScript is configured.
* Tailwind is configured.
* API base URL config exists.

---

### Task 7.2 — Project UI

#### Goal

Create project list and project creation UI.

#### Cline Prompt

```text
Implement frontend project UI.

Create:

- Project list page
- Project creation form
- Project detail page

Use the backend project endpoints.

Project list should show:

- name
- base URL
- repo URL if available
- created date
- link to project detail

Project detail should include a button or link to start a new scan.

Include loading, empty, and error states.
```

#### Acceptance Criteria

* User can view projects.
* User can create a project.
* User can open project detail.
* UI handles loading/error states.

---

### Task 7.3 — New Scan UI

#### Goal

Create scan form.

#### Cline Prompt

```text
Implement the new scan UI.

Create a page at the appropriate route for:

projects/[projectId]/scans/new

The form should include:

- URL
- viewport width
- viewport height
- scan mode

On submit, call:

POST /api/projects/{project_id}/scans

After submission, navigate to the scan detail page.

Include validation for URL and viewport fields.

Include loading and error states.
```

#### Acceptance Criteria

* User can submit scan.
* Invalid URL is handled.
* User is sent to scan detail page.
* API errors are displayed.

---

## 10. Phase 8 — Scan Results Dashboard

### Task 8.1 — Scan Detail Page

#### Goal

Display scan status and summary.

#### Cline Prompt

```text
Implement the scan detail page.

The page should fetch:

GET /api/scans/{scan_id}

Display:

- URL
- status
- page title
- started time
- completed time
- total issues
- severity counts
- error message if failed

If status is queued or running, poll periodically until completed or failed.

Do not build the issue table yet.
```

#### Acceptance Criteria

* Scan status displays.
* Running scans poll.
* Completed scan summary displays.
* Failed scan error displays.

---

### Task 8.2 — Issue Table

#### Goal

Display normalized issues for a scan.

#### Cline Prompt

```text
Implement the scan issues table.

Fetch:

GET /api/scans/{scan_id}/issues

Display columns:

- severity
- pattern
- issue type
- rule ID
- WCAG criteria
- PR eligible
- manual review required
- affected selector
- status

Add filters for:

- severity
- pattern
- PR eligibility

Each row should link to the issue detail page.

Use badges for severity, pattern, and PR eligibility.

Include empty and loading states.
```

#### Acceptance Criteria

* Issues display in table.
* Filters work.
* Rows link to issue detail.
* Badges are readable.

---

### Task 8.3 — Pattern Breakdown

#### Goal

Show issue group summary.

#### Cline Prompt

```text
Add a pattern breakdown component to the scan detail page.

The component should group issues by pattern and show:

- pattern name
- issue count
- highest severity in that pattern
- number of PR-eligible issues
- number requiring manual review

Use the existing issues endpoint.

Keep the component simple and readable.
```

#### Acceptance Criteria

* Pattern groups display.
* Counts are correct.
* PR eligibility count displays.
* Manual review count displays.

---

### Task 8.4 — Issue Detail Page

#### Goal

Show one issue in detail.

#### Cline Prompt

```text
Implement the issue detail page.

Fetch:

GET /api/issues/{issue_id}

Display:

- issue summary
- rule ID
- source
- severity
- WCAG criteria
- WCAG level
- pattern
- issue type
- affected selector
- HTML snippet
- impact
- recommendation
- confidence
- PR eligibility
- manual review requirement
- status

Add buttons for:

- Generate remediation plan
- Generate ticket draft
- Generate PR draft if PR eligible

The buttons can call endpoints only if those endpoints exist. Otherwise, show disabled placeholders.

Do not implement AI generation in this task.
```

#### Acceptance Criteria

* Issue details display.
* HTML snippet is readable.
* PR button only appears or enables when eligible.
* Missing future endpoints are handled safely.

---

## 11. Phase 9 — Remediation Plans

### Task 9.1 — Deterministic Remediation Plan Generator

#### Goal

Generate useful remediation plans without AI first.

#### Cline Prompt

```text
Implement deterministic remediation plan generation.

Create a remediation service that generates plans based on issue.pattern.

Support these patterns:

- missing_accessible_name
- missing_form_label
- missing_alt_text
- invalid_aria_attribute
- color_contrast_failure
- heading_structure_issue
- missing_noopener_noreferrer
- decorative_svg_not_hidden
- new_window_warning_missing

For each plan, include:

- summary
- root cause
- recommended fix
- validation steps
- risk level
- confidence

Do not call AI in this task.

Add endpoint:

POST /api/issues/{issue_id}/remediation-plan

The endpoint should generate and store a remediation plan, then return it.
```

#### Acceptance Criteria

* Remediation plan endpoint exists.
* Plans are stored.
* Plans are pattern-specific.
* No AI call exists.
* Validation steps are useful.

---

### Task 9.2 — Remediation Plan UI

#### Goal

Display generated remediation plan.

#### Cline Prompt

```text
Update the issue detail page to support remediation plan generation.

When the user clicks "Generate remediation plan":

1. Call POST /api/issues/{issue_id}/remediation-plan.
2. Display the returned plan.

Show:

- summary
- root cause
- recommended fix
- validation steps
- risk level
- confidence

Include loading and error states.
```

#### Acceptance Criteria

* User can generate plan.
* Plan displays on issue page.
* Loading/error states work.

---

### Task 9.3 — AI Remediation Plan Upgrade

#### Goal

Add optional AI-generated remediation.

#### Cline Prompt

```text
Add optional AI-assisted remediation plan generation behind the existing remediation service.

Requirements:

- Keep deterministic remediation as the fallback.
- Use AI only if AI_PROVIDER and required API key are configured.
- Use structured JSON output.
- Store model_name and prompt_version.
- Handle AI parsing failure gracefully.
- Do not send secrets to the model.
- Do not claim compliance.
- Preserve conservative PR eligibility rules.

Update the remediation service so it can use AI for richer summaries and recommendations while falling back to deterministic plans.
```

#### Acceptance Criteria

* AI is optional.
* Deterministic fallback works.
* Structured output is parsed safely.
* Failures do not break the app.
* Prompt version and model are stored.

---

## 12. Phase 10 — Ticket Drafts

### Task 10.1 — Ticket Draft Backend

#### Goal

Generate Jira-style ticket drafts.

#### Cline Prompt

```text
Implement ticket draft generation.

Add endpoint:

POST /api/issues/{issue_id}/tickets/draft

The endpoint should:

1. Load the issue.
2. Load or generate a remediation plan if needed.
3. Generate a Jira-style ticket draft.
4. Store the ticket draft with status "draft".
5. Return the draft.

Ticket draft should include:

- title
- body
- severity
- WCAG mapping
- affected URL if available
- affected selector
- actual result
- expected result
- recommended fix
- validation steps

Do not call Jira in this task.

Do not create an external issue in this task.
```

#### Acceptance Criteria

* Ticket draft endpoint exists.
* Draft is stored.
* Draft body is useful.
* No Jira external call occurs.

---

### Task 10.2 — Ticket Draft UI

#### Goal

Review/edit ticket draft.

#### Cline Prompt

```text
Implement ticket draft UI.

From the issue detail page, the user should be able to click "Generate ticket draft."

Then display a ticket draft editor with:

- title
- body
- status
- created date

The title and body should be editable in the UI if the backend supports updates. If update endpoint does not exist yet, show the fields as read-only and note that editing is planned.

Do not create external Jira issues in this task.
```

#### Acceptance Criteria

* User can generate ticket draft.
* Draft displays.
* No external Jira issue is created.
* UI makes draft/review status clear.

---

### Task 10.3 — Stub Jira Approval Flow

#### Goal

Add approval boundary before Jira integration.

#### Cline Prompt

```text
Implement a stub Jira approval flow.

Add endpoint:

POST /api/tickets/{ticket_id}/create

For now, do not call Jira.

Instead:

1. Validate that the ticket exists.
2. Mark it as created.
3. Store a fake external_ticket_id such as "STUB-123".
4. Store a fake ticket_url.
5. Return the updated ticket.

Clearly label this as a stub in code comments and UI.

This task exists to prove the approval boundary before adding real Jira integration.
```

#### Acceptance Criteria

* Approval endpoint exists.
* No real Jira call occurs.
* Ticket status changes only after approval endpoint is called.
* Stub status is clearly labeled.

---

### Task 10.4 — Real Jira Integration

#### Goal

Create Jira issue after approval.

#### Cline Prompt

```text
Replace or extend the stub Jira approval flow with a real Jira integration.

Requirements:

- Use JIRA_BASE_URL, JIRA_EMAIL, JIRA_API_TOKEN, and JIRA_PROJECT_KEY from environment variables.
- Do not hardcode credentials.
- Keep Jira API logic in apps/api/app/integrations/jira_client.py.
- Only create Jira issue when POST /api/tickets/{ticket_id}/create is called.
- If credentials are missing, return a clear error.
- Store external_ticket_id and ticket_url.
- Preserve the ability to run in stub mode for demos if credentials are not configured.

Do not create Jira issues automatically during scan or draft generation.
```

#### Acceptance Criteria

* Real Jira creation works when configured.
* Stub/demo mode still possible.
* Missing credentials handled cleanly.
* External issue is only created after approval.

---

## 13. Phase 11 — PR Drafts

### Task 11.1 — PR Draft Backend

#### Goal

Generate GitHub-style PR drafts.

#### Cline Prompt

```text
Implement PR draft generation.

Add endpoint:

POST /api/issues/{issue_id}/pull-requests/draft

The endpoint should:

1. Load the issue.
2. Verify issue.pr_eligible is true.
3. Load or generate remediation plan if needed.
4. Generate a PR draft with:
   - repo
   - branch_name
   - title
   - body
   - diff_summary
   - patch if available
   - status draft
5. Store and return the PR draft.

Do not call GitHub in this task.

If issue.pr_eligible is false, return a clear error explaining that this issue is ticket-only.
```

#### Acceptance Criteria

* PR draft endpoint exists.
* Only PR-eligible issues can generate PR drafts.
* Draft is stored.
* No GitHub call occurs.

---

### Task 11.2 — Safe Patch Generator

#### Goal

Generate simple patch suggestions for safe patterns.

#### Cline Prompt

```text
Implement a conservative safe patch generator.

Support only these patterns:

- missing_noopener_noreferrer
- decorative_svg_not_hidden
- missing_accessible_name when the accessible name can be inferred with high confidence
- new_window_warning_missing when the link text is clear

The generator should take an issue HTML snippet and return:

- patch text or null
- diff summary
- confidence
- reason if no patch is generated

Do not modify repository files in this task.

Do not call GitHub in this task.

When uncertain, return no patch and explain why.
```

#### Acceptance Criteria

* Safe patch generator exists.
* It returns no patch when uncertain.
* It supports at least two safe patterns.
* It does not modify files.
* It has unit tests.

---

### Task 11.3 — PR Draft UI

#### Goal

Display PR draft and patch.

#### Cline Prompt

```text
Implement PR draft UI.

From the issue detail page, if an issue is PR eligible, allow the user to generate a PR draft.

Display:

- PR title
- branch name
- repo
- PR body
- diff summary
- patch preview
- status
- human-review disclaimer

If the issue is not PR eligible, show that it is ticket-only.

Do not create external GitHub PRs in this task.
```

#### Acceptance Criteria

* PR draft can be generated for eligible issue.
* PR draft displays.
* Patch preview displays if available.
* Human-review disclaimer is visible.
* No GitHub PR is created.

---

### Task 11.4 — Stub GitHub Approval Flow

#### Goal

Add approval boundary before real GitHub integration.

#### Cline Prompt

```text
Implement a stub GitHub PR approval flow.

Add endpoint:

POST /api/pull-requests/{pull_request_id}/create

For now, do not call GitHub.

Instead:

1. Validate that the PR draft exists.
2. Mark it as created.
3. Store a fake pr_url.
4. Return the updated PR record.

Clearly label this as a stub in code comments and UI.

This task exists to prove the approval boundary before adding real GitHub integration.
```

#### Acceptance Criteria

* Approval endpoint exists.
* No real GitHub call occurs.
* PR status changes only after approval endpoint is called.
* Stub behavior is clear.

---

### Task 11.5 — Real GitHub Integration

#### Goal

Create GitHub PR after approval.

#### Cline Prompt

```text
Replace or extend the stub GitHub approval flow with a real GitHub integration.

Requirements:

- Use GITHUB_TOKEN from environment variables.
- Keep GitHub API logic in apps/api/app/integrations/github_client.py.
- Only create GitHub PR when POST /api/pull-requests/{pull_request_id}/create is called.
- If credentials are missing, return a clear error.
- Preserve stub/demo mode if credentials are not configured.
- Create branch.
- Commit generated patch if available and safe.
- Open PR.
- Store pr_url.
- Include this disclaimer in every generated PR body:

"This pull request was generated by AccessAgent and requires human engineering review before merge."

Do not merge PRs.
Do not approve PRs.
Do not deploy code.
Do not create GitHub PRs automatically during scan or draft generation.
```

#### Acceptance Criteria

* Real GitHub PR creation works when configured.
* Stub/demo mode still possible.
* Missing credentials handled cleanly.
* External PR is only created after approval.
* PR body includes disclaimer.
* No merge/deploy behavior exists.

---

## 14. Phase 12 — Evals

### Task 12.1 — Create Eval Cases

#### Goal

Create fixture-based eval cases.

#### Cline Prompt

```text
Create initial eval cases for known accessibility patterns.

Add eval case files under:

fixtures/eval-cases/

Include at least one case each for:

- missing_accessible_name
- missing_alt_text
- missing_form_label
- color_contrast_failure
- heading_structure_issue
- missing_noopener_noreferrer
- decorative_svg_not_hidden
- new_window_warning_missing

Each eval case should include:

- name
- html fixture or fixture path
- expected_issue_type
- expected_pattern
- expected_severity
- expected_wcag if known
- expected_fix_type if applicable

Do not implement the eval runner yet.
```

#### Acceptance Criteria

* Eval cases exist.
* Expected outputs are clear.
* Cases cover key patterns.

---

### Task 12.2 — Eval Runner Backend

#### Goal

Score classification quality.

#### Cline Prompt

```text
Implement an eval runner service.

The eval runner should:

1. Load eval cases.
2. Run issue normalization and pattern classification.
3. Compare actual output to expected output.
4. Calculate:
   - issue type accuracy
   - pattern accuracy
   - severity accuracy
   - PR eligibility accuracy if expected value exists
5. Store an eval run record.
6. Return eval results.

Add endpoint:

POST /api/eval-runs

Do not require AI for evals. Use deterministic logic first.
```

#### Acceptance Criteria

* Eval runner works.
* Metrics are calculated.
* Eval run is stored.
* Deterministic logic can be evaluated.

---

### Task 12.3 — Eval Dashboard UI

#### Goal

Show eval results.

#### Cline Prompt

```text
Implement the eval dashboard.

Create an evals page that shows:

- list of eval runs
- total cases
- issue type accuracy
- pattern accuracy
- severity accuracy
- ticket quality score if available
- patch safety score if available
- model name if available
- prompt version if available
- created timestamp

Add a button to run evals if the backend endpoint exists.

Include loading and error states.
```

#### Acceptance Criteria

* Eval runs display.
* User can trigger eval run if endpoint exists.
* Metrics are readable.
* Empty state works.

---

## 15. Phase 13 — Docker and Local Dev

### Task 13.1 — Docker Compose

#### Goal

Run app locally with Docker Compose.

#### Cline Prompt

```text
Create or update docker-compose.yml for local development.

Include services:

- postgres
- redis
- api
- worker if implemented
- web

The API should connect to Postgres and Redis using environment variables.

The frontend should connect to the API.

If Playwright is used in the API or worker container, make sure browser dependencies are handled appropriately.

Do not include real secrets.

Update README with local run instructions.
```

#### Acceptance Criteria

* Docker Compose file exists.
* Services are defined.
* Environment variables are used.
* README has local setup instructions.

---

### Task 13.2 — Seed Demo Data

#### Goal

Create optional demo seed flow.

#### Cline Prompt

```text
Create an optional demo seed script.

The seed script should create:

- demo project named "Demo Store"
- optional scan record if useful
- optional fixture references if useful

Do not seed fake external Jira or GitHub credentials.

Make the seed script safe to run multiple times.

Update README with seed instructions.
```

#### Acceptance Criteria

* Demo seed script exists.
* Safe to run repeatedly.
* README explains usage.

---

## 16. Phase 14 — Documentation and Portfolio Assets

### Task 14.1 — Architecture Diagram Documentation

#### Goal

Document architecture.

#### Cline Prompt

```text
Create docs/architecture-diagram.md.

Include:

- high-level system diagram using Mermaid
- scan lifecycle diagram
- human-in-the-loop ticket/PR flow
- component responsibilities
- data flow from URL scan to issue dashboard

Do not implement code in this task.
```

#### Acceptance Criteria

* Mermaid diagrams exist.
* Flow is understandable.
* Human approval boundary is clear.

---

### Task 14.2 — Pattern Taxonomy Docs

#### Goal

Create pattern docs.

#### Cline Prompt

```text
Create pattern taxonomy documentation under packages/patterns.

For each initial pattern, create or update a markdown file:

- missing_accessible_name.md
- missing_form_label.md
- missing_alt_text.md
- invalid_aria_attribute.md
- new_window_warning_missing.md
- decorative_svg_not_hidden.md
- missing_noopener_noreferrer.md
- unclear_link_purpose.md
- heading_structure_issue.md
- color_contrast_failure.md

Each file should include:

- Pattern name
- Description
- Common causes
- Detection signals
- WCAG mapping
- Safe fix options
- Unsafe fix options
- Example bad code
- Example good code
- Validation steps
- Auto-PR eligibility

Do not claim that automated remediation guarantees compliance.
```

#### Acceptance Criteria

* Pattern files exist.
* Each file follows same structure.
* PR eligibility is clearly stated.
* Limitations are included.

---

### Task 14.3 — Demo Script

#### Goal

Create a demo script for portfolio/interviews.

#### Cline Prompt

```text
Create docs/demo-script.md.

The demo script should walk through:

1. Create/select Demo Store project.
2. Start scan against broken ecommerce fixture.
3. Review scan summary.
4. Open missing accessible name pattern group.
5. Review issue detail.
6. Generate remediation plan.
7. Generate Jira ticket draft.
8. Approve stub or real Jira creation depending on config.
9. Generate PR draft for safe issue.
10. Review patch and human-review disclaimer.
11. Approve stub or real GitHub PR creation depending on config.
12. Open eval dashboard and show classification quality.

Include a short spoken narrative for each step.

Do not implement code in this task.
```

#### Acceptance Criteria

* Demo script exists.
* Flow is clear.
* Spoken narrative is included.
* Limitations are acknowledged.

---

### Task 14.4 — Portfolio Case Study

#### Goal

Create case study content.

#### Cline Prompt

```text
Create docs/portfolio-case-study.md.

The case study should include:

- Project title
- One-line summary
- Problem
- User/customer context
- Constraints
- System design
- Technical implementation
- AI workflow design
- Human-in-the-loop safety model
- Accessibility limitations
- Evaluation strategy
- Results or expected results
- What I would improve next
- Resume bullets

Tone should be professional and suitable for senior engineer, forward-deployed engineer, and AI engineer applications.
```

#### Acceptance Criteria

* Case study exists.
* It is portfolio-ready.
* It explains business and technical value.
* It does not overclaim compliance.

---

## 17. Recommended First Build Sequence

Use this sequence first:

```text
1. Task 1.1 — Create Monorepo Structure
2. Task 1.2 — Create Root README
3. Task 1.3 — Create Environment Example
4. Task 2.1 — Create FastAPI App Skeleton
5. Task 2.2 — Add Backend Folder Structure
6. Task 2.3 — Add Database Setup
7. Task 3.1 — Create SQLAlchemy Models
8. Task 3.2 — Create Pydantic Schemas
9. Task 5.1 — Create Broken Ecommerce Fixture
10. Task 6.1 — Add Playwright and axe-core Scanner
11. Task 6.2 — Implement Issue Normalizer
12. Task 4.1 — Project CRUD API
13. Task 4.2 — Scan Creation API
14. Task 6.3 — Connect Scanner to Scan Job
15. Task 7.1 — Create Next.js App
16. Task 7.2 — Project UI
17. Task 7.3 — New Scan UI
18. Task 8.1 — Scan Detail Page
19. Task 8.2 — Issue Table
20. Task 8.4 — Issue Detail Page
21. Task 9.1 — Deterministic Remediation Plan Generator
22. Task 10.1 — Ticket Draft Backend
23. Task 11.1 — PR Draft Backend
24. Task 12.1 — Create Eval Cases
25. Task 12.2 — Eval Runner Backend
```

Do not do real Jira or real GitHub integration until the scanner, dashboard, remediation plans, and drafts work locally.

---

## 18. Minimum Impressive MVP

The minimum impressive MVP is not the full product.

The minimum impressive MVP is:

```text
A user can scan a broken demo page, see normalized accessibility issues grouped by severity and pattern, open issue details, generate remediation guidance, generate a Jira-style ticket draft, and generate a PR-style draft for a safe issue.
```

This is enough to show:

* browser automation
* accessibility engineering
* full-stack product delivery
* AI workflow readiness
* human-in-the-loop design
* production judgment

---

## 19. Things to Avoid

Avoid asking the code agent to:

```text
Build the entire app at once.
```

Avoid building:

```text
Real Jira integration before ticket drafts work.
Real GitHub integration before PR drafts work.
AI classification before deterministic mapping works.
Async workers before synchronous scan flow works.
Enterprise auth before the demo works.
Multi-page crawling before one-page scanning works.
Automatic code merging.
Compliance certification language.
Marketplace features.
```

Avoid accepting code that:

```text
Creates external side effects without approval.
Hardcodes secrets.
Claims to fix all accessibility issues.
Mixes scanner code directly into route handlers.
Uses AI when deterministic mappings would work.
Has no error handling for scan failure.
Cannot be run locally.
```

---

## 20. Final Cline Prompt for MVP Build Kickoff

Use this as your first implementation prompt after adding all four docs.

```text
Read these documents first:

- docs/01-project-brief.md
- docs/02-technical-architecture.md
- docs/03-code-agent-instructions.md
- docs/04-implementation-tasks.md

I want to begin the AccessAgent MVP.

Complete only Task 1.1 from docs/04-implementation-tasks.md: Create Monorepo Structure.

Before editing, inspect the current repo structure and summarize what exists.

Then create the initial monorepo structure exactly as described, preserving any existing files.

Do not implement application logic yet.

After implementation, summarize:

1. Files changed
2. What was implemented
3. How to run or inspect it
4. Any known limitations
```

---

## 21. Second Cline Prompt

Use this after reviewing Task 1.1.

```text
Read these documents first:

- docs/01-project-brief.md
- docs/02-technical-architecture.md
- docs/03-code-agent-instructions.md
- docs/04-implementation-tasks.md

Complete only Task 1.2 from docs/04-implementation-tasks.md: Create Root README.

Do not implement code.

Create or update README.md with the required sections.

Use careful language. Do not claim AccessAgent guarantees WCAG compliance.

After implementation, summarize:

1. Files changed
2. What was implemented
3. How to inspect it
4. Any known limitations
```

---

## 22. Third Cline Prompt

Use this after reviewing Task 1.2.

```text
Read these documents first:

- docs/01-project-brief.md
- docs/02-technical-architecture.md
- docs/03-code-agent-instructions.md
- docs/04-implementation-tasks.md

Complete only Task 1.3 from docs/04-implementation-tasks.md: Create Environment Example.

Do not implement code beyond .env.example.

Do not include real secrets.

After implementation, summarize:

1. Files changed
2. What was implemented
3. How to inspect it
4. Any known limitations
```

---

## 23. Fourth Cline Prompt

Use this after reviewing Task 1.3.

```text
Read these documents first:

- docs/01-project-brief.md
- docs/02-technical-architecture.md
- docs/03-code-agent-instructions.md
- docs/04-implementation-tasks.md

Complete only Task 2.1 from docs/04-implementation-tasks.md: Create FastAPI App Skeleton.

Implement the smallest clean FastAPI app with:

- app/main.py
- app/config.py
- app/database.py
- app/routers/health.py
- pyproject.toml or requirements.txt
- GET /api/health endpoint

Do not implement database models.
Do not implement scanner logic.
Do not implement frontend logic.

After implementation, summarize:

1. Files changed
2. What was implemented
3. How to run or test it
4. Any known limitations
```
