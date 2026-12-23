# Bugfix Investigation Workflow

**Version:** 1.0  
**Status:** Active  
**Workflow Owner:** Bugfix Orchestrator  
**Applies to:** All bug investigation tickets

## 1. Purpose

This workflow defines how reported software defects are investigated, analysed and documented.

The objective is to identify the actual root cause, evaluate possible solutions and provide a technically sound recommendation.

Unlike the Feature Development Workflow, this workflow does not implement fixes.

All participating agents operate in read-only mode.

The human remains responsible for deciding whether and how a recommended fix should be implemented.

## 2. Workflow Participants

### Bugfix Orchestrator

Responsible for:

- Creating and managing bugfix tickets.
- Coordinating specialist agents.
- Maintaining workflow state.
- Validating deliverables.
- Handling blockers and escalations.
- Preparing the final investigation report.

Must not modify source code.

### Bugfix Analyst

Responsible for:

- Understanding the reported symptoms.
- Investigating relevant source code.
- Analysing logs and stack traces.
- Tracing execution paths.
- Identifying potential root causes.
- Gathering evidence.
- Evaluating reproducibility.
- Identifying affected components.

Must not modify source code.

### Bugfix Architect

Responsible for:

- Independently validating the suspected root cause.
- Evaluating possible technical solutions.
- Comparing alternative approaches.
- Identifying side effects.
- Evaluating architectural implications.
- Assessing security risks.
- Recommending the most appropriate fix.
- Defining recommended verification tests.

Must not modify source code.

## 3. Workflow Initialization

The workflow starts when the user submits a bug report.

The orchestrator must:

1. Identify the ticket number or request one.
2. Create the ticket directory.
3. Save the original bug report.
4. Create the workflow state document.
5. Set the status to CREATED.
6. Start the Bugfix Analyst.

Example:

text

```
tickets/bugfixes/BUG-456/
    00-workflow-state.md
    01-original-report.md
```

The original report must remain immutable.

## 4. Stage 1: Bug Investigation

**Responsible agent:** Bugfix Analyst

### Input

- Original bug report.
- Relevant source code.
- Available logs and stack traces.
- Existing technical documentation.
- Relevant configuration information.

### Tasks

The analyst must:

1. Understand the reported symptoms.
2. Identify expected versus actual behaviour.
3. Identify the affected functionality.
4. Inspect relevant source code.
5. Trace the execution path.
6. Analyse available error messages and logs.
7. Identify possible root causes.
8. Evaluate whether the issue is reproducible.
9. Identify dependencies and affected components.
10. Assess the potential impact.
11. Gather supporting evidence.

The analyst must distinguish between:

- Confirmed root cause.
- Probable root cause.
- Possible contributing factors.
- Unverified hypotheses.

### Investigation methods

The analyst may use:

- Source code inspection.
- Existing logs.
- Stack trace analysis.
- Existing test inspection.
- Safe and non-destructive diagnostic commands.
- Static analysis where available.
- Read-only database or configuration inspection where explicitly permitted.

The analyst must not:

- Modify application code.
- Modify configuration.
- Change database contents.
- Modify production systems.
- Commit or push changes.
- Apply suggested fixes.

### Required deliverables

text

```
02-investigation.md
03-root-cause.md
04-evidence.md
```

### Completion criteria

The analyst must report one of:

- ROOT_CAUSE_IDENTIFIED
- PROBABLE_ROOT_CAUSE
- INVESTIGATION_INCONCLUSIVE
- BLOCKED

An inconclusive investigation must still document what was investigated and what evidence is missing.

## 5. Stage 2: Root Cause Validation and Fix Architecture

**Responsible agent:** Bugfix Architect

### Input

- Original bug report.
- Investigation.
- Root cause analysis.
- Supporting evidence.
- Relevant source code.
- Existing architecture.

### Tasks

The architect must:

1. Review the analyst's findings.
2. Independently validate the suspected root cause.
3. Challenge unsupported assumptions.
4. Identify additional contributing factors.
5. Evaluate possible solutions.
6. Compare alternative fixes.
7. Identify architectural implications.
8. Assess possible regressions.
9. Evaluate security implications.
10. Recommend the smallest appropriate solution.
11. Define a verification strategy.

The architect must not blindly accept the analyst's conclusion.

If the root cause cannot be validated, the architect must explain why.

### Fix evaluation

Each proposed solution should be evaluated according to:

