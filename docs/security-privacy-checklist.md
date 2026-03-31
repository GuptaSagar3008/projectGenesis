# Security & Privacy Checklist: Agent Customization

## Data classification
- [ ] Mark data as public/non-sensitive.
- [ ] Mark data as internal confidential.
- [ ] Mark data as sensitive (PII, secrets, tokens).

## Handling rules
- [ ] Avoid embedding API keys/secrets in SKILL text.
- [ ] Avoid direct references to local filesystem paths containing credentials.
- [ ] Do not serialize personal user data to committed files.
- [ ] Prefer referencing existing environment variables over hardcoding.

## Data access patterns
- [ ] Define `applyTo` whitelist for intended paths.
- [ ] Define `applyTo` blacklist for protected paths (e.g., `/etc`, `~/.ssh`).
- [ ] Use explicit `requiredPermissions` notes for business logic.

## Approval and review
- [ ] Add human-in-the-loop approval for any config write.
- [ ] Add explicit confirmation step if runtime data includes PII.
- [ ] Add peer review requirement for any security-sensitive changes.

## Compliance notes
- [ ] Add GDPR/CCPA mention if project handles personal data.
- [ ] Track audit references to security policy docs.
- [ ] Ensure traceability for data processing decisions.
- [ ] Automate pipeline security checks via `.github/workflows/agent-pipeline.yaml`
- [ ] Confirm human-in-the-loop approval is enforced before local writes in `scripts/agent-pipeline.py`
