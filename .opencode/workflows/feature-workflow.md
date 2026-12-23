# Feature Development Workflow

**Version:** 1.0  
**Status:** Active  
**Workflow Owner:** Feature Orchestrator  
**Applies to:** All feature development tickets

## 1. Purpose

This workflow defines the complete lifecycle of a feature request, from initial requirements analysis through implementation, testing and final human approval.

The Feature Orchestrator coordinates specialized agents and ensures that every stage produces verifiable documentation.

The workflow is designed around three principles:

- Autonomous execution wherever possible.
- Explicit human approval at important decision points.
- Persistent documentation as the source of truth.

The workflow must never silently make business decisions or bypass approval gates.

## 2. Workflow Participants

### Feature Orchestrator

Responsible for:

- Creating and managing feature tickets.
- Coordinating specialist agents.
- Maintaining workflow state.
- Validating deliverables.
- Managing approval checkpoints.
- Handling blockers and escalations.
- Preparing the final report.

The orchestrator must not implement source code.

### Feature Analyser

Responsible for:

- Understanding the original request.
- Analysing requirements.
- Identifying ambiguities.
- Identifying missing information.
- Analysing dependencies.
- Defining acceptance criteria.
- Identifying functional and non-functional requirements.

Must not modify source code.

### Feature Architect

Responsible for:

- Analysing existing architecture.
- Identifying affected components.
- Evaluating technical approaches.
- Identifying architectural risks.
- Defining the implementation strategy.
- Preparing an implementation plan.

Must not modify source code.

### Feature Developer

Responsible for:

- Implementing approved requirements.
- Following architectural decisions.
- Creating or updating tests.
- Documenting modifications.
- Reporting implementation deviations.

May modify source code only within the approved scope.

### Feature Tester

Responsible for:

- Independently verifying acceptance criteria.
- Testing functional behaviour.
- Checking regressions.
- Reviewing security aspects.
- Identifying implementation defects.
- Producing a final quality verdict.

Must not modify source code.

## 3. Workflow Initialization

The workflow starts when the user submits a feature request.

The orchestrator must:

1. Identify the ticket number or request one if necessary.
2. Create the ticket directory.
3. Save the original request.
4. Create the initial workflow state.
5. Assign the ticket status CREATED.
6. Start the Feature Analyser.

Example:

text

```
tickets/features/FEATURE-123/
    00-workflow-state.md
    01-original-request.md
```

The original request must remain immutable.

## 4. Stage 1: Requirements Analysis

**Responsible agent:** Feature Analyser

### Input

- Original feature request.
- Existing project documentation.
- Relevant source code.
- Existing architectural information.

### Tasks

The analyser must:

1. Understand the business objective.
2. Identify functional requirements.
3. Identify non-functional requirements.
4. Identify ambiguities and contradictions.
5. Identify missing information.
6. Identify dependencies.
7. Identify potential technical constraints.
8. Identify security and privacy implications.
9. Define measurable acceptance criteria.
10. Evaluate whether the request is sufficiently clear.

### Required deliverables

text

```
02-analysis.md
03-open-questions.md
04-acceptance-criteria.md
```

### Completion criteria

The analyser must provide an explicit assessment:

- READY_FOR_ARCHITECTURE
- BLOCKED_BY_QUESTIONS
- INSUFFICIENT_INFORMATION

### Orchestrator decision

If the analysis is complete and no mandatory questions remain, continue automatically.

If mandatory questions remain, pause the workflow and present them to the human.

The orchestrator must document the answers before continuing.

No business assumptions may be silently converted into approved requirements.

## 5. Stage 2: Architecture Design

**Responsible agent:** Feature Architect

### Input

- Original request.
- Requirements analysis.
- Resolved open questions.
- Acceptance criteria.
- Existing project architecture.

### Tasks

The architect must:

1. Analyse the existing architecture.
2. Identify affected components and modules.
3. Identify existing functionality that can be reused.
4. Evaluate implementation alternatives.
5. Recommend an architectural solution.
6. Identify dependencies.
7. Identify technical risks.
8. Consider security and maintainability.
9. Prepare an implementation plan.
10. Identify requirements that need refinement.

### Required deliverables

text

```
05-architecture.md
06-implementation-plan.md
07-updated-requirements.md
```

### Requirements changes

The architect may propose refinements.

However:

- Original requirements must remain unchanged.
- Every modification must be documented.
- Changes to business requirements require human approval.
- Technical refinements must be justified.
- Unresolved requirements must be escalated.

### Completion criteria

The architect must explicitly report:

- ARCHITECTURE_READY
- BLOCKED
- REQUIRES_REQUIREMENT_CHANGES

## 6. Human Approval Gate 1: Requirements

Before implementation planning is approved, the orchestrator must ensure that mandatory business questions have been resolved.

The user must explicitly approve any proposed business requirement changes.

Approval and decisions must be recorded in the ticket.

The workflow cannot proceed with unresolved mandatory requirements.

## 7. Human Approval Gate 2: Implementation Plan

After architecture is completed, the orchestrator presents a consolidated implementation proposal.

The user must be able to review:

- Original requirements.
- Analysis.
- Acceptance criteria.
- Architectural decisions.
- Implementation plan.
- Risks.
- Remaining questions.

The user must explicitly choose to:

- APPROVE: Allow development to start.
- REQUEST_CHANGES: Return the proposal for revision.
- REJECT: Stop the workflow.

Approval must be recorded in the ticket.

The developer must not start implementation without this approval.

## 8. Stage 3: Development

**Responsible agent:** Feature Developer

**Permission:** Source code modifications allowed within the approved scope.

### Input

- Original request.
- Completed analysis.
- Resolved questions.
- Approved architecture.
- Approved implementation plan.
- Acceptance criteria.
- Human approval record.

### Tasks

The developer must:

1. Read all required ticket documents.
2. Verify the approved implementation scope.
3. Inspect the relevant source code.
4. Implement the feature.
5. Follow existing coding conventions.
6. Avoid unnecessary refactoring.
7. Add or update relevant tests.
8. Document deviations.
9. Report all changed files.
10. Provide test execution results.

### Required deliverables

text

```
08-implementation-report.md
09-changed-files.md
10-test-results.md
```

### Important restrictions

The developer must not:

- Change business requirements independently.
- Introduce unapproved architectural changes.
- Modify unrelated functionality without justification.
- Commit, push or merge changes.
- Create a pull request automatically.

If a new requirement or significant architectural issue appears, the developer must stop the affected work and escalate it.

### Completion criteria

The developer reports one of:

- IMPLEMENTATION_COMPLETED
- IMPLEMENTATION_BLOCKED
- REQUIRES_SCOPE_CHANGE

## 9. Stage 4: Testing and Security Review

**Responsible agent:** Feature Tester

The tester must independently review the implementation.

The tester must not simply trust the developer's test results.

### Input

- Original request.
- Approved requirements.
- Acceptance criteria.
- Architecture.
- Implementation report.
- Changed files.
- Test results.
- Relevant source code.

### Functional verification

The tester must:

1. Verify every acceptance criterion.
2. Execute relevant tests.
3. Check expected functionality.
4. Test relevant edge cases.
5. Check error handling.
6. Check regressions.
7. Identify missing test coverage.

### Security review

The tester must assess relevant security concerns, including:

- Authentication.
- Authorization.
- Input validation.
- Data exposure.
- Sensitive information handling.
- Injection risks.
- Dependency vulnerabilities.
- Configuration risks.
- Logging of sensitive information.
- Relevant security best practices.

The review must be appropriate to the feature's actual risk profile.

### Architecture verification

The tester must also check:

- Whether implementation follows approved architecture.
- Whether scope has changed.
- Whether technical deviations are documented.
- Whether unnecessary complexity was introduced.

