Project Genesis: Cloud-to-Local Agent Factory

## Documentation
- [High-Level Design](docs/high-level-design.md)
- [Workflow Checklist](docs/workflow-checklist.md)
- [Security & Privacy Checklist](docs/security-privacy-checklist.md)

## Skills
- `.github/skills/agent-customization/SKILL.md`: planning workflow for agent customization.

## Usage
1. Review `plan-projectGenesis.prompt.md` for example prompt flow.
2. Use the workflow checklist to choose CLI-first or GUI-first variant.
3. Run adjustment iterations and complete final review with security checks.

## Quickstart
- Read the quickstart guide: `docs/quickstart.md`

## Agent pipeline
- Initialize and run:
  - `python scripts/agent-pipeline.py init`
  - `python scripts/agent-pipeline.py run`
- Inspect state:
  - `python scripts/agent-pipeline.py status`
- CI ensures pipeline run on push via `.github/workflows/agent-pipeline.yaml`.

