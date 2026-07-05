# AccessAgent — Project Brief & Product Requirements

## 1. Project Overview

AccessAgent is an AI-assisted accessibility triage and remediation platform.

The system scans web pages for accessibility issues, classifies those issues by severity and remediation pattern, generates human-reviewable accessibility tickets, and optionally creates GitHub pull requests with proposed code fixes for low-risk issue types.

This project is intended to demonstrate production-grade full-stack engineering, forward-deployed engineering judgment, AI-assisted workflow design, accessibility domain knowledge, and human-in-the-loop automation.

The product should not claim to fully certify accessibility compliance. Automated scanners only detect a portion of accessibility problems. AccessAgent should position itself as an accessibility QA and remediation assistant that helps engineering teams find, understand, prioritize, and fix accessibility issues faster.

## 2. Product Goal

The core product goal is:

> Given a URL, scan the page, identify accessibility issues, normalize those issues into structured records, group them by severity and remediation pattern, and generate reviewable Jira tickets or GitHub pull requests for human approval.

The system should help engineering teams answer:

* What accessibility issues exist on this page?
* How severe are they?
* What WCAG criteria do they map to?
* What recurring remediation patterns do they belong to?
* Which issues are safe candidates for automated code suggestions?
* What should a human engineer review before creating a ticket or merging a fix?

## 3. Primary User

The primary user is an engineer, accessibility specialist, QA analyst, or forward-deployed engineer responsible for identifying and remediating accessibility defects in web applications.

The user is technical enough to understand HTML, DOM selectors, WCAG references, and pull requests, but the interface should still explain issues clearly.

## 4. Core Workflow

The intended workflow is:

1. User creates or selects a project.
2. User enters a target page URL.
3. User starts an accessibility scan.
4. Backend starts an async scan job.
5. Scanner loads the page with Playwright.
6. Scanner runs axe-core against the page.
7. Scanner captures relevant page context:

   * URL
   * page title
   * viewport
   * screenshot
   * DOM snippets
   * accessibility tree snapshot where possible
   * focusable element metadata where possible
8. Backend normalizes raw scanner findings into structured issue records.
9. AI service classifies each issue into a remediation pattern.
10. Dashboard displays:

* total issue count
* severity breakdown
* WCAG mapping
* issue type
* remediation pattern
* PR eligibility
* manual-review requirement

11. User reviews issue details.
12. User can generate a Jira ticket draft.
13. User can approve ticket creation.
14. User can generate a GitHub PR draft for safe issue types.
15. User can approve PR creation.
16. Human engineer reviews final ticket or PR before merge/deployment.

## 5. MVP Scope

The MVP should focus on page scanning, issue normalization, pattern classification, and ticket/PR draft generation.

The MVP should not attempt to handle every accessibility issue or fully automate complex remediation.

### MVP Features

The MVP must include:

* Project creation
* URL scan form
* Playwright-based page scan
* axe-core scan execution
* Raw scan result storage
* Normalized issue records
* Issue dashboard
* Severity filtering
* Pattern grouping
* Issue detail page
* AI-generated issue summary
* AI-generated remediation plan
* Jira ticket draft generation
* GitHub PR draft generation for safe patterns
* Human approval screen before external actions
* Basic eval fixtures for known accessibility issues

### Non-MVP Features

The MVP should not include:

* Full team authentication
* Paid subscriptions
* Marketplace features
* Browser extension
* Multi-page crawler
* Enterprise permissions model
* Full compliance reporting
* Automatic merge
* Automatic deployment
* Complex visual design remediation
* Screen-reader automation beyond clearly documented limitations

## 6. Supported Accessibility Issue Types

The first version should support a focused set of common accessibility issues.

### High-Priority MVP Issue Types

* Missing accessible name
* Missing form label
* Image missing alt text
* Invalid ARIA attribute
* New-window warning missing
* Decorative SVG not hidden
* Missing `rel="noopener noreferrer"` on `target="_blank"`
* Unclear link purpose
* Heading structure issue
* Color contrast failure

### Later Issue Types

* Focus trap
* Modal focus management
* Missing live-region announcement
* Keyboard-inaccessible custom control
* Hidden focus target
* Incorrect ARIA state synchronization
* Dynamic content announcement failure
* Complex screen-reader behavior issues

## 7. PR Eligibility Rules

The system must be conservative about auto-generating code patches.

The system can suggest GitHub PRs for low-risk, localized changes.

### PR-Eligible in MVP

The following patterns may be eligible for generated PR drafts:

* Add missing `aria-label` to obvious icon-only buttons
* Add `aria-hidden="true"` and `focusable="false"` to decorative SVGs
* Add `rel="noopener noreferrer"` to links with `target="_blank"`
* Add visually hidden “opens in a new window” text to external/new-window links
* Add simple missing label association when the surrounding context is obvious

### Not PR-Eligible in MVP

The following should generate tickets only, not code PRs:

* Color contrast changes
* Heading hierarchy changes
* Complex modal focus issues
* Focus traps
* Dynamic announcements
* Keyboard interaction rewrites
* Ambiguous alt text
* Issues requiring product/design judgment
* Issues requiring manual screen-reader validation

## 8. Human-in-the-Loop Requirement

AccessAgent must not automatically create tickets or pull requests without human approval.

The system may generate drafts, but the user must explicitly approve before:

* Creating a Jira issue
* Creating a GitHub branch
* Creating a GitHub pull request
* Sending generated output to an external system

Generated PRs must clearly state that they were AI-assisted and require human review.

## 9. Severity Model

The system should preserve scanner severity when available, but also support enriched severity reasoning.

Recommended severity categories:

* Critical
* Serious
* Moderate
* Minor

Severity should consider:

* User impact
* WCAG level
* Whether the issue blocks interaction
* Whether the issue affects core page functionality
* Whether assistive technology users are prevented from completing a task
* Whether the issue is cosmetic, structural, or functional

## 10. Pattern Taxonomy

Each issue should be assigned to a remediation pattern.

Initial pattern names:

* `missing_accessible_name`
* `missing_form_label`
* `missing_alt_text`
* `invalid_aria_attribute`
* `new_window_warning_missing`
* `decorative_svg_not_hidden`
* `missing_noopener_noreferrer`
* `unclear_link_purpose`
* `heading_structure_issue`
* `color_contrast_failure`
* `focus_trap`
* `keyboard_inaccessible_control`
* `missing_live_region`
* `hidden_focus_target`
* `invalid_aria_state`

Each pattern should eventually have a documentation file containing:

* Pattern name
* Description
* Common causes
* Detection signals
* WCAG mapping
* Safe fix options
* Unsafe fix options
* Example bad code
* Example good code
* Validation steps
* Auto-PR eligibility

## 11. Main Screens

The frontend should include the following screens.

### Project Dashboard

Purpose:

Show all projects and recent scans.

Should include:

* Project name
* Base URL
* Last scan date
* Last scan issue count
* Severity summary
* Button to start new scan

### New Scan Screen

Purpose:

Allow user to enter a page URL and configure scan options.

Fields:

* Project
* URL
* Viewport
* Scan mode
* Optional authentication notes
* Optional page context

### Scan Results Screen

Purpose:

Show the results of a completed scan.

Should include:

* Total issues
* Severity breakdown
* Pattern breakdown
* WCAG breakdown
* Issue table
* Filters by severity, pattern, WCAG, PR eligibility

### Issue Detail Screen

Purpose:

Show one normalized accessibility issue.

Should include:

* Issue summary
* Raw scanner message
* Severity
* WCAG criteria
* DOM selector
* HTML snippet
* Screenshot if available
* Pattern classification
* AI explanation
* Recommended remediation
* Validation checklist
* Ticket draft button
* PR draft button if eligible

### Ticket Draft Screen

Purpose:

Allow user to review and edit a generated ticket before creation.

Should include:

* Title
* Description
* Severity
* WCAG mapping
* Affected URL
* Reproduction steps
* Expected behavior
* Actual behavior
* Recommended fix
* Validation steps
* Approval button

### PR Draft Screen

Purpose:

Allow user to review a generated code patch before PR creation.

Should include:

* Linked issue
* Proposed branch name
* Files changed
* Diff preview
* PR title
* PR description
* Validation checklist
* Risk note
* Approval button

### Eval Dashboard

Purpose:

