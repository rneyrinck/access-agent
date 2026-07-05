# AccessAgent — Technical Architecture & Implementation Plan

## 1. Architecture Overview

AccessAgent is a full-stack accessibility scanning, triage, and remediation platform.

The system is organized into five major layers:

1. Frontend application
2. Backend API
3. Scanner worker
4. AI service
5. External integrations

The architecture should prioritize clarity, modularity, and extensibility over premature optimization.

The first working milestone is:

> Given a URL, run a Playwright + axe-core scan, store the results, normalize each issue into a structured schema, and display a dashboard grouped by severity and accessibility pattern.

Do not build Jira, GitHub, or advanced AI patching before the scanner and issue dashboard work correctly.

---

## 2. Recommended Tech Stack

### Frontend

Use:

* React
* Next.js
* TypeScript
* Tailwind CSS
* shadcn/ui or a simple component library
* TanStack Query or equivalent for API state
* Zod for frontend validation if needed

Frontend responsibilities:

* Project management UI
* URL scan form
* Scan status view
* Scan results dashboard
* Issue detail pages
* Ticket draft review
* PR draft review
* Eval dashboard

### Backend API

Use:

* FastAPI
* Python
* Pydantic
* SQLAlchemy or SQLModel
* Alembic migrations
* PostgreSQL
* Redis for queueing
* Celery, RQ, or Dramatiq for background jobs

Backend responsibilities:

* REST API
* Project CRUD
* Scan orchestration
* Issue persistence
* Issue normalization
* AI service calls
* Ticket draft generation
* PR draft generation
* Jira integration
* GitHub integration

### Scanner Worker

Use:

* Python worker process
* Playwright
* axe-core injected into browser context
* BeautifulSoup or lxml only if needed for parsing snippets

Scanner responsibilities:

* Load page URL
* Wait for page readiness
* Inject axe-core
* Run accessibility scan
* Capture screenshot
* Capture page metadata
* Capture relevant DOM snippets
* Capture focusable element data where possible
* Return raw and normalized scan data to backend

### AI Service

Use:

* OpenAI SDK or Anthropic SDK
* Strict JSON output schemas
* Prompt versioning
* Retry and fallback handling
* Cost/latency logging

AI service responsibilities:

* Classify accessibility issue patterns
* Explain issue impact
* Generate remediation plan
* Draft Jira ticket content
* Draft GitHub PR description
* Suggest code patch only for safe patterns

### External Integrations

Use:

* Jira Cloud REST API
* GitHub REST API

Integration responsibilities:

* Create Jira issue after user approval
* Create GitHub branch after user approval
* Commit generated change after user approval
* Create pull request after user approval
* Store external URLs and IDs

---

## 3. Monorepo Structure

Use a monorepo structure.

Recommended structure:

```text
access-agent/
  apps/
    web/
      src/
        app/
        components/
        features/
        lib/
        types/
      package.json
      next.config.js
      tailwind.config.ts

    api/
      app/
        main.py
        config.py
        database.py
        models/
        schemas/
        routers/
        services/
        workers/
        integrations/
        ai/
        scanner/
        utils/
      alembic/
      tests/
      pyproject.toml

  packages/
    shared/
      types/
      schemas/

    patterns/
      missing_accessible_name.md
      missing_form_label.md
      missing_alt_text.md
      invalid_aria_attribute.md
      new_window_warning_missing.md
      decorative_svg_not_hidden.md
      missing_noopener_noreferrer.md
      unclear_link_purpose.md
      heading_structure_issue.md
      color_contrast_failure.md

  fixtures/
    broken-pages/
      ecommerce-product-page/
        index.html
        styles.css
        app.js

    eval-cases/
      missing-accessible-name.json
      new-window-warning.json
      decorative-svg.json

  docs/
    01-project-brief.md
    02-technical-architecture.md
    03-code-agent-instructions.md
    04-implementation-tasks.md

  docker-compose.yml
  README.md
  .env.example
```

---

## 4. Backend Directory Structure

Recommended backend structure:

