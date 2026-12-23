# OpenCode Engineering Workflows — System Architecture

**Version:** 1.0  
**Status:** Proposed  
**Architecture Owner:** Human Developer

## 1. Purpose

This document describes the technical architecture of the OpenCode Engineering Workflows.

The system provides reusable multi-agent workflows for software feature development and bug investigation.

It uses specialized AI agents, document-based communication, explicit workflow states and human approval checkpoints.

The architecture is designed to be reusable across multiple software projects.

## 2. Architectural Principles

The system follows these principles:

1. Separation of responsibilities.
2. Independent specialist agents.
3. Centralized workflow orchestration.
4. Document-based communication.
5. Persistent workflow state.
6. Explicit human approval.
7. Least-privilege agent permissions.
8. Independent quality assurance.
9. Reusable configuration across projects.
10. Traceable decisions and deliverables.

## 3. System Components

The system consists of five main components.

### 3.1 Human Developer

The human developer is the ultimate decision-maker.

Responsibilities:

- Submit feature requests and bug reports.
- Resolve open questions.
- Approve requirements and architecture.
- Review implementation results.
- Decide whether changes are ready for a pull request.
- Approve final outcomes.

No agent may override human decisions.

### 3.2 Orchestrators

The system contains two independent orchestrators.

**Feature Orchestrator**

Coordinates the Feature Development Workflow.

Responsible for:

- Ticket initialization.
- Requirements analysis coordination.
- Architecture coordination.
- Development authorization.
- Testing coordination.
- Correction loops.
- Approval checkpoints.
- Final reporting.

**Bugfix Orchestrator**

Coordinates the Bugfix Investigation Workflow.

Responsible for:

- Ticket initialization.
- Investigation coordination.
- Root-cause validation coordination.
- Fix recommendation coordination.
- Final reporting.

The Bugfix Orchestrator must never authorize source code modifications.

### 3.3 Specialist Agents

Specialist agents perform clearly defined tasks.

Feature specialists:

- Feature Analyser
- Feature Architect
- Feature Developer
- Feature Tester

Bugfix specialists:

- Bugfix Analyst
- Bugfix Architect

Each specialist receives a specific task and the relevant ticket documentation.

Agents must not assume responsibilities outside their assigned role.

### 3.4 Workflow Documentation

Workflow documentation defines:

- Execution order.
- Agent responsibilities.
- Required deliverables.
- Approval gates.
- Blocking conditions.
- Recovery behaviour.

All agents must follow the relevant workflow specification.

### 3.5 Ticket Documentation

Ticket documentation is the persistent communication and state layer.

Each ticket has an independent directory containing:

- Original request.
- Analysis.
- Architecture.
- Implementation reports.
- Test results.
- Review findings.
- Decisions.
- Workflow state.

Ticket documentation is the authoritative source of workflow information.

See ADR-001.

## 4. OpenCode Agent Architecture

The system uses OpenCode's native agent capabilities.

### Primary Agents

The two orchestrators operate as primary agents.

They can be selected directly by the human developer.

Configuration:

yaml

```
mode: primary
```

### Subagents

Specialists operate as subagents.

They are invoked by their respective orchestrators.

Configuration:

yaml

```
mode: subagent
```

### Agent Delegation

The intended delegation structure is:

text

```
Feature Orchestrator
    |
    +-- Feature Analyser
    |
    +-- Feature Architect
    |
    +-- Feature Developer
    |
    +-- Feature Tester


Bugfix Orchestrator
    |
    +-- Bugfix Analyst
    |
    +-- Bugfix Architect
```

The orchestrators are responsible for passing complete task instructions and relevant document references.

Specialists return their findings through their child sessions and persistent ticket documents.

Agents must not depend on shared conversation history.

The architecture intentionally uses a single delegation level:

Primary Orchestrator -> Specialist Subagent.

No specialist agent should launch additional subagents.

## 5. Agent Permissions

The system follows the principle of least privilege.

Every agent receives only the permissions required for its responsibilities.

### Permission Matrix

|Agent|Read source|Write tickets|Modify source|
|---|---|---|---|
|Feature Orchestrator|Yes|Yes|No|
|Feature Analyser|Yes|Yes|No|
|Feature Architect|Yes|Yes|No|
|Feature Developer|Yes|Yes|Yes|
|Feature Tester|Yes|Yes|No|
|Bugfix Orchestrator|Yes|Yes|No|
|Bugfix Analyst|Yes|Yes|No|
|Bugfix Architect|Yes|Yes|No|

### Additional restrictions

All agents must be prevented from automatically:

- Committing changes.
- Pushing branches.
- Merging branches.
- Creating pull requests.
- Modifying production environments.

The Feature Developer may modify source code only within the approved implementation scope.

The Bugfix workflow is strictly read-only.

Permissions must be enforced using OpenCode's native permission configuration.

Agent instructions alone are not considered sufficient security controls.

## 6. Repository Architecture

The architecture separates reusable workflow configuration from individual software projects.

### Central Workflow Repository

Repository:

`opencode-engineering-workflows`

Contains:

- Agent definitions.
- Workflow definitions.
- Documentation standards.
- Architecture decisions.
- Workflow templates.
- Reusable configuration.

This repository is the master copy.

### Target Software Repository

Each software project contains its own OpenCode configuration and ticket documentation.

Example:

text

```
my-software-project/
│
├── .opencode/
│   ├── agents/
│   ├── workflows/
│   └── commands/
│
├── tickets/
│   ├── features/
│   └── bugfixes/
│
├── src/
├── tests/
├── documentation/
└── README.md
```

The reusable configuration is synchronized from the central workflow repository into the target project.

The target project provides the actual source code and execution context.

### Synchronization

The central repository remains the authoritative source for reusable agent and workflow definitions.

Project-specific changes must be documented and must not silently overwrite the central configuration.

Synchronization must never overwrite active ticket documentation.

## 7. Ticket Architecture

Every ticket is an independent workflow unit.

Example:

text

```
tickets/
    features/
        FEATURE-123/
    bugfixes/
        BUG-456/
```

Each ticket contains:

- Original request.
- Workflow state.
- Agent deliverables.
- Evidence.
- Human decisions.
- Final report.

Ticket directories must remain independent.

Different agents should not write to the same document simultaneously.

## 8. Document-Based Communication

ADR-001 defines document-based communication as a mandatory architectural decision.

The communication process is:

1. Orchestrator reads the ticket state.
2. Orchestrator validates previous deliverables.
3. Orchestrator assigns the next specialist.
4. Specialist reads the required documents.
5. Specialist performs the assigned task.
6. Specialist writes its deliverables.
7. Specialist reports completion or blockage.
8. Orchestrator validates the results.
9. Workflow state is updated.
10. The next stage begins when permitted.

Documents are the persistent source of truth.

Conversation history is temporary context.

## 9. Workflow State Management

Every ticket contains:

`00-workflow-state.md`

The orchestrator maintains this document.

It records:

- Current workflow state.
- Responsible agent.
- Completed stages.
- Pending stages.
- Pending approvals.
- Outstanding questions.
- Correction attempts.
- Last completed deliverable.
- Last update.

State transitions must follow the relevant workflow specification.

The orchestrator must validate actual documents before advancing.

A document's existence alone does not establish successful completion.

## 10. Human Approval Architecture

Human approval is mandatory at defined decision points.

### Feature Workflow

Approval Gate 1:

- Resolve mandatory business questions.
- Approve requirement changes where necessary.

Approval Gate 2:

- Approve the technical architecture and implementation plan.

Approval Gate 3:

- Review completed implementation and testing results.
- Decide whether to create a pull request.

### Bugfix Workflow

Human Review:

- Review root-cause findings.
- Review recommendations.
- Decide whether further investigation or implementation is appropriate.

Human decisions must be recorded in ticket documentation.

Agents must not infer approval from silence or previous recommendations.

OpenCode's interactive question capability can be used to request human input.

## 11. Quality Assurance

Quality assurance is independent of implementation.

The Feature Tester must independently verify the developer's work.

The Bugfix Architect must independently challenge the analyst's findings.

The orchestrator validates deliverables and workflow transitions.

Quality findings must include evidence, impact and recommended action.

## 12. Workflow Recovery

The system must support interrupted and resumed workflows.

On restart, an orchestrator must:

1. Read the ticket state.
2. Read the original request.
3. Inspect existing deliverables.
4. Verify completed stages.
5. Identify missing or invalid documents.
6. Check outstanding approvals.
7. Resume from the last verified state.

The system must not rely on the original conversation session.

## 13. Security Architecture

The system uses multiple security boundaries:

- Agent-specific permissions.
- Read-only specialist agents where appropriate.
- Restricted source code modification.
- Human approval gates.
- Explicit implementation scope.
- Sensitive information redaction.
- No automatic Git publishing operations.

Security permissions must be tested rather than assumed.

The Feature Tester must include a security review for every feature.

The Bugfix Architect must assess security implications of every recommended fix.

## 14. Scalability and Extensibility

The architecture should support additional specialist agents in the future.

Potential additions:

- Database Specialist
- Performance Analyst
- API Architect
- Security Specialist
- Documentation Specialist
- Infrastructure Specialist

New agents must have:

- Clearly defined responsibilities.
- Defined inputs.
- Defined outputs.
- Explicit permissions.
- Documented handover requirements.

Additional agents must not introduce unnecessary complexity into existing workflows.

## 15. Architectural Limitations

OpenCode provides agent sessions, delegation and permission controls, but it is not itself a deterministic workflow engine.

Workflow progression is coordinated by the orchestrator and depends on its instructions, document validation and permission boundaries.

For stronger guarantees, a dedicated workflow controller could be introduced in a later version.

The initial implementation deliberately avoids additional orchestration infrastructure.

## 16. Final Architectural Principle

The human owns the decisions.

The orchestrators own the workflows.

The specialists own their deliverables.

The ticket documents preserve the knowledge.

OpenCode provides the execution environment.

The architecture must remain understandable, auditable, reusable and secure.