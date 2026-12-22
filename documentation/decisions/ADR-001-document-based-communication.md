# ADR-001: Document-Based Agent Communication

**Status:** Accepted  
**Date:** 2026-12-22  
**Decision:** Use shared ticket documentation as the primary communication mechanism between agents.

## Context

The OpenCode Engineering Workflows use multiple specialized agents coordinated by orchestrators.

Agents may execute in separate sessions, use different models and operate independently.

Relying on conversation history for communication creates dependencies that make workflows difficult to resume, audit and transfer between machines.

## Decision

All agents communicate through structured Markdown documents stored in the relevant ticket directory.

The ticket directory is the authoritative source of workflow information.

Conversation history may provide additional context but must never be required to continue a workflow.

## Mandatory Rules

1. Agents must read all required previous deliverables before starting.
2. Agents must write their own deliverables to the ticket directory.
3. Agents must document findings, assumptions, decisions and open questions.
4. Agents must provide an explicit handover.
5. Orchestrators must validate deliverables before advancing workflow stages.
6. Missing or invalid deliverables must block progression.
7. Workflows must be resumable in new sessions.
8. Human decisions must be recorded in ticket documentation.
9. Original user requests must remain immutable.
10. Agents must not treat unapproved recommendations as approved decisions.

## Benefits

- Independent agent execution.
- Persistent workflow state.
- Cross-session continuity.
- Cross-machine portability.
- Auditable decisions.
- Easier debugging and recovery.
- Reduced dependency on model conversation context.

## Consequences

Every workflow stage requires defined input and output documents.

Orchestrators must implement explicit validation and transition logic.

Ticket documentation must be maintained consistently.

## Final Principle

The documents are the shared memory of the engineering workflow.

Conversation history is temporary context, not the system of record.