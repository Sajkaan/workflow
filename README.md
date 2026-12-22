
# OpenCode Engineering Workflows

A modular multi-agent engineering system built for OpenCode.

The purpose of this repository is to provide structured, autonomous and controlled software engineering workflows using specialized AI agents.

The system separates feature development from bug investigation and uses human approval checkpoints to ensure quality, security and control.

## Architecture

Two independent orchestrators coordinate specialized agents.

### 1. Feature Development Workflow

The Feature Orchestrator manages the complete feature lifecycle.

1. Feature Analyser
   - Analyses the feature request.
   - Identifies missing requirements and ambiguities.
   - Documents open questions.
   - Defines acceptance criteria.

2. Feature Architect
   - Analyses the existing software architecture.
   - Defines the technical solution.
   - Creates an implementation plan.
   - Refines requirements where necessary.

3. Feature Developer
   - Implements the approved solution.
   - Follows architectural decisions.
   - Creates or updates tests.
   - Documents implementation changes.

4. Feature Tester
   - Validates acceptance criteria.
   - Tests functionality and regressions.
   - Reviews security aspects.
   - Produces a final quality report.

5. Human Approval
   - Reviews the implementation and reports.
   - Approves the changes.
   - Creates the pull request.

### 2. Bugfix Investigation Workflow

The Bugfix Orchestrator coordinates bug investigations.

1. Bugfix Analyst
   - Investigates the reported error.
   - Analyses logs and source code.
   - Identifies the root cause.
   - Documents evidence.

2. Bugfix Architect
   - Validates the root cause.
   - Evaluates possible solutions.
   - Analyses risks and side effects.
   - Recommends a fix.

3. Human Approval
   - Reviews the investigation.
   - Decides whether the recommended fix should be implemented.

IMPORTANT: The bugfix workflow is read-only by default.
No source code modifications are allowed.

## Repository Structure

```text
.opencode/
  agents/
    feature/
    bugfix/
  workflows/
  commands/

documentation/
  decisions/

tickets/
  features/
  bugfixes/

templates/
  feature/
  bugfix/
```

## Design Principles

- Clear separation of responsibilities.
- Specialized agents with limited permissions.
- Original requirements remain immutable.
- All agent decisions must be documented.
- Explicit documentation of assumptions and open questions.
- Evidence-based analysis.
- Independent testing and security reviews.
- Human approval before final delivery.
- No automatic Git commits, pushes or merges.

## Workflow Documentation

- Feature workflow: `.opencode/workflows/feature-workflow.md`
- Bugfix workflow: `.opencode/workflows/bugfix-workflow.md`
- Document standards: `.opencode/workflows/document-standards.md`

## Agent Configuration

Agent definitions are stored in `.opencode/agents/`.

Agents use OpenCode's native agent configuration and delegation capabilities.

Primary agents:
- Feature Orchestrator
- Bugfix Orchestrator

Specialized subagents:
- Feature Analyser
- Feature Architect
- Feature Developer
- Feature Tester
- Bugfix Analyst
- Bugfix Architect

## Ticket Management

Every feature or bugfix receives its own ticket directory.

Example:

```text
tickets/
  features/
    FEATURE-123/
  bugfixes/
    BUG-456/
```

Each agent documents its findings and deliverables in the corresponding ticket directory.

## Development Roadmap

- [ ] Define shared document standards.
- [ ] Define workflow states and transitions.
- [ ] Implement Feature Orchestrator.
- [ ] Implement Feature Analyser.
- [ ] Implement Feature Architect.
- [ ] Implement Feature Developer.
- [ ] Implement Feature Tester.
- [ ] Implement Bugfix Orchestrator.
- [ ] Implement Bugfix Analyst.
- [ ] Implement Bugfix Architect.
- [ ] Configure agent permissions.
- [ ] Test complete workflows.

## Platform

Built for OpenCode.

Repository designed to be version-controlled and shared between development machines.