```text
apps/api/app/
  main.py
  config.py
  database.py

  models/
    project.py
    scan.py
    issue.py
    remediation_plan.py
    ticket.py
    pull_request.py
    eval_case.py
    eval_run.py

  schemas/
    project.py
    scan.py
    issue.py
    remediation_plan.py
    ticket.py
    pull_request.py
    eval.py

  routers/
    projects.py
    scans.py
    issues.py
    remediation.py
    tickets.py
    pull_requests.py
    evals.py

  services/
    scan_service.py
    issue_normalizer.py
    pattern_classifier.py
    remediation_service.py
    ticket_service.py
    pr_service.py
    eval_service.py

  scanner/
    playwright_scanner.py
    axe_runner.py
    dom_capture.py
    screenshot_service.py

  ai/
    client.py
    prompts.py
    schemas.py
    pattern_classifier.py
    remediation_generator.py
    ticket_generator.py
    pr_generator.py

  integrations/
    jira_client.py
    github_client.py

  workers/
    queue.py
    scan_jobs.py

  utils/
    logging.py
    errors.py
    ids.py
```

---

## 5. Frontend Directory Structure

Recommended frontend structure:

```text
apps/web/src/
  app/
    page.tsx
    projects/
      page.tsx
      [projectId]/
        page.tsx
        scans/
          new/
            page.tsx
          [scanId]/
            page.tsx
        issues/
          [issueId]/
            page.tsx
    evals/
      page.tsx

  components/
    layout/
      AppShell.tsx
      Sidebar.tsx
      Header.tsx

    ui/
      Button.tsx
      Card.tsx
      Badge.tsx
      Table.tsx
      Tabs.tsx
      Dialog.tsx

  features/
    projects/
      ProjectList.tsx
      ProjectForm.tsx

    scans/
      NewScanForm.tsx
      ScanStatusCard.tsx
      ScanSummaryCards.tsx
      IssueSeverityChart.tsx
      IssuePatternBreakdown.tsx
      IssueTable.tsx

    issues/
      IssueDetailHeader.tsx
      IssueMetadataPanel.tsx
      HtmlSnippetViewer.tsx
      RemediationPlanPanel.tsx
      ValidationChecklist.tsx

    tickets/
      TicketDraftEditor.tsx
      TicketApprovalDialog.tsx

    pullRequests/
      PrDraftViewer.tsx
      DiffPreview.tsx
      PrApprovalDialog.tsx

    evals/
      EvalRunTable.tsx
      EvalMetricsCards.tsx

  lib/
    api.ts
    routes.ts
    formatters.ts

  types/
    project.ts
    scan.ts
    issue.ts
    remediation.ts
    ticket.ts
    pullRequest.ts
```

---

## 6. Database Schema

Use PostgreSQL.

The following tables are required for the MVP.

### projects

Fields:

```text
id: UUID primary key
name: string
base_url: string nullable
repo_url: string nullable
jira_project_key: string nullable
created_at: datetime
updated_at: datetime
```

Purpose:

Stores a logical website/application being scanned.

---

### scans

Fields:

```text
id: UUID primary key
project_id: UUID foreign key
url: string
status: enum queued | running | completed | failed
scan_mode: string
viewport_width: integer
viewport_height: integer
page_title: string nullable
started_at: datetime nullable
completed_at: datetime nullable
total_issues: integer default 0
critical_count: integer default 0
serious_count: integer default 0
moderate_count: integer default 0
minor_count: integer default 0
raw_result_json: jsonb nullable
screenshot_path: string nullable
error_message: text nullable
created_at: datetime
updated_at: datetime
```

Purpose:

Stores each page scan request and result summary.

---

### issues

Fields:

```text
id: UUID primary key
scan_id: UUID foreign key
rule_id: string
source: string
wcag_criteria: jsonb
wcag_level: string nullable
severity: enum critical | serious | moderate | minor
issue_type: string
pattern: string
element_selector: text nullable
html_snippet: text nullable
impact: text nullable
recommendation: text nullable
confidence: float nullable
pr_eligible: boolean default false
manual_review_required: boolean default true
status: enum open | ticket_drafted | ticket_created | pr_drafted | pr_created | resolved | ignored
created_at: datetime
updated_at: datetime
```