### Required deliverables

text

```
11-functional-review.md
12-security-review.md
13-final-verdict.md
```

### Final verdict

The tester must provide one of three results:

**PASS**

All mandatory acceptance criteria have been met and no blocking defects remain.

**CONDITIONAL_PASS**

The feature is functionally acceptable, but explicitly documented minor issues or accepted limitations remain.

**FAIL**

One or more mandatory requirements are not met, or significant defects remain.

Every finding must contain evidence, severity, impact and recommended action.

## 10. Developer Correction Loop

If the tester reports FAIL:

1. The orchestrator reads the complete review.
2. The orchestrator creates a correction task.
3. The developer receives the findings and relevant evidence.
4. The developer implements corrections within the approved scope.
5. The developer updates the implementation report and test results.
6. The tester repeats the relevant verification.

Maximum automatic correction cycles: TWO.

If the implementation still fails after two correction cycles, the orchestrator must pause and escalate the situation to the human.

Significant scope or architecture changes require renewed approval before implementation continues.

A new testing cycle must not overwrite previous review evidence. Repeated reviews use a round suffix, for example `11-functional-review-r2.md`.

## 11. Human Approval Gate 3: Final Review

Once the tester reports PASS or CONDITIONAL_PASS, the orchestrator prepares a final summary.

The summary is saved as `14-final-summary.md`.

The summary must include:

- Original feature request.
- Requirements and acceptance criteria.
- Architecture decisions.
- Implementation summary.
- Changed files.
- Test results.
- Security findings.
- Remaining limitations.
- Final tester verdict.

The user reviews the implementation and decides whether it is ready for a pull request.

The user remains responsible for final acceptance.

The orchestrator must not automatically commit, push, merge or create a pull request.

## 12. Workflow State Management

Every ticket must contain:

text

```
00-workflow-state.md
```

The orchestrator maintains this document.

Possible workflow states:

- CREATED
- ANALYSIS
- WAITING_FOR_HUMAN
- ARCHITECTURE
- WAITING_FOR_IMPLEMENTATION_APPROVAL
- DEVELOPMENT
- TESTING
- DEVELOPER_CORRECTION
- READY_FOR_REVIEW
- BLOCKED
- REJECTED
- COMPLETED

The state document must contain:

- Ticket identifier.
- Current state.
- Current responsible agent.
- Completed stages.
- Pending stages.
- Pending approvals.
- Outstanding questions.
- Correction cycle count.
- Last completed deliverable.
- Last workflow update.

Every transition must be documented.

## 13. Workflow Recovery

The workflow must be resumable after interruption.

When restarting, the orchestrator must:

1. Read the workflow state.
2. Read the original request.
3. Inspect all existing deliverables.
4. Verify the last completed stage.
5. Check pending approvals.
6. Identify incomplete or invalid documents.
7. Resume from the last verified state.

The orchestrator must never assume that an agent completed work simply because a session ended or a document exists.

If the documented state and actual deliverables disagree, the workflow must be blocked until the inconsistency is resolved.

## 14. Workflow Completion

A feature workflow can only be marked COMPLETED after explicit human acceptance.

The orchestrator must produce a final summary and record the human decision.

The implementation and all ticket documentation must remain available for future reference.

## 15. Fundamental Rules

1. Original requirements are immutable.
2. Human approval is mandatory at defined gates.
3. Agents communicate through ticket documents.
4. Every stage must produce verifiable deliverables.
5. The orchestrator validates before delegating.
6. The developer works only within approved scope.
7. Testing must be independent.
8. Security review is mandatory.
9. Failed testing triggers a documented correction loop.
10. No automatic Git commits, pushes, merges or pull requests.
11. Workflows must be resumable.
12. Human decisions are authoritative.

**Final principle:**

The Feature Orchestrator coordinates the process, specialist agents execute their responsibilities, and the human retains control over requirements, architectural approval and final acceptance.