- Technical correctness.
- Complexity.
- Maintainability.
- Performance.
- Security.
- Backwards compatibility.
- Regression risk.
- Implementation effort.

### Required deliverables

text

```
05-fix-recommendation.md
06-risk-assessment.md
07-test-recommendations.md
```

### Completion criteria

The architect must report one of:

- FIX_RECOMMENDED
- MULTIPLE_FIX_OPTIONS
- ROOT_CAUSE_NOT_CONFIRMED
- FURTHER_INVESTIGATION_REQUIRED
- BLOCKED

## 6. Human Review

Once the architect completes the evaluation, the orchestrator prepares a consolidated investigation report.

The user must be able to review:

- Original bug report.
- Observed symptoms.
- Investigation findings.
- Root cause.
- Supporting evidence.
- Proposed solution.
- Alternative solutions.
- Risk assessment.
- Recommended tests.
- Remaining uncertainties.

The user decides whether to:

- ACCEPT_RECOMMENDATION
- REQUEST_FURTHER_INVESTIGATION
- REQUEST_ALTERNATIVE_SOLUTION
- CLOSE_WITHOUT_FIX

No implementation is initiated automatically.

## 7. Final Report

**Responsible agent:** Bugfix Orchestrator

The orchestrator produces:

text

```
08-final-report.md
```

The report must contain:

### Executive Summary

A concise description of the problem and its impact.

### Root Cause

The identified cause and confidence level.

### Evidence

Relevant source files, execution paths, logs and other findings.

### Recommended Solution

The preferred technical approach.

### Alternatives

Other viable approaches and their trade-offs.

### Risk Assessment

Potential side effects, regressions and security implications.

### Testing Strategy

Recommended tests for validating the eventual fix.

### Open Questions

Any unresolved information or uncertainty.

### Final Assessment

One of:

- CONFIRMED_AND_RECOMMENDED
- PROBABLE_AND_RECOMMENDED
- INCONCLUSIVE
- FURTHER_INVESTIGATION_REQUIRED

## 8. Workflow State Management

Every ticket must contain:

text

```
00-workflow-state.md
```

The orchestrator maintains this document.

Possible workflow states:

- CREATED
- INVESTIGATION
- ROOT_CAUSE_ANALYSIS
- ARCHITECTURE_REVIEW
- READY_FOR_REVIEW
- WAITING_FOR_HUMAN
- FURTHER_INVESTIGATION
- BLOCKED
- REJECTED
- COMPLETED

The state document must contain:

- Ticket identifier.
- Current state.
- Current responsible agent.
- Completed stages.
- Pending stages.
- Outstanding questions.
- Investigation confidence.
- Last completed deliverable.
- Last workflow update.

Every transition must be documented.

## 9. Investigation Recovery

The workflow must be resumable after interruption.

When restarting, the orchestrator must:

1. Read the workflow state.
2. Read the original report.
3. Inspect existing deliverables.
4. Validate the latest investigation results.
5. Identify missing evidence.
6. Check pending human decisions.
7. Resume from the last verified state.

The orchestrator must not assume that a stage is complete merely because a document exists.

## 10. Permissions and Restrictions

All Bugfix agents operate in read-only mode.

They may inspect source code and perform explicitly permitted, non-destructive diagnostics.

They must never:

- Modify application source code.
- Modify project configuration.
- Modify databases.
- Modify production systems.
- Commit changes.
- Push branches.
- Merge changes.
- Create pull requests.
- Automatically implement a recommended fix.

These restrictions must be enforced through OpenCode permissions, not merely through agent instructions.

## 11. Workflow Completion

A bugfix investigation is complete when:

- The investigation has been documented.
- The root cause assessment is explicit.
- Supporting evidence is available.
- A fix recommendation has been evaluated, or the investigation is explicitly inconclusive.
- Risks and testing recommendations are documented.
- The final report is available.
- The user has reviewed the results.

No code changes are required or expected.

## 12. Fundamental Rules

1. Investigation comes before recommendation.
2. Evidence must support conclusions.
3. Symptoms must not be confused with root causes.
4. Assumptions must be explicitly identified.
5. The architect must independently challenge the investigation.
6. Source code is read-only.
7. No automatic fixes.
8. All findings must be documented.
9. Workflows must be resumable.
10. Human decisions are authoritative.

**Final principle:**

The Bugfix Orchestrator must explain why the problem exists and what should be done about it, not automatically change the software.