Show reliability of AI classification and remediation output.

Should include:

* Eval cases
* Expected pattern
* Actual pattern
* Classification accuracy
* Severity accuracy
* Ticket quality score
* Patch safety score
* Prompt version
* Model used
* Run timestamp

## 12. Integrations

### Jira

The Jira integration should support:

* Preview ticket
* Create issue only after approval
* Store external ticket ID
* Store ticket URL
* Link ticket back to the AccessAgent issue

### GitHub

The GitHub integration should support:

* Connect repository
* Create branch
* Apply generated patch
* Create pull request
* Link pull request back to the AccessAgent issue
* Include AI-assisted review disclaimer in PR body

## 13. Data Capture Requirements

For each scan, store:

* Project ID
* URL
* Scan status
* Started timestamp
* Completed timestamp
* Viewport
* Raw axe-core result
* Normalized issues
* Screenshot path if available
* Page title
* Error logs if scan fails

For each issue, store:

* Scan ID
* Rule ID
* Source
* WCAG criteria
* WCAG level
* Severity
* Issue type
* Pattern
* DOM selector
* HTML snippet
* Impact
* Recommendation
* Confidence
* PR eligibility
* Manual-review requirement
* Status

For each remediation plan, store:

* Issue ID
* Summary
* Root cause
* Recommended fix
* Code patch if applicable
* Validation steps
* Risk level
* Confidence
* Model name
* Prompt version

## 14. AI Usage Boundaries

AI may be used for:

* Pattern classification
* Issue explanation
* Root-cause hypothesis
* Remediation planning
* Ticket drafting
* PR description drafting
* Code patch suggestion for safe patterns
* Validation checklist generation

AI must not be solely trusted for:

* Compliance certification
* Automatic merge decisions
* Legal accessibility conclusions
* Final severity determination without review
* Complex UI behavior fixes
* Visual design decisions
* Screen-reader validation claims

## 15. Success Criteria

The MVP is successful when:

* A user can create a project.
* A user can scan a URL.
* The system displays normalized accessibility issues.
* Issues are grouped by severity and remediation pattern.
* Each issue has a clear detail page.
* AI generates useful remediation explanations.
* User can generate a Jira ticket draft.
* User can generate a PR draft for at least one safe issue pattern.
* External Jira/GitHub actions require human approval.
* The system includes eval fixtures to test classification quality.
* The README clearly explains the product, architecture, limitations, and human-in-the-loop design.

## 16. Demo Scenario

The first demo should use a deliberately broken ecommerce product page.

Demo flow:

1. User opens AccessAgent.
2. User creates project named “Demo Store.”
3. User scans `/fixtures/broken-ecommerce-page`.
4. System finds multiple accessibility issues.
5. Dashboard shows severity and pattern breakdown.
6. User opens “Missing Accessible Names.”
7. System shows affected icon buttons.
8. User generates a Jira ticket draft.
9. User reviews and approves ticket creation.
10. User opens a safe PR-eligible issue.
11. System generates a PR draft.
12. User reviews proposed diff.
13. User approves PR creation.
14. PR includes validation checklist and human-review disclaimer.

## 17. Engineering Priorities

Build in this order:

1. Repo structure
2. Database schema
3. Playwright + axe-core scanner
4. Scan API endpoint
5. Scan results dashboard
6. Issue normalization
7. Pattern classification without AI
8. AI-generated summaries
9. Ticket draft generation
10. PR draft generation
11. Jira integration
12. GitHub integration
13. Eval fixtures
14. Eval dashboard
15. Polish and documentation

Do not build Jira/GitHub integrations before the scanner and issue dashboard work.

Do not build complex AI agents before deterministic scanning and normalization work.

Do not build automatic code patching before the human-review workflow exists.

## 18. Positioning for Portfolio

This project should be described as:

> An AI-assisted accessibility QA and remediation workflow that scans pages, classifies accessibility defects, generates engineering-ready tickets, and creates human-reviewed pull requests for safe fixes.

The project should demonstrate:

* Full-stack engineering
* Accessibility expertise
* Browser automation
* AI workflow design
* Human-in-the-loop automation
* External API integrations
* Production judgment
* Eval-driven AI development
* Forward-deployed engineering instincts
