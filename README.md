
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

## Use in a Project

1. Copy the `agents`, `commands` and `workflows` folders from `.opencode/` into the target project's `.opencode/` folder. The target must be a Git repository.
2. The agents are set up for Java with Maven, see `.opencode/workflows/java-stack.md`. `mvn -o compile` and `mvn -o test` run without asking, other offline goals ask, and Maven without `-o` is denied. Gradle works with `--offline` and always asks. For another stack, replace `java-stack.md` and the build rules in `feature-developer.md`, `feature-tester.md` and `bugfix-analyst.md`.
3. Copy `opencode.json` into the project root. If the project already has one, add the four settings to it.
4. Make sure the security rules are in the global `~/.config/opencode/AGENTS.md` of the user who runs OpenCode (on Windows `%USERPROFILE%\.config\opencode\AGENTS.md`). Add `temp/` to the project's `.gitignore`.
5. Restart OpenCode in the project, then run:

```text
/feature FEATURE-123 Add CSV export to the orders page
/bugfix BUG-456 Login fails after the session times out
```

Run the same command with only the ticket ID to resume.

OpenCode asks before every start of the Feature Developer. Choose **Allow once**. "Always" removes that safeguard for later agent starts. For shell commands, "Always" can also override the deny rules for similar commands.

**Check `opencode --version` first.** The permission format matches OpenCode 1.x. OpenCode 2 documents a different format, so do not assume that these deny rules work there.

### No internet access or downloads

- Web tools are denied for every agent.
- Common download, package installation and encoded shell commands are denied. The Analyser, both Architects and both Orchestrators can only run Git read commands. For the Developer, Tester and Bugfix Analyst, any command that is not on a list asks first.
- `opencode.json` turns off OpenCode's own updates, session sharing, language server downloads and formatter downloads.
- Fill the local Maven repository yourself before starting, from the internal Artifactory, for example with `mvn dependency:go-offline`. Run the tests once yourself, because that goal can miss artifacts that plugins load later.
- For Selenium, install a browser driver that matches the browser version. The tests need its path. Also set the environment variables `SE_OFFLINE=true` and `SE_AVOID_STATS=true`.
- Install project dependencies (from the internal Artifactory) and `ripgrep` (`rg` on the `PATH`) yourself before starting. OpenCode 1.1.53 downloads `ripgrep` if it is missing.
- OpenCode 1.1.53 may also install its own `@opencode-ai/plugin` package into `.opencode/`. None of these settings turn that off.

These rules filter commands by their text. A test or build script can still open connections itself, and build tools such as Maven or Gradle may fetch missing packages; use their offline mode. Only a firewall or proxy gives a complete block. It must still allow the AI provider that OpenCode uses.

### Security rules

The global `~/.config/opencode/AGENTS.md` is the single source for the security rules. OpenCode loads it for every agent, so the text is not copied here. Without that file the specialists do not use the shell and the orchestrators start no specialist. The agents:

- Treat those rules as higher priority than the plan, the ticket and their own instructions.
- Deny the forbidden command forms through permissions where the command text reveals them.
- Ask for confirmation, write scripts and react to blocks as that file describes.

Requests to localhost ask first. To reach intranet hosts, add them next to the localhost rules in `feature-developer.md`, `feature-tester.md` and `bugfix-analyst.md` in the target project. Do not commit internal host names to this repository.

If security software raises an alert, stop and have whoever manages it review the alert. Do not disable protection.

## Development Roadmap

- [x] Define shared document standards.
- [x] Define workflow states and transitions.
- [x] Implement Feature Orchestrator.
- [x] Implement Feature Analyser.
- [x] Implement Feature Architect.
- [x] Implement Feature Developer.
- [x] Implement Feature Tester.
- [x] Implement Bugfix Orchestrator.
- [x] Implement Bugfix Analyst.
- [x] Implement Bugfix Architect.
- [x] Configure agent permissions.
- [ ] Test complete workflows.
- [ ] Add an orchestrator that analyses security software alerts.

## Platform

Built for OpenCode.

Repository designed to be version-controlled and shared between development machines.