Purpose:

Stores normalized accessibility findings.

---

### remediation_plans

Fields:

```text
id: UUID primary key
issue_id: UUID foreign key
summary: text
root_cause: text nullable
recommended_fix: text
code_patch: text nullable
validation_steps: jsonb
risk_level: enum low | medium | high
confidence: float nullable
model_name: string nullable
prompt_version: string nullable
created_at: datetime
updated_at: datetime
```

Purpose:

Stores AI-generated or deterministic remediation guidance.

---

### tickets

Fields:

```text
id: UUID primary key
issue_id: UUID foreign key
provider: enum jira
title: text
body: text
external_ticket_id: string nullable
ticket_url: string nullable
status: enum draft | created | failed
created_at: datetime
updated_at: datetime
```

Purpose:

Stores Jira ticket drafts and created Jira issue references.

---

### pull_requests

Fields:

```text
id: UUID primary key
issue_id: UUID foreign key
provider: enum github
repo: string
branch_name: string
title: text
body: text
diff_summary: text nullable
patch: text nullable
pr_url: string nullable
status: enum draft | created | failed
created_at: datetime
updated_at: datetime
```

Purpose:

Stores GitHub PR drafts and created PR references.

---

### eval_cases

Fields:

```text
id: UUID primary key
name: string
fixture_path: string nullable
html_fixture: text nullable
expected_issue_type: string
expected_pattern: string
expected_severity: string
expected_wcag: jsonb
expected_fix_type: string nullable
created_at: datetime
updated_at: datetime
```

Purpose:

Stores known accessibility examples used to evaluate classification and remediation quality.

---

### eval_runs

Fields:

```text
id: UUID primary key
model_name: string nullable
prompt_version: string nullable
accuracy_issue_type: float nullable
accuracy_pattern: float nullable
accuracy_severity: float nullable
ticket_quality_score: float nullable
patch_safety_score: float nullable
total_cases: integer
notes: text nullable
created_at: datetime
```

Purpose:

Stores metrics from eval runs.

---

## 7. Core API Endpoints

Use REST for the MVP.

### Projects

```text
GET /api/projects
POST /api/projects
GET /api/projects/{project_id}
PATCH /api/projects/{project_id}
DELETE /api/projects/{project_id}
```

### Scans

```text
POST /api/projects/{project_id}/scans
GET /api/projects/{project_id}/scans
GET /api/scans/{scan_id}
GET /api/scans/{scan_id}/issues
POST /api/scans/{scan_id}/rerun
```

### Issues

```text
GET /api/issues/{issue_id}
PATCH /api/issues/{issue_id}
POST /api/issues/{issue_id}/remediation-plan
```

### Tickets

```text
POST /api/issues/{issue_id}/tickets/draft
PATCH /api/tickets/{ticket_id}
POST /api/tickets/{ticket_id}/create
GET /api/tickets/{ticket_id}
```

### Pull Requests

```text
POST /api/issues/{issue_id}/pull-requests/draft
PATCH /api/pull-requests/{pull_request_id}
POST /api/pull-requests/{pull_request_id}/create
GET /api/pull-requests/{pull_request_id}
```

### Evals

```text
GET /api/eval-cases
POST /api/eval-cases
POST /api/eval-runs
GET /api/eval-runs
GET /api/eval-runs/{eval_run_id}
```

---

## 8. Scan Job Lifecycle

A scan should be asynchronous.

### Lifecycle

```text
1. User submits scan request.
2. API creates scan record with status "queued".
3. API enqueues background scan job.
4. Worker marks scan as "running".
5. Worker launches Playwright browser.
6. Worker loads target URL.
7. Worker injects axe-core.
8. Worker runs axe scan.
9. Worker captures screenshot and page metadata.
10. Worker stores raw results.
11. Worker normalizes issues.
12. Worker classifies issue patterns.
13. Worker calculates severity counts.
14. Worker marks scan as "completed".
15. Frontend polls scan endpoint until complete.
```

