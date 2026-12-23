# Workflow States and Transition Rules

**Version:** 1.0  
**Status:** Proposed  
**Applies to:** Feature Development and Bugfix Investigation

## 1. Purpose

This document defines the official state machines for the OpenCode Engineering Workflows.

It establishes:

- Valid workflow states.
- Allowed state transitions.
- Transition ownership.
- Required deliverables.
- Approval requirements.
- Blocking conditions.
- Error handling.
- Recovery behaviour.

The orchestrator is the only agent authorized to change the overall workflow state.

Specialist agents report their completion status but cannot independently advance the workflow.

## 2. General State Management Rules

Every ticket must contain:

`00-workflow-state.md`

The state document is the authoritative record of workflow progression.

Every state transition must:

1. Validate the current state.
2. Validate the required deliverables.
3. Validate the responsible agent's handover.
4. Verify required approvals.
5. Record the transition reason.
6. Record the timestamp.
7. Update the responsible agent.
8. Record the next expected action.

An invalid transition must be rejected.

The orchestrator must never skip a mandatory stage.

## 3. Feature Workflow States

### CREATED

**Description:** A new feature ticket has been initialized.

**Responsible agent:** Feature Orchestrator

Requirements:

- Ticket directory exists.
- Original request is saved.
- Workflow state is initialized.

Allowed next states:

- ANALYSIS
- REJECTED

### ANALYSIS

**Description:** The Feature Analyser investigates the requirements.

**Responsible agent:** Feature Analyser

Requirements:

- Original request is available.
- Analysis is delegated.
- Required analysis documents are produced.

Expected deliverables:

- `02-analysis.md`
- `03-open-questions.md`
- `04-acceptance-criteria.md`

Allowed next states:

- WAITING_FOR_HUMAN
- ARCHITECTURE
- BLOCKED

The transition to ARCHITECTURE requires validated analysis and no unresolved mandatory business questions.

### WAITING_FOR_HUMAN

**Description:** Human input is required before progression.

**Responsible agent:** Feature Orchestrator

Possible reasons:

- Mandatory requirements questions.
- Ambiguous business decisions.
- Proposed business requirement changes.
- Unresolved scope decisions.

Required information:

- Outstanding questions.
- Reason for escalation.
- Available options.
- Relevant supporting documents.

Allowed next states:

- ANALYSIS
- ARCHITECTURE
- DEVELOPMENT
- DEVELOPER_CORRECTION
- REJECTED
- BLOCKED

The next state depends on the human's response.

DEVELOPMENT and DEVELOPER_CORRECTION are allowed only when the workflow was paused from development, correction or testing, and the approved plan is unchanged. If scope or architecture changes, return to ARCHITECTURE and obtain a new approval.

The orchestrator must record the human's answers and decisions.

### ARCHITECTURE

**Description:** The Feature Architect develops the technical solution.

**Responsible agent:** Feature Architect

Expected deliverables:

- `05-architecture.md`
- `06-implementation-plan.md`
- `07-updated-requirements.md`

Requirements:

- Analysis is validated.
- Mandatory questions are resolved.
- Architecture is documented.
- Technical risks are identified.
- Implementation scope is defined.

Allowed next states:

- WAITING_FOR_HUMAN
- WAITING_FOR_IMPLEMENTATION_APPROVAL
- BLOCKED

### WAITING_FOR_IMPLEMENTATION_APPROVAL

**Description:** The architecture and implementation plan are ready for human approval.

**Responsible agent:** Feature Orchestrator

Required documents:

- Analysis.
- Acceptance criteria.
- Architecture.
- Implementation plan.
- Updated requirements.
- Risk assessment.

Human decisions:

- APPROVE
- REQUEST_CHANGES
- REJECT

Allowed next states:

- DEVELOPMENT
- ARCHITECTURE
- ANALYSIS
- REJECTED
- BLOCKED

Development must not begin without explicit APPROVE.

REQUEST_CHANGES returns the work to architecture or analysis, depending on the nature of the changes.

### DEVELOPMENT

**Description:** The approved feature is being implemented.

**Responsible agent:** Feature Developer

Required conditions:

- Human approval is recorded.
- Implementation scope is approved.
- Required documents are available.

Expected deliverables:

- `08-implementation-report.md`
- `09-changed-files.md`
- `10-test-results.md`

Allowed next states:

- TESTING
- WAITING_FOR_HUMAN
- BLOCKED

If the developer discovers a significant requirement or architecture change, implementation of the affected scope must stop.

### TESTING

**Description:** The Feature Tester independently evaluates the implementation.

**Responsible agent:** Feature Tester

Expected deliverables:

- `11-functional-review.md`
- `12-security-review.md`
- `13-final-verdict.md`

Allowed next states:

- READY_FOR_REVIEW
- DEVELOPER_CORRECTION
- WAITING_FOR_HUMAN
- BLOCKED

Transition conditions:

PASS:

- All mandatory acceptance criteria are met.
- No blocking defects remain.

CONDITIONAL_PASS:

- Mandatory requirements are satisfied.
- Remaining limitations are documented.
- No blocking defects remain.

FAIL:

