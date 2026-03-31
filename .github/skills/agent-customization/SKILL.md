---
name: agent-customization
description: "WORKFLOW SKILL — Generate or refine a VS Code agent customization SKILL.md from a conversation-based planning workflow. Use when you need a reproducible template for planning, decision branches, and documentation checks."
---

# agent-customization Skill (planning declaration)

## Purpose

This skill encapsulates a planning workflow for creating a new `SKILL.md` in a workspace. It is designed to help an agent transform a conversational change request into a structured, maintainable skill artifact.

## Use when

- you have a multi-step conversation that defines a pattern and need a reusable workflow
- you need to produce a documented, workspace-scoped `SKILL.md` for agent customization
- you want a standard checklist for drafting, reviewing, and finalizing skill docs

## Workflow Steps

1. Extract conversation context
   - Identify the key objective(s), constraints, and user request format.
   - Locate existing style/policy references (current repository files, agent docs).

2. Determine scope and target location
   - Workspace scope (`.github/skills/<skill-name>/SKILL.md`) for sharable project-level behavior.
   - User scope (`{{VSCODE_USER_PROMPTS_FOLDER}}`) for personal agent behavior.

3. Translate into structured skill content
   - Required YAML frontmatter (`name`, `description`)
   - Clear `description` with expected trigger terms and use cases
   - Step-by-step instructions for the new workflow

3a. Choose a target interaction style
   - CLI-first: optimize for portable terminal command pipelines, scripting, and repeatable options flags
   - GUI-first: optimize for in-editor buttons, panels, and visual step confirmation
   - Optionally maintain both variants:
     - `.github/skills/agent-customization-cli/SKILL.md`
     - `.github/skills/agent-customization-gui/SKILL.md`

4. Draft documentation and/or sample prompts
   - Add quick validation checklist (frontmatter syntax, location, behavior trigger phrases)
   - Add examples under "Try this" section

4a. Security & Privacy checks (Data Handling)
   - Identify sensitive data scope (tokens, API keys, PII, environment variables)
   - Minimize configuration surface and avoid storing secrets in plain text
   - Ensure skill output does not leak internal system paths or credentials
   - Add explicit “data handling policy” clauses and applyTo patterns for safelist/denylist
   - Include HITL approval step for every local data store/config write

5. Identify ambiguity and ask clarifying questions
   - Confirm outcome: file path, expected artifacts, whether task is planning-only or coding
   - Confirm style: minimal vs exhaustive steps, audience (self/team)

6. Finalize and summarize
   - Save the file
   - Verify path and syntax
   - Provide a short summary and next-step recommendations

## Quality checks

- [x] Frontmatter is valid YAML and matches directory name
- [x] `description` uses clear triggers and includes *Use when* phrase
- [x] Workflow has decision points and fallback branches
- [x] Includes one or more example prompts
- [x] Includes CLI-first vs GUI-first workflow variants
- [x] Includes security/privacy data handling checks

## Example prompts

- "Create a SKILL.md for planning new automation workflows from conversation history."
- "Document a reproducible agent customization workflow in workspace scope."
- "Help me finalize an agent customization skill with validation checks."
