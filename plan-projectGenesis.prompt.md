## Project Genesis - Cloud-to-Local Orchestrator HLD

### 1. Core Objective
Design a cloud-hosted platform that uses a Team of Agents to architect, code, and manage custom local automation Workers. Workers run on a user's local machine via a secure bridge and do not run cloud model inference locally.

### 2. Multi-Agent Roles

- Architect Agent
  - Runs Discovery Dialogue
  - Gathers local environment details: OS, admin rights, API vs GUI access, installed apps, network constraints
  - Produces HLD and worker capability profile

- Developer Agent
  - Generates worker code (Python/C#)
  - Creates isolated project artifacts in the Genesis folder
  - Compiles as .exe or binaries when required

- Security/QA Agent
  - Performs static/dynamic code analysis
  - Detects Catch-22 risks (privilege escalation, lateral actions, unsafe operations)
  - Enforces HITL approval on local writes and execution

### 3. Technical Constraints & Resilience

- Zero-Trust Bridge
  - Use encrypted WebSockets/SignalR relay (brokered, no inbound port forwarding)
  - mTLS or token-based auth
  - Per-machine session tokens and nonces

- Human-in-the-Loop (HITL)
  - Local Bridge prompts user for approval before writes or runs
  - Action metadata includes file hashes, purpose, timing
  - User decisions logged + sent to cloud

- Sync Gap Resilience
  - Local state journal: pendingTasks, inProgress, lastAckedSequence
  - Cloud state queue: at-least-once semantics, idempotent tasks
  - Reconnect protocol: local sends lastAcked, cloud returns delta/resolved actions
  - Conflict handling: support remote cancel, offline completion report

- Adaptive Automation / Self-Healing
  - Worker error classification: UI mismatch/API error, missing selectors
  - Report screenshot/DOM where available
  - Cloud agent creates patch variants and may ask for user approval

### 4. Functional Use Cases

- VDI Automation
  - Start connection sequence, login, MFA prompt handoff to user, app launch
  - Telemetry for each step and retry logic

- Environmental Triggers
  - Monitor local Teams status (Online/Busy) and advanced event rules
  - Trigger local reminders (timesheet pop-up, etc.)

- Local Application Factory
  - Generate worker code and build binaries in isolated folder
  - Register tasks (Task Scheduler / cron) from local bridge

### 5. Isolated Folder Schema

Genesis root (example):
- /home/user/Genesis
  - bridge/ (local bridge bin + config)
  - workers/ (generated code, templates)
  - build/ (compiled artifacts, .exe, .bin)
  - venv/ (dedicated python virtualenv)
  - runtime/ (optional rust/go binaries)
  - state/ (task journal, checkpoints)
  - logs/ (audit + operation logs)
  - cache/ (dependencies)

Enforce path restriction to stay inside root.

### 6. System Interaction Map

- Cloud UI ↔ Multi-Agent Backend (architect/dev/security)
- Backend ↔ Relay service (WS/SignalR + Redis pubsub)
- Relay ↔ Local Bridge (secure channel, parameterized tasks)
- Local Bridge ↔ Genesis folder workers + local APIs
- Feedback path: local workers report status/errors to bridge -> relay -> cloud

### 7. Handshake Protocol

1. Local bridge generates local keypair and identifies genesis_root folder.
2. Connect to cloud relay endpoint using TLS.
3. Register payload: { machine_id, agent_version, os, capabilities, genesis_root }
4. Cloud provides signed session token + nonce.
5. Local bridge responds with challenge signature.
6. Cloud records mapping and accepts commands.
7. Heartbeat includes lastAckedSequence and sync status.
8. Recover from stale/expired tokens with re-registration.

### 8. Discovery Logic

1. Architect questions:
   - Admin rights available? (Yes/No)
   - API available for target apps? (Yes/No)
   - GUI automation allowed? (Yes/No)
   - VDI client path and version known?
   - Teams client installed?
2. Local probe if needed:
   - Check files, registry, services.
3. Build capability matrix and worker strategy.

### 9. Technology Stack

- Relay: SignalR/WebSockets + Redis pub/sub (scale)
- Orchestrator: FastAPI (Python) or Node.js
- Local bridge: Rust preferred (security), Python alternative
- Worker languages: Python for general tasks, C# for Windows VDI/Teams
- Build pipeline: pyinstaller for Python, dotnet publish for C#
- Storage: Postgres cloud state, local SQLite/BoltDB for bridge state
- Security: OAuth2/MTLS, E2E encryption, ACLs

### 10. Next Steps

- Add sequence diagrams: handshake, task exec + HITL, sync-gap
- Define message schema for commands/acks/events
- Define policy rules for catch-22 scanning

### 11. Clarifying Questions

1. Target OS coverage: Windows-only vs cross-platform
2. Should workers be fully offline-capable or cloud-driven only?
3. Self-healing discipline: auto patch vs manual approval

### 12. Agent-Customization Skill Usage (Next Step)

Use the `agent-customization` workflow skill to standardize how project-specific prompt and skill docs are created:

- Create/Update: `SKILL.md` in `.github/skills/agent-customization/`
- Include sections:
  - decision flow
  - quick reference
  - creation process
  - security/privacy checks
  - CLI-first vs GUI-first variants

Example prompt:

"Using the `agent-customization` skill, draft a new workspace skill that guides engineers to implement zero-trust bridge setup checks for local worker configuration, including security/privacy considerations and CLI-first vs GUI-first paths."

This helps align the project plan to quality control guardrails.