- One or more mandatory requirements are not met.
- Blocking defects remain.

FAIL transitions to DEVELOPER_CORRECTION. After two correction cycles, FAIL transitions to WAITING_FOR_HUMAN instead.

### DEVELOPER_CORRECTION

**Description:** The developer addresses findings from the tester.

**Responsible agent:** Feature Developer

Requirements:

- Tester findings are available.
- Correction scope is documented.
- Correction cycle is recorded.

Maximum automatic correction cycles: TWO.

Allowed next states:

- TESTING
- WAITING_FOR_HUMAN
- BLOCKED

After two unsuccessful correction cycles, the orchestrator must escalate to the human.

A correction involving a significant scope or architecture change requires renewed approval.

### READY_FOR_REVIEW

**Description:** Implementation and independent testing are complete.

**Responsible agent:** Feature Orchestrator

Required deliverables:

- All analysis documents.
- All architecture documents.
- Implementation report.
- Changed files.
- Test results.
- Functional review.
- Security review.
- Final verdict.
- Final summary (`14-final-summary.md`).

The orchestrator prepares the final human review.

Allowed next states:

- COMPLETED
- DEVELOPMENT
- REJECTED
- BLOCKED

Returning to DEVELOPMENT requires a documented reason and appropriate authorization.

### COMPLETED

**Description:** The human has explicitly accepted the feature implementation.

This is a terminal state.

Requirements:

- Final review completed.
- Human acceptance recorded.
- Final workflow report available.

No agent may independently mark a feature COMPLETED.

### BLOCKED

**Description:** Progression is temporarily impossible.

Examples:

- Missing access.
- Missing dependencies.
- Technical environment failure.
- Unavailable required information.

Required information:

- Blocker description.
- Impact.
- Responsible party.
- Recommended resolution.

This is a paused state, not necessarily a terminal state.

Allowed next states:

- The state recorded in `resume_state` when the workflow was blocked.
- REJECTED

Leaving BLOCKED never satisfies an approval gate.

### REJECTED

**Description:** The human has explicitly rejected or cancelled the feature request.

This is a terminal state.

The rejection reason must be documented.

---

## 4. Bugfix Workflow States

### CREATED

A new bugfix ticket has been initialized.

Responsible agent: Bugfix Orchestrator.

Requirements:

- Ticket directory exists.
- Original report is saved.
- Workflow state is initialized.

Allowed next states:

- INVESTIGATION
- REJECTED

### INVESTIGATION

The Bugfix Analyst investigates the reported defect.

Expected deliverables:

- `02-investigation.md`
- `03-root-cause.md`
- `04-evidence.md`

Allowed next states:

- ROOT_CAUSE_ANALYSIS
- FURTHER_INVESTIGATION
- WAITING_FOR_HUMAN
- BLOCKED

### ROOT_CAUSE_ANALYSIS

The Bugfix Architect independently evaluates the investigation.

Requirements:

- Analyst findings are available.
- Supporting evidence exists.
- Root cause confidence is documented.

Allowed next states:

- ARCHITECTURE_REVIEW
- FURTHER_INVESTIGATION
- BLOCKED

### ARCHITECTURE_REVIEW

The Bugfix Architect evaluates the technical fix options.

Expected deliverables:

- `05-fix-recommendation.md`
- `06-risk-assessment.md`
- `07-test-recommendations.md`

Allowed next states:

- READY_FOR_REVIEW
- FURTHER_INVESTIGATION
- BLOCKED

### FURTHER_INVESTIGATION

Additional evidence or clarification is required.

Responsible agent: Bugfix Orchestrator.

Requirements:

- Missing information is documented.
- Additional investigation tasks are defined.
- The next responsible agent is identified.

Allowed next states:

- INVESTIGATION
- WAITING_FOR_HUMAN
- BLOCKED
- REJECTED

### WAITING_FOR_HUMAN

Human input is required.

Examples:

- Missing reproduction information.
- Missing business context.
- Decision between alternative approaches.
- Authorization for additional investigation.

Allowed next states:

- INVESTIGATION
- ARCHITECTURE_REVIEW
- READY_FOR_REVIEW
- REJECTED
- BLOCKED

### READY_FOR_REVIEW

The investigation and fix recommendation are complete.

Required deliverables:

- Original report.
- Investigation.
- Root-cause analysis.
- Evidence.
- Fix recommendation.
- Risk assessment.
- Test recommendations.
- Final report.

If the investigation is inconclusive, the fix recommendation, risk assessment and test recommendations are optional. The final report must state what was checked and which evidence is missing.

The human reviews the findings.

Allowed next states:

- COMPLETED
- ARCHITECTURE_REVIEW
- FURTHER_INVESTIGATION
- REJECTED
- BLOCKED

ARCHITECTURE_REVIEW is used when the human requests an alternative solution. Closing without a fix is COMPLETED with that decision recorded.

### COMPLETED

The human has reviewed the investigation and recorded the outcome.

The investigation is considered complete.

No source code modification is required.

This is a terminal state.

### BLOCKED

The investigation cannot continue.

The blocker must be documented.

This is a paused state.

Allowed next states:

- The state recorded in `resume_state` when the workflow was blocked.
- REJECTED

### REJECTED

The human has explicitly cancelled or rejected the investigation.

This is a terminal state.

---

## 5. State Transition Ownership

Only the corresponding orchestrator may change the workflow state.

|Transition action|Authorized agent|
|---|---|
|Feature state changes|Feature Orchestrator|
|Bugfix state changes|Bugfix Orchestrator|
|Specialist completion report|Assigned specialist|
|Human approval|Human|
|Human rejection|Human|

Specialists may recommend a transition but must never modify the overall workflow state.

Human decisions must be recorded by the orchestrator.

## 6. Mandatory Approval Rules

The following transitions require explicit human approval:

### Feature Development

- WAITING_FOR_IMPLEMENTATION_APPROVAL → DEVELOPMENT
- READY_FOR_REVIEW → COMPLETED

Additional human input is required when mandatory business questions or scope changes arise.

### Bugfix Investigation

- READY_FOR_REVIEW → COMPLETED requires human acceptance of the investigation outcome.

The human may accept a recommendation without authorizing its implementation.

A bugfix investigation must never automatically start a code modification.

## 7. Transition Validation

Before changing state, the orchestrator must validate:

### Document Validation

- Required documents exist.
- Documents contain the required sections.
- Deliverables belong to the correct ticket.
- Previous documents have not been silently overwritten.
- Specialist handover is complete.

### Approval Validation

- Required human approval exists.
- Approval relates to the current version of the implementation plan.
- No significant unapproved scope changes exist.

### Execution Validation

- Required tests have been executed.
- Blocking findings are resolved.
- Current workflow state permits the transition.

If validation fails, the transition must not occur.

## 8. Workflow State Document Format

Every ticket must use a consistent state document.

Example:

yaml

```
ticket:
  id: FEATURE-123
  type: feature
  created: "2026-12-22"
  updated: "2026-12-22"

workflow:
  state: ANALYSIS
  previous_state: CREATED
  responsible_agent: feature/feature-analyser

  completed_stages:
    - CREATED

  pending_stages:
    - ANALYSIS
    - ARCHITECTURE
    - DEVELOPMENT
    - TESTING
    - READY_FOR_REVIEW

  pending_approval: null

  resume_state: null

  approvals: []

  correction_cycles: 0

  blockers: []

  last_completed_deliverable:
    - 01-original-request.md

  last_transition:
    from: CREATED
    to: ANALYSIS
    reason: "Ticket initialized"
    timestamp: "2026-12-22T10:00:00Z"
```

Each human decision is appended to `approvals`:

yaml

```
- gate: implementation_plan
  decision: APPROVE
  plan_version: 1
  human_response: "Exact answer from the human"
  date: "2026-12-22"
```

An approval is valid only for the recorded plan version.

Use a full timestamp when the time is known. Otherwise record the date only.

The example values must be replaced with actual ticket data.

The orchestrator must preserve valid YAML syntax.

## 9. Transition History

Every transition must be recorded.

Example:

yaml

```
transition_history:
  - from: CREATED
    to: ANALYSIS
    agent: feature/feature-orchestrator
    reason: "Initial analysis started"
    timestamp: "2026-12-22T10:00:00Z"

  - from: ANALYSIS
    to: WAITING_FOR_HUMAN
    agent: feature/feature-orchestrator
    reason: "Mandatory business clarification required"
    timestamp: "2026-12-22T11:00:00Z"
```

History must be append-only.

Previous transition records must not be deleted or rewritten.

## 10. Error Handling

If a specialist fails:

1. The orchestrator records the failure.
2. Existing deliverables are inspected.
3. The failure reason is documented.
4. The orchestrator determines whether retry is safe.
5. A retry or escalation is initiated.
6. Workflow state is updated accordingly.

A specialist must never be treated as successful solely because its execution session ended.

Repeated failures must be escalated.

## 11. Recovery and Resume

When a workflow resumes:

1. Read the current state.
2. Validate the previous transition.
3. Inspect required deliverables.
4. Verify approval records.
5. Check pending questions.
6. Check outstanding blockers.
7. Determine whether the current state is still valid.
8. Resume only from the last verified state.

If the state document conflicts with actual deliverables, the orchestrator must stop and reconcile the discrepancy.

The original request must remain immutable.

## 12. Concurrent Execution

The initial implementation uses sequential agent execution.

Two agents must not simultaneously modify the same ticket documents.

Independent read-only investigations may be considered for parallel execution in a future version.

The orchestrator remains responsible for combining and validating results.

## 13. Fundamental State Management Rules

1. Only orchestrators advance workflow states.
2. Specialists report completion, not workflow progression.
3. Every transition requires validation.
4. Every transition is documented.
5. Human approval cannot be inferred.
6. Invalid transitions are rejected.
7. Previous state history is preserved.
8. Interrupted workflows must be recoverable.
9. Blocking conditions must be explicit.
10. No workflow may bypass mandatory approval gates.

## 14. Final Principle

A workflow state represents verified progress, not an agent's intention or claim.

The orchestrator may advance only when the required evidence, deliverables and approvals exist.