### Failure Handling

If scan fails:

```text
1. Worker catches exception.
2. Worker stores error message on scan record.
3. Worker marks scan as "failed".
4. Frontend displays failure reason.
5. User can rerun scan.
```

Common scan failures:

* URL unreachable
* Timeout
* SSL issue
* Page requires authentication
* Browser crash
* axe-core injection failure
* Unsupported content type
* Navigation blocked

---

## 9. Scanner Implementation Details

### Playwright Scanner

The scanner should:

1. Launch Chromium in headless mode.
2. Create browser context with requested viewport.
3. Navigate to URL.
4. Wait for network idle or timeout.
5. Inject axe-core script.
6. Execute axe run.
7. Capture screenshot.
8. Extract page title.
9. Extract relevant HTML snippets from axe target selectors.
10. Return structured scan payload.

### axe-core Output

Store raw axe output for debugging.

Normalize violations into issue records.

Important axe fields to preserve:

```text
id
impact
tags
description
help
helpUrl
nodes
nodes.target
nodes.html
nodes.failureSummary
```

### Selector Handling

axe nodes often return target selectors as arrays.

Normalize selector as:

```text
element_selector = first target joined with " "
```

Store the original target array in raw JSON if needed.

### WCAG Mapping

Derive WCAG criteria from axe tags.

Example axe tags may include:

```text
wcag2a
wcag2aa
wcag21aa
wcag22aa
cat.forms
cat.aria
```

The normalizer should map these into:

```text
wcag_criteria: ["4.1.2"]
wcag_level: "A"
```

When exact WCAG criteria cannot be confidently mapped, store tags and mark WCAG criteria as empty or unknown.

---

## 10. Issue Normalization Logic

Create a deterministic normalizer before using AI.

The normalizer should convert raw scanner data into internal issue records.

### Normalization Inputs

```text
axe violation
axe node
scan metadata
DOM snippet
```

### Normalized Output

```text
rule_id
source
wcag_criteria
wcag_level
severity
issue_type
pattern
element_selector
html_snippet
impact
recommendation
confidence
pr_eligible
manual_review_required
```

### Deterministic Rule Mapping

Start with a static mapping.

Example:

```text
axe rule: button-name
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

Use AI only after deterministic mapping exists.

---

## 11. Pattern Classifier

The pattern classifier should run in two layers.

### Layer 1: Deterministic Classifier

Use known axe rule IDs and tags.

This is the default and should cover common cases.

### Layer 2: AI Classifier

Use AI only when:

* Deterministic mapping is unknown
* The rule maps to multiple possible patterns
* The issue needs a better human-readable explanation
* The remediation plan needs more context

AI output must be structured JSON.

Example AI classification schema:

```json
{
  "issue_type": "missing_accessible_name",
  "pattern": "missing_accessible_name",
  "confidence": 0.92,
  "user_impact": "Screen reader users cannot determine the purpose of the button.",
  "root_cause": "The button contains only an SVG icon and has no accessible name.",
  "recommended_fix": "Add a clear aria-label to the button and hide the decorative SVG from assistive technology.",
  "validation_steps": [
    "Focus the button with keyboard navigation.",
    "Confirm a screen reader announces a meaningful button name.",
    "Re-run the axe scan and confirm the button-name violation is resolved."
  ],
  "pr_eligible": true,
  "manual_review_required": true
}
```

---

## 12. Remediation Plan Generation

A remediation plan should be generated for each issue on demand, not necessarily during initial scan.

This avoids excessive model cost.

### Remediation Plan Inputs

```text
issue record
HTML snippet
rule ID
pattern
WCAG criteria
page URL
pattern documentation if available
```

### Remediation Plan Output

```text
summary
root_cause
recommended_fix
validation_steps
risk_level
confidence
code_patch if safe
```

### Risk Levels

Use:

```text
low
medium
high
```

Low-risk examples:

* Add missing `rel="noopener noreferrer"`
* Hide decorative SVG
* Add obvious accessible name when context is clear

Medium-risk examples:

* Add form label
* Add new-window screen-reader text
* Add ARIA state attributes

High-risk examples:

* Rewrite keyboard behavior
* Fix focus trap
* Change heading hierarchy
* Change color contrast
* Add dynamic live-region behavior

---

## 13. Jira Ticket Draft Generation

Ticket drafts should be generated from issue and remediation data.

Ticket draft fields:

```text
title
description
severity
wcag_mapping
affected_url
affected_element
actual_result
expected_result
recommended_fix
validation_steps
```

The ticket draft should be editable before creation.

No Jira issue should be created without explicit user approval.

---

## 14. GitHub PR Draft Generation

PR drafts should only be available when:

```text
issue.pr_eligible == true
```

The PR draft should include:

```text
title
body
branch_name
patch
diff_summary
validation_checklist
risk_note
human_review_disclaimer
```

The system should not merge PRs.

The system should not approve PRs.

The system should not deploy code.

The PR body must clearly state:

```text
This pull request was generated by AccessAgent and requires human engineering review before merge.
```

---

## 15. Code Patch Generation Strategy

For the MVP, do not attempt full repository-wide autonomous editing.

Start with patch suggestions based on HTML snippets and known safe transformations.

### Safe Patch Examples

Add `rel` to target blank link:

```html
<a href="https://example.com" target="_blank">
  Learn more
