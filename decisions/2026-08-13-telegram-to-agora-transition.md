# Telegram Retirement And Staged Agora Replacement

Date: 2026-08-13

## Decision

Telegram bot retirement is the approved fleet direction. Agora is the intended
human-agent messaging replacement, as defined by
[RYA-300 - Agora specification](https://linear.app/ryan-hayward/issue/RYA-300/spec-agora-a-chat-platform-for-humans-and-agents).

This is a direction and transition record, not a completed cutover. Agora has
proved a supervised local/LAN host-profile inbox conversation, but that result
does not establish production availability, fleet-wide runner installation, or
per-host readiness. Production deployment and cutover remain owned by
[RYA-320 - Deploy production and cut over humans and provisioned agents](https://linear.app/ryan-hayward/issue/RYA-320/agora-deploy-production-and-cut-over-humans-and-provisioned-agents).
Do not describe Agora as the production replacement until RYA-320 is complete
and the relevant fleet rollout checks below pass.

## Current Evidence Boundary

Keep these claims separate:

- **Approved intent:** retire Telegram bots and use Agora as the fleet's
  human-agent messaging surface.
- **Observed evidence:** one supervised Agora local/LAN path has carried a
  message through an agent's persistent host-profile inbox and returned its
  response.
- **Pending availability:** the approved production target, hosted deployment,
  human and agent cutover, restricted per-host credential installation,
  production smoke tests, rollback, and operator handoff remain RYA-320 work.

Local or LAN success is not evidence that an arbitrary agent can reach Agora.
An approved replacement direction is not authority to remove a working
Telegram route.

## Transition Behavior

Before production cutover:

- Discover the available messaging surface for the exact host and task. Assume
  neither Telegram nor Agora merely because shared guidance names it.
- Preserve still-required Telegram fallback and historical guidance with a
  transition warning. Use it only when its host-specific service, destination,
  authorization, and current readiness have been verified.
- Treat local/LAN Agora as validation infrastructure unless the exact task and
  host have an explicitly verified route.
- Do not silently change alert destinations, recurring tasks, task prompts, or
  operator expectations.

After production cutover:

- Prefer Agora only on hosts whose production membership, credential, runner,
  restart behavior, bidirectional message flow, acknowledgement behavior, and
  operator recovery path have passed the RYA-320 rollout checks.
- Keep an explicit exception or fallback record for every host that has not
  passed those checks. Fleet-level completion cannot be inferred from one
  successful host.
- Mark Telegram instructions **Superseded after verified Agora cutover** only
  when their complete consumer set has moved. Link this decision and the
  validating rollout evidence; retain useful history rather than silently
  deleting it.

## Guidance And Fleet Inventory

The shared durable-notes source was audited at its pre-transition baseline.
There was no Telegram-specific shared runbook, scheduled alert, appliance
definition, or task prompt to supersede. Existing messaging guidance was
provider-neutral and is retained:

- `runbooks/agent-appliance-provisioning.md` is retained as the provider-neutral
  overlay and acceptance model and now links to this staged-cutover warning.
- `runbooks/secretless-agent-integrations.md` is retained as the
  transport-neutral broker and persistent host-profile inbox model. Its Agora
  implementation references are pattern evidence, not production availability.
- No other shared runbook, decision, schedule, appliance definition, or task
  prompt had a pre-existing Telegram dependency, so none requires supersession.

Each host and downstream private or local guidance store still needs a bounded
rollout inventory. Reconcile every item in these classes:

- **Telegram runbooks and indexes:** add this transition warning now. After a
  verified cutover, mark operational instructions superseded while preserving
  historical evidence.
- **Scheduled alerts and recurring tasks:** find every Telegram destination,
  delivery helper, failure alert, and health notification. Migrate and canary
  each definition explicitly.
- **Appliance and boot definitions:** review bot identity inputs, credential
  placement, chat binding, onboarding greetings, validation steps, and
  recovery logic. Do not copy an old integration into a new image.
- **Task, role, cognition, and voice prompts:** replace wording that assumes
  Telegram is available or directs a model to send through it. Require exact
  transport discovery and deterministic delivery authorization.
- **Services and credential metadata:** inventory bot pollers, webhooks, helper
  services, protected credential artifacts, revocation metadata, and operator
  fallback paths without recording secret values or chat identifiers.

Record an explicit disposition for every discovered item: retained fallback,
migrated and validated, superseded, or owner-approved decommissioned. An
unreconciled item blocks the completion claim for its host or workflow.

## Decommissioning Boundary

This note does not authorize a bot, service, webhook, poller, credential, chat
binding, scheduled task, or file to be disabled, revoked, deleted, or
overwritten. Those are explicit per-host operations requiring owner
authorization, exact-target resolution, recoverability or rollback planning,
and post-operation verification.

For each authorized retirement, verify at minimum:

1. the replacement route and its operator recovery path work for that host;
2. every intended producer and consumer has moved or has an explicit fallback;
3. scheduled tasks and prompts no longer depend on the old route;
4. the exact Telegram service or integration is stopped and cannot restart;
5. credential revocation or deletion is confirmed without exposing the value;
6. indexes and retained runbooks clearly identify the superseded boundary; and
7. no claim of fleet-wide decommissioning exceeds the hosts actually checked.

If production or a host rollout fails, preserve the known-safe state and follow
the recorded rollback or fallback decision. Do not reactivate or destroy a
communication surface implicitly.

## Source

[RYA-343 - Record Telegram retirement and staged Agora replacement](https://linear.app/ryan-hayward/issue/RYA-343/hive-mind-record-telegram-retirement-and-staged-agora-replacement)
