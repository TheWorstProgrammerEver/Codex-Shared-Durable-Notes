# Shared Durable Notes Index

This index routes agents through reusable notes that can be merged into a local
Durable Notes skill hierarchy.

## Read First

- `README.md` - purpose, naming, dependency, and manual merge flow.
- `AGENTS.shared.md` - concise always-loaded shared guidance for local root
  `AGENTS.md` managed blocks.
- `agents/README.md` - fleet role profiles for collaboration boundaries,
  responsibilities, and storage expectations.
- `runbooks/durable-notes-memory-model.md` - wiki-plus-ledger memory model.
- `runbooks/agent-host-responsibility.md` - practical local-agent host posture.
- `credentials/NOTES.md` - credential metadata rules and examples.
- `projects/olympus-nas.md` - concrete Olympus NAS appliance, Offline Reservoir
  integration, authority boundary, and live-verification points.

## Runbooks

- `runbooks/github-app-pr-workflow.md` - GitHub App branch, PR, and review flow.
- `runbooks/linear-local-worker.md` - Linear as backlog with local execution.
- `runbooks/linear-agent-identity.md` - per-agent app-user identity,
  attribution, credential lifecycle, validation, and rollback.
- `runbooks/agent-appliance-provisioning.md` - role-neutral small-agent
  appliance composition, ordered commissioning, recurring-task evidence,
  replay-safe recovery, and reboot proof.
- `runbooks/headless-operator-flows.md` - SSH, tmux, and OAuth handoff patterns.
- `runbooks/temporary-removable-media-smb.md` - bounded, authenticated,
  encrypted, read-only SMB browsing of removable media.
- `runbooks/testing-cleanup-practices.md` - test isolation and cleanup checks.
- `runbooks/agent-email-identity.md` - dedicated agent mailbox safety model.
- `runbooks/secretless-agent-integrations.md` - threat model and deterministic
  action-broker boundary for credential-free LLM tool runtimes.
- `runbooks/agent-payment-authority.md` - rail-agnostic delegated payment
  authority, budget, custody, audit, revocation, and rollout architecture.
- `runbooks/bootstrap-recovery-lessons.md` - fresh-host setup, byte-exact image
  recipe secret inputs, and recovery notes.
- `runbooks/agent-identity-migration.md` - host-neutral established-agent
  identity restore across architectures or same-architecture replacements.
- `runbooks/offline-knowledge-reservoir.md` - Kiwix-first offline knowledge
  library setup for local agents and humans.
- `runbooks/offline-community-library-appliance.md` - separate-appliance
  boundary, architecture choices, network ownership, content sync, and
  operations for offline community-library hotspots.
- `runbooks/offline-static-document-library.md` - read-only static HTTP,
  catalog, staging boundary, validation, escalation, and rollback pattern for
  non-ZIM documents and ebooks.
- `runbooks/offline-developer-support-pack.md` - curated offline developer
  docs, package closures, manifest schema, validation, refresh, pruning, and
  cache/mirror escalation boundaries.
- `runbooks/ai-model-runtime-preservation.md` - AI sovereignty classes,
  canonical model and derivative custody, runtime/platform closure, manifest
  contract, and no-network restore verification.
- `runbooks/olympus-storage-audit.md` - read-only constrained-client storage
  evidence, exact-byte and quota normalization, live-drift handling, and
  bounded owner/admin evidence gates for Olympus.
- `runbooks/offline-reservoir-shared-storage.md` - NAS-backed Offline Reservoir
  permission, proposal, promotion, and Mnemosyne ownership model.
- `runbooks/storage-owner-hardware-and-inference.md` - trial-first custody-host
  selection, accelerator deferral, split-inference boundaries, and validation.
- `runbooks/local-agent-voice-activation.md` - wake-word, STT, and safety
  architecture for microphone-enabled local agents.

## Validation Fixtures

- `tests/fixtures/sqlite-index-corruption.sh` - proves a successful SQLite
  backup can retain an inconsistent index, preserves the received artifact,
  and validates a narrow repair without changing table rows.

## Durable Notes Areas

- `decisions/` - reusable decisions and rationale.
- `decisions/2026-07-01-shared-agents-guidance-source.md` - source location and
  merge strategy for shared `AGENTS.md` guidance.
- `decisions/2026-08-13-telegram-to-agora-transition.md` - approved Telegram
  retirement direction, staged Agora replacement boundary, fleet inventory,
  and per-host cutover and decommissioning gates.
- `preferences/README.md` - durable preference examples.
- `state/` - templates for local current-state and host-state notes.
- `projects/README.md` - project note guidance.
- `ledger/README.md` - activity ledger guidance.
- `tasks/README.md` - task note guidance; local tasks are not shared here.
- `archive/README.md` - archive guidance.

## Merge Reminder

Copy or merge content into the local durable-notes root only after the Durable
Notes skill has initialized that hierarchy. Avoid overwriting local current
state, host facts, tasks, or credential metadata.
