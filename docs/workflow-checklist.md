# Workflow Checklist: Agent Customization Skill

## Step 1: Extract context
- [ ] Notate end-user intent from discussion or issue.
- [ ] Identify existing repository policy references.
- [ ] Pinpoint constraints (permissions, API, data scope).

## Step 2: Determine scope
- [ ] Choose workspace-level or user-level skill location.
- [ ] Confirm file path format:
  - workspace: `.github/skills/<name>/SKILL.md`
  - user: `{{VSCODE_USER_PROMPTS_FOLDER}}/<name>/SKILL.md`

## Step 3: Build skill content
- [ ] Add YAML frontmatter (`name`, `description`).
- [ ] Add “Use when” list.
- [ ] Document each step with clear actions.
- [ ] Include example prompts.

## Step 3a: Choose target interaction style
- [ ] CLI-first variant (command templates, flags, automation).
- [ ] GUI-first variant (buttons, modals, UX triggers).
- [ ] Decide single file vs dual variant files.

## Step 4: Draft docs and prompts
- [ ] Create try-this block.
- [ ] Add known limitations.
- [ ] Add validation checklist entries.

## Step 4a: Security and privacy
- [ ] Identify sensitive data types.
- [ ] Enforce non-storage of secrets in docs.
- [ ] Add applyTo allowlist/denylist.
- [ ] Require human approval for local writes.

## Step 5: Clarify ambiguities
- [ ] What is final output artifact?
- [ ] Who is consumer (team/self)?
- [ ] Should this be shallow or deep workflow?

## Step 6: Finalize
- [ ] Save artifact in chosen path.
- [ ] Run markdown validation or lint.
- [ ] Commit with a clear message and summary.

## Step 7: Implement and run automation pipeline
- [ ] Add/update `scripts/agent-pipeline.py` for runtime orchestrator
- [ ] Add/update `.github/workflows/agent-pipeline.yaml` for CI validation
- [ ] Trigger pipeline with `python scripts/agent-pipeline.py init && python scripts/agent-pipeline.py run`
- [ ] Verify that user approval gate triggers for config writes when required
