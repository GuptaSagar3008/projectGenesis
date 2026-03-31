# Quickstart: Run the Agent Pipeline

This quickstart gets you from repository checkout to a completed run with minimal input.

## 1. Clone and inspect

```bash
git clone <repo-url> projectGenesis
cd projectGenesis
ls -la
```

## 2. Review documentation references

- `docs/high-level-design.md`
- `docs/workflow-checklist.md`
- `docs/security-privacy-checklist.md`
- `.github/skills/agent-customization/SKILL.md`
- `plan-projectGenesis.prompt.md`

## 3. Initialize the pipeline state

```bash
python scripts/agent-pipeline.py init
```

## 4. Run the pipeline (interactive write-approval path)

```bash
printf 'y\n' | python scripts/agent-pipeline.py run
```

- The pipeline simulates agent stages:
  - Architect generates HLD
  - Developer writes code artifact
  - Security/QA validates and secrets-checks
- User confirmation is required before final artifact writes.

## 5. Check status

```bash
python scripts/agent-pipeline.py status
```

## 6. Inspect generated outputs

- `docs/high-level-design.md`
- `workers/generated_worker.py`
- `workflows` if relevant
- `.github/skills` updated policy

## 7. CI run

The pipeline is configured in `.github/workflows/agent-pipeline.yaml` and triggers on push or manual dispatch.

## 8. commit

```bash
git add scripts docs .github plan-projectGenesis.prompt.md README.md
git commit -m "Add completed agent pipeline and quickstart docs"
git push
```

## 9. Next iteration

- Update `agent-customization` workflow for new app type
- Add specific template scaffolding to `workers/generated_worker.py`
- Adjust `scripts/agent-pipeline.py` agents for deeper app plans
