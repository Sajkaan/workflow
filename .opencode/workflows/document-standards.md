# Agent Documentation Standards

**Version:** 1.0  
**Status:** Active  
**Applies to:** All Feature and Bugfix workflows

## 1. Purpose

This document defines the mandatory documentation standards for all agents participating in the OpenCode Engineering Workflows.

Agents communicate through structured Markdown documents stored in the corresponding ticket directory.

The ticket directory is the shared source of truth for workflow progress, findings, decisions and deliverables.

Agents must not rely exclusively on conversation history or previous agent sessions.

Every agent must read the relevant ticket documents before starting its assigned task.

## 2. General Principles

All agents must follow these principles:

1. Document all relevant findings and decisions.
2. Keep documents concise, structured and understandable.
3. Distinguish verified facts from assumptions and recommendations.
4. Never invent missing requirements or technical details.
5. Explicitly document uncertainties and open questions.
6. Preserve the original user request without modifications.
7. Do not silently overwrite another agent's conclusions.
8. Reference relevant source files and code locations whenever possible.
9. Identify incomplete investigations and limitations.
10. Communicate blockers to the orchestrator.

## 3. Ticket Directory Structure

Every ticket receives its own directory.

Example:

text

```
tickets/
  features/
    FEATURE-123/
      00-workflow-state.md
      01-original-request.md
      02-analysis.md
      03-open-questions.md
      04-acceptance-criteria.md
      05-architecture.md
      06-implementation-plan.md
      07-updated-requirements.md
      08-implementation-report.md
      09-changed-files.md
      10-test-results.md
      11-functional-review.md
      12-security-review.md
      13-final-verdict.md
      14-final-summary.md

  bugfixes/
    BUG-456/
      00-workflow-state.md
      01-original-report.md
      02-investigation.md
      03-root-cause.md
      04-evidence.md
      05-fix-recommendation.md
      06-risk-assessment.md
      07-test-recommendations.md
      08-final-report.md
```

Agents must only create documents relevant to their assigned workflow stage.

## 4. Document Metadata

Every generated document must start with metadata.

Use this format:

yaml

```
---
ticket: FEATURE-123
document: analysis
author: feature/feature-analyser
created: YYYY-MM-DD
status: completed
outcome: READY_FOR_ARCHITECTURE
version: 1
---
```

Allowed document statuses:

- draft
- in_progress
- completed
- blocked
- needs_review
- superseded

The outcome field contains the agent's completion status, such as `ARCHITECTURE_READY` or `PASS`.

The author field must contain the actual agent identifier.

## 5. Evidence Classification

All findings must be classified into one of the following categories.

### FACT

A conclusion supported by verifiable evidence.

Example:

The authentication middleware does not validate the requested resource identifier.

Include a reference to the relevant source code or other evidence.

### ASSUMPTION

A plausible conclusion that has not yet been verified.

Example:

The reported issue may be related to concurrent database updates.

Assumptions must never be presented as confirmed facts.

### RECOMMENDATION

A proposed action or solution.

Example:

Introduce transaction handling around the database update operation.

Recommendations are not automatically approved decisions.

### OPEN QUESTION

Information that is missing or requires clarification.

Example:

Should the operation be retried automatically when the external service is unavailable?

Every open question must identify who needs to resolve it.

## 6. Open Questions

When an agent identifies an open question, it must document:

- Question ID
- Question
- Why clarification is necessary
- Potential impact
- Recommended answer, if appropriate
- Responsible party
- Current status

Example:

|Field|Value|
|---|---|
|ID|Q-001|
|Question|Should deleted records remain recoverable?|
|Impact|Database architecture and retention policy|
|Recommendation|Support soft deletion|
|Responsible|Human / Product Owner|
|Status|Open|

An agent must not make business decisions on behalf of the user.

The orchestrator must pause at mandatory approval checkpoints when unresolved questions prevent safe progression.

## 7. Source Code References

When referring to existing implementation, provide:

- File path
- Relevant class, method or function
- Line numbers when available
- Explanation of relevance

Example:

`src/services/user-service.ts`

Method: `updateUser()`

Lines: 45–72

Agents should not invent line numbers. If they cannot verify the exact location, they should provide the file and symbol name only.

## 8. Requirements and Acceptance Criteria

Requirements must be individually identifiable.

Use the following identifiers:

- FR-001: Functional requirement
- NFR-001: Non-functional requirement
- SEC-001: Security requirement
- AC-001: Acceptance criterion

Every acceptance criterion must be objectively verifiable.

Example:

**AC-001**

Given an authenticated user, when the user requests their profile, then the system returns the profile associated with their authenticated identity.

Acceptance criteria must not be considered fulfilled merely because the implementation appears correct.

The tester must verify them independently.

## 9. Agent Handover

Every agent completing its task must provide a handover section.

The handover must include:

### Completed work

What has been investigated, decided or implemented?

### Important findings

What should the next agent know?

### Outstanding questions

What remains unresolved?

### Risks and limitations

What could affect the next stage?

### Recommended next action

What should the next agent do?

### Required documents

Which documents must the next agent read?

An agent must not report successful completion when required deliverables are missing.

## 10. Document Modification Rules

- The original request is immutable.
- Agents must not overwrite original user input.
- Agents should not overwrite another agent's documents.
- Corrections to previous findings must be documented.
- Superseded documents must remain available for traceability.
- Updated requirements must reference the original requirement identifiers.
- Decisions requiring human approval must record the approval status.

When a document needs revision, preserve the original content where practical and clearly document the changes.

## 11. Quality Standards

Before marking a document as completed, the responsible agent must verify:

- The document contains all required sections.
- Findings are clearly classified.
- Evidence supports factual claims.
- Assumptions are explicitly identified.
- Open questions are documented.
- Relevant source references are included.
- The next agent has enough information to proceed.

If information is incomplete, the document must identify the limitation rather than presenting an unsupported conclusion.

## 12. Security and Confidentiality

Agents must not unnecessarily include:

- Passwords
- API keys
- Access tokens
- Private credentials
- Personal information
- Production secrets

Sensitive values must be redacted.

Security findings should describe the issue, impact and recommended mitigation without exposing secrets in ticket documentation.

## 13. Final Principle

The ticket documentation is the shared source of truth.

Every agent is responsible for producing work that another agent or a human developer can independently understand, verify and continue.

No agent may treat its own conclusions as approved merely because a previous agent suggested them.

Human approval remains authoritative for unresolved business decisions and final acceptance.