</a>
```

Becomes:

```html
<a href="https://example.com" target="_blank" rel="noopener noreferrer">
  Learn more
</a>
```

Hide decorative SVG:

```html
<svg class="icon">
```

Becomes:

```html
<svg class="icon" aria-hidden="true" focusable="false">
```

Add accessible name to obvious icon button:

```html
<button class="cart-icon">
  <svg></svg>
</button>
```

Becomes:

```html
<button class="cart-icon" aria-label="View cart">
  <svg aria-hidden="true" focusable="false"></svg>
</button>
```

### Patch Safety Rules

Do not generate a patch if:

* The label cannot be inferred confidently.
* The HTML snippet is incomplete.
* The issue requires design judgment.
* The issue requires state management.
* The issue requires JavaScript behavior changes.
* The issue involves focus trapping.
* The issue involves dynamic announcements.
* The issue involves visual contrast changes.

---

## 16. Environment Variables

Use `.env.example`.

Recommended variables:

```text
DATABASE_URL=
REDIS_URL=

API_BASE_URL=
WEB_BASE_URL=

OPENAI_API_KEY=
ANTHROPIC_API_KEY=
AI_PROVIDER=
AI_MODEL=

JIRA_BASE_URL=
JIRA_EMAIL=
JIRA_API_TOKEN=
JIRA_PROJECT_KEY=

GITHUB_TOKEN=
GITHUB_DEFAULT_OWNER=
GITHUB_DEFAULT_REPO=

SCAN_TIMEOUT_MS=30000
PLAYWRIGHT_HEADLESS=true
SCREENSHOT_STORAGE_PATH=./storage/screenshots
RAW_SCAN_STORAGE_PATH=./storage/raw-scans
```

Do not commit real API keys.

---

## 17. Docker Compose

Use Docker Compose for local development.

Services:

```text
postgres
redis
api
worker
web
```

Optional later:

```text
adminer
```

The scanner worker needs Playwright browser dependencies. Use a Playwright-compatible Docker image if possible.

---

## 18. Testing Strategy

### Backend Tests

Test:

* project CRUD
* scan creation
* issue normalization
* rule-to-pattern mapping
* remediation plan generation
* ticket draft generation
* PR eligibility logic
* API error handling

### Scanner Tests

Test against local fixture pages.

Fixture pages should intentionally include known accessibility issues.

### Frontend Tests

Test:

* scan form validation
* results rendering
* issue filters
* ticket draft editor
* PR draft viewer

### Eval Tests

Create known issue examples and verify:

* issue type classification
* pattern classification
* severity classification
* PR eligibility decision
* remediation recommendation quality

---

## 19. Fixture Pages

Create local broken pages for testing.

Initial fixture:

```text
fixtures/broken-pages/ecommerce-product-page/
```

Include issues like:

* icon-only button without label
* external link with target blank and no new-window warning
* decorative SVG not hidden
* image missing alt text
* form input without label
* low contrast text
* heading order skip
* repeated “Learn more” links
* invalid ARIA attribute

The scanner should be able to run against this fixture locally.

---

## 20. Implementation Order

Build in this order.

### Phase 1: Foundation

1. Create monorepo structure.
2. Set up Docker Compose.
3. Set up PostgreSQL.
4. Set up FastAPI.
5. Set up Next.js frontend.
6. Add shared environment configuration.
7. Add health check endpoints.

### Phase 2: Data Model

1. Create SQLAlchemy models.
2. Create Pydantic schemas.
3. Create Alembic migrations.
4. Add project CRUD.
5. Add scan creation endpoint.
6. Add issue model and endpoints.

### Phase 3: Scanner

1. Add Playwright scanner.
2. Add axe-core injection.
3. Scan local fixture page.
4. Store raw axe results.
5. Normalize axe results into issues.
6. Store normalized issues.
7. Add scan status lifecycle.

### Phase 4: Dashboard

1. Build project dashboard.
2. Build new scan form.
3. Build scan status polling.
4. Build scan results page.
5. Build severity summary cards.
6. Build pattern breakdown.
7. Build issue table.
8. Build issue detail page.

### Phase 5: Pattern Intelligence

1. Add deterministic axe rule mapping.
2. Add pattern taxonomy files.
3. Add AI classification for unknown or ambiguous issues.
4. Add confidence scoring.
5. Add remediation plan generation on demand.

### Phase 6: Ticket Drafts

1. Generate ticket draft from issue.
2. Add ticket draft editor.
3. Store ticket draft.
4. Add approval workflow.
5. Stub Jira creation.
6. Add real Jira integration after stub works.

### Phase 7: PR Drafts

1. Determine PR eligibility.
2. Generate PR draft for safe issue.
3. Add diff preview.
4. Store PR draft.
5. Add approval workflow.
6. Stub GitHub PR creation.
7. Add real GitHub integration after stub works.

### Phase 8: Evals

1. Create eval cases.
2. Add eval runner.
3. Track model and prompt version.
4. Score classification accuracy.
5. Score severity accuracy.
6. Score patch safety.
7. Build eval dashboard.

### Phase 9: Polish

1. Improve README.
2. Add architecture diagram.
3. Add demo script.
4. Add screenshots.
5. Add sample generated ticket.
6. Add sample generated PR.
7. Add limitations section.
8. Add portfolio case study.

---

## 21. Definition of Done for MVP

The MVP is done when:

* The app runs locally with Docker Compose.
* User can create a project.
* User can scan a fixture URL.
* Scanner runs Playwright + axe-core.
* Raw scan results are stored.
* Issues are normalized into database records.
* Dashboard displays issue counts by severity.
* Dashboard displays issue counts by pattern.
* Issue detail page displays scanner data and remediation guidance.
* User can generate a ticket draft.
* User can generate a PR draft for at least one safe issue type.
* No external action occurs without user approval.
* At least five fixture issues are covered.
* At least five backend tests pass.
* README explains setup, architecture, limitations, and demo flow.

---

## 22. Important Engineering Constraints

Follow these constraints throughout implementation:

* Keep scanner logic separate from API route logic.
* Keep AI calls behind service boundaries.
* Keep deterministic classification working without AI.
* Do not require external Jira/GitHub credentials for the basic demo.
* Do not block scan dashboard work on external integrations.
* Do not allow automatic ticket or PR creation without approval.
* Store raw scanner output for debugging.
* Store normalized issue data for dashboard and evals.
* Make issue pattern names consistent across backend, frontend, and docs.
* Prefer small, testable functions over large agentic flows.
* Prefer conservative PR eligibility.
* Clearly label AI-generated content.
* Never claim full accessibility compliance.
