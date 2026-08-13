# Secretless Agent Integrations

Treat an LLM-controlled model and tool runtime as compromised. It may follow
direct or indirect prompt injection, call every visible tool, choose hostile
arguments, replay old messages, inspect its filesystem and process environment,
and run arbitrary code with its own authority.

The reusable boundary is a deterministic action broker that keeps upstream
credentials outside that runtime and authorizes each concrete effect before a
narrow connector executes it.

Call this reference monitor `Aegis` when a concrete name is useful. Aegis is
not an agent: it is persistent deterministic infrastructure for authentication,
policy enforcement, approvals, durable effect state, credential-holding
connectors, revocation, reconciliation, and audit. No LLM or other open-ended
cognition belongs in the trusted allow path. A model or classifier may advise
the monitor to warn, deny, or escalate, but probabilistic output must never
create or widen authority.

The intended guarantee is narrow: even if the model and tool runtime are
hostile, they can perform only the concrete effects allowed by current system
policy, their workload ceiling, a bounded task grant, any required exact
approval, connector constraints, and provider-side limits. This does not prove
that an allowed request is wise, truthful, faithful to the user's intent, or
safe in the physical world.

## Security Invariants

1. **Secret non-disclosure and effect authorization are different controls.**
   Hiding a credential prevents extraction; it does not make every authenticated
   use of that credential legitimate.
2. **Tool availability is not authorization.** A grant permits a particular
   caller to request bounded operations. The broker still authorizes every
   invocation and its concrete arguments.
3. **The agent receives effects, not upstream credentials.** The broker or
   connector never returns private keys, refresh tokens, session cookies,
   access tokens, signed reusable requests, or credential-helper output.
4. **Free-form HTTP is not a broker operation.** Expose typed, versioned
   operations with closed schemas and deterministic destination templates.
5. **Approval is exact, immutable, expiring, and single-use.** Missing,
   ambiguous, stale, mutated, replayed, or unverifiable approvals fail closed.
6. **Assume every boundary can fail.** Provider-side limits, revocation, and
   independently retained audit evidence contain broker or connector
   compromise.
7. **Cognition may reduce authority, never create it.** An advisory model may
   recommend denial or escalation, but deterministic policy alone decides
   whether an effect is allowed.

## Architecture

```text
              untrusted security domain
       +----------------------------------+
       | model + tool runtime             |
       | short-lived broker workload ID   |
       +----------------+-----------------+
                        | typed operation + task/session grant
                        v
       +--------------------------------------------+
       | AEGIS ACTION BROKER / REFERENCE MONITOR    |
       |                                            |
       | PEP: authenticate, canonicalize, enforce   |
       | PDP: policy, grant, quota, approval rules  |
       | state: nonce, idempotency, revocation      |
       +------+------------------+------------------+
              ^                  | authorized operation
              | exact digest     v
       +------+--------+  +------+--------+     +-------------+
       | approval      |  | connector     |---->| upstream API|
       | service       |  | + secret use  |     +-------------+
       +---------------+  +------+--------+
                                  ^
                           +------+--------+
                           | secret store  |
                           +---------------+

       broker + connector ---- redacted events ----> append-only audit
       connector ------------ filtered result -----> model/tool runtime
```

`PEP` is the policy enforcement point; `PDP` is the policy decision point.
They may be separate services, but the connector must have no path that bypasses
the PEP decision. Network location alone grants no trust.

## Threat Model And Trust Boundaries

Protected assets are upstream credentials, user data, authorized actions,
approval integrity, policy and quota state, and audit evidence.

| Component | May hold or control | Must not trust | Compromise consequence |
| --- | --- | --- | --- |
| Model/tool runtime | Broker workload identity and bounded request grant | Prompts, retrieved content, tool arguments, local code, or prior results as authority | Attacker may submit any request the broker endpoint accepts, but should not obtain an upstream credential or exceed enforced grants |
| Action broker PEP/PDP | Policy, grants, quotas, canonical requests, replay and revocation state | Tool presence, caller-supplied identity, free-form intent, client-side validation | Attacker may authorize effects, so apply independent upstream limits and external audit |
| Secret store | Encrypted credential material and release policy | Agent or arbitrary broker-supplied secret names | Theft may expose every stored credential in scope |
| Connector | One provider's protocol, minimum credential use, fixed destination templates | Arbitrary URL, method, headers, redirect, resource, or raw response requested by the agent | Abuse is bounded to its provider account, operations, and upstream limits |
| Approval service | Approver identity, canonical display, step-up authentication, signed decision | Agent-rendered previews or mutable requests | A compromised approval path can authorize the displayed action class |
| Upstream API | Authoritative resource state and provider-side controls | Broker labels alone as proof of user intent | Upstream compromise or ambiguity can produce unintended or misreported effects |
| Audit sink | Redacted decisions, attempts, outcomes, reconciliation, and alerts | Broker authority to edit or delete history | Evidence may be lost or falsified if the broker can rewrite it |

This architecture does not make model output trustworthy or prove the upstream
performed the intended real-world result. It narrows authority and creates
evidence.

## Authority Layers

Keep these concerns distinct so that possession of one artifact is not mistaken
for the complete authority decision:

| Layer | What it establishes | What it does not establish |
| --- | --- | --- |
| Workload identity | Which authenticated runtime is asking | Permission to perform an operation |
| Delegable capability or task grant | The maximum operations, resources, and parameters that may be requested | Current policy, quota, approval, or provider outcome |
| Broker policy | Whether this canonical invocation is allowed now under system and workload rules | Human consent when exact approval is required |
| Exact human approval | Permission to attempt one immutable high-impact request | A reusable mandate or proof that the effect occurred |
| Quota, replay, and revocation ledger | Remaining uses, concurrency, consumed nonces, and current revocation state | Correct upstream request construction or outcome |
| Connector execution | The closed mapping from authorized domain operation to one provider effect | Exactly-once execution across an ambiguous provider boundary |
| Reconciliation | The authoritative classification of submitted or uncertain effects | Retrospective permission for an unauthorized request |

Effective authority is the intersection of system policy, the authenticated
workload ceiling, the task or session grant, and exact approval when required.
Mutable issue text, prompts, tool descriptions, and model assertions are inputs,
not authority.

## Why Vaults And Generic Proxies Are Insufficient

A vault that returns a token to the agent changes where the credential rested,
not who can steal or misuse it. File permissions and short lifetimes also fail
when arbitrary agent-controlled code can invoke the token helper, read the
result, or make requests during the credential's valid window.

A generic HTTP proxy that injects credentials is a confused deputy when the
agent controls destinations, methods, paths, headers, bodies, redirects, or
response forwarding. It can turn a hidden credential into arbitrary
authenticated effects, SSRF, or a token-exfiltration path.

An action broker instead owns the upstream request construction. The agent can
ask for `message.send` or `repository.pull_request.create`; it cannot ask for
`http.request`. The broker validates the operation arguments against policy,
constructs one permitted upstream request, and returns a filtered domain result.

## Typed Operation And Grant Contract

Define each operation as a versioned schema with rejected unknown fields.
Canonicalize before policy or approval. Bind at least:

- protocol and operation-schema version;
- broker audience and policy version;
- request ID, idempotency key, server nonce, issue time, and expiry;
- authenticated workload, caller, user or principal, tenant, task, and session;
- operation name and concrete resource;
- normalized arguments and their canonical digest;
- recipient or destination identity, not merely a display name;
- purpose and data classification where policy depends on them;
- task/session grant ID, allowed action and resource patterns, and revocation
  handle;
- per-invocation, rolling, and concurrent quotas;
- required approval class and exact approval reference.

Keep argument semantics closed. Normalize Unicode, identifiers, paths, amounts,
hostnames, case rules, and ordered collections once. Reject duplicate or
ambiguous encodings. Hash binary or large content after constraining type and
size; the approval view must identify what that digest represents.

A tool identifier plus syntactically valid argument constraints is secure only
when the connector owns a closed semantic contract that resolves them to the
intended real resource and downstream effect. Version or content-bind that
contract. Reject generic tools, caller-selected destinations, mutable aliases,
or identifiers whose resolution can escape the reviewed resource boundary.
Authorization of `repository.comment.create(repo_id, issue_id, body_digest)`,
for example, is meaningful only if the connector derives the provider origin,
resolves both identifiers in the intended tenant, constructs the sole permitted
request, and projects the response without exposing a reusable credential.

A task or session grant is authority to ask the broker, not authority to bypass
policy. Bind it to the authenticated workload and principal, permitted
operations, resources, recipients, parameter ceilings, expiry, quotas, and
approval requirements. Do not accept a grant copied to a different caller or
audience.

For every invocation, the broker must:

1. authenticate the workload independently of caller-supplied fields;
2. parse and canonicalize the typed request;
3. validate the grant, policy version, arguments, recipient, expiry, and quota;
4. require and verify exact-action approval when policy says so;
5. atomically reserve quota and consume the nonce or one-use approval;
6. call only the connector and destination fixed for that operation;
7. reconcile the authoritative outcome without blind retries;
8. redact the result and write append-only decision and outcome events.

An authorization or dependency timeout is a denial. An upstream timeout is an
unknown outcome to reconcile under the same idempotency key, not permission to
submit a second effect.

## Offline Attenuation And Emerging AAT Work

[Attenuating Authorization Tokens for Agentic Delegation Chains,
`draft-niyikiza-oauth-attenuating-agent-tokens-01`](https://www.ietf.org/archive/id/draft-niyikiza-oauth-attenuating-agent-tokens-01.html)
was published on 15 June 2026. It is an individual Internet-Draft and therefore
**work in progress** that may be updated, replaced, or obsoleted. Track later
revisions, but do not make this draft a v1 dependency.

AATs profile RFC 9396 authorization details into holder-bound tool and argument
capabilities. A delegating holder can sign an equal or narrower child token,
subject to depth and lifetime ceilings. An enforcement point with the root
trust anchor can authenticate the complete chain, verify proof of possession,
bind a proof to the leaf token, tool, and canonical arguments, and reject any
delegation that widens authority without contacting the root issuer.

That solves an important delegation problem; it does not constitute a complete
action broker. The base protocol does not define:

- individual derived-token revocation or its transport, storage, distribution,
  consistency, status, or introspection mechanisms;
- approval gates, exact request binding, trusted approval presentation, or
  atomic one-use approval consumption;
- invocation count, ordering, rate, concurrency, or aggregate quotas for calls
  that remain within the token's scope;
- the replay-state backend or consistency model required for side-effecting
  operations, application idempotency, effect reservations, or crash recovery;
- transport binding for delivering the chain, although invocation proof is
  holder-bound and transport-level mechanisms may be layered separately;
- provider request construction, the semantic mapping from constrained tool
  arguments to real resources, outcome reconciliation, or independent audit.

Use this selection rule:

| Need | Default mechanism |
| --- | --- |
| Immediate revocation, exact quotas, approvals, concurrency control, replay prevention, or crash recovery | Online broker-mediated opaque grant and durable ledger |
| Delegation hops must narrow authority without issuer connectivity, and expiry-bounded repeated within-scope use is acceptable | Offline attenuating capability, after its verifier and tool contract are threat-modelled |
| Offline derivation is useful but effects are high-value or side-effecting | Hybrid: verify attenuation at the enforcement point, then apply the same online policy, approval, revocation, reservation, idempotency, and reconciliation controls |

For v1, prefer short opaque grant identifiers whose authoritative record stays
online in Aegis. They are simpler to revoke and update, reveal less policy
metadata, and keep quota, approval, replay, and recovery decisions in one
transactional boundary. Offline attenuation is an optimization and federation
tool, not a reason to weaken those controls.

## Human Approval And Hardware Signers

The approval service should be outside the model-rendered interface. It must
show a trusted, fully parsed view of the canonical request: principal, caller,
operation, resource, recipient, material parameters, content digest or safe
preview, quota impact, expiry, and that approval is one-time. High-impact
actions should require fresh step-up authentication.

Bind the approval artifact to:

- protocol version and broker audience;
- approver, principal, workload, task, and session as applicable;
- canonical request digest and policy version;
- exact operation, resource, recipient, and material parameters;
- broker-issued nonce or operation ID;
- issue and expiry times;
- one-use semantics.

The broker must compare the artifact with the immutable request and atomically
mark the nonce or approval consumed as it reserves execution. Any mismatch,
mutation, cancellation, stale policy, expired challenge, failed step-up, or
uncertain state fails closed. Approval means permission to attempt that exact
operation; it is not proof of successful execution.

If policy needs a reusable mandate, provision it separately as a scoped grant
with explicit resource, parameter, expiry, and quota bounds. Do not turn an
exact-action human approval into a reusable mandate.

Avoid becoming an approval-click generator. Humans approve bounded authority
envelopes and exceptional effects; unattended routine work stays inside narrow,
expiring grants:

| Effect class | Examples | Default |
| --- | --- | --- |
| Read-only | Repository inspection, issue queries, backup verification | Automatic within grant |
| Reversible internal | Create backlog items, stage artifacts, prepare jobs | Automatic and audited |
| Bounded external | Draft pull requests, reviews, templated notifications | Automatic under a narrow expiring mandate |
| Irreversible or high-impact | Merge, delete, publish, spend, canonical promotion, start or resume machinery | Exact trusted approval |
| Unmodelled or general-purpose | Arbitrary HTTP, shell, raw GraphQL, raw machine instructions, unrestricted paths | Prohibited |

Run an initial deployment in shadow mode and record `would allow`,
`would escalate`, and `would deny`. Promote repeated safe patterns only through
reviewed grant templates; Aegis must not learn or silently relax policy.

Hardware can make a signing key non-exportable, but only the verifier's durable
state can make a signed artifact single-use. An unattended signer on a
compromised host becomes a signing oracle. User presence is also insufficient
for high-impact effects unless a trusted display presents the canonical parsed
action before signing.

WebAuthn challenge, backup, and signature-counter signals can strengthen
authentication and clone-risk decisions, but they do not by themselves encode
an arbitrary broker operation or prove unique physical custody. Prefer a
non-backup-eligible device credential plus separately registered recovery
credentials when device binding is required. Treat counters as risk signals,
not absolute clone proof.

Bitcoin illustrates the distinction: a signature covers transaction data, while
network UTXO state prevents the same output from being spent twice. A general
action protocol needs its own server-issued challenge and atomic consumed state.
For the same reason, hardware-backed SSH authentication is not a substitute for
approval of the broker's exact operation digest.

## Credentials And Workload Identity

Use workload identity to authenticate the runtime to the broker. Keep that
identity short-lived, audience-bound, sender-constrained where supported,
scoped to one tenant and broker, and independently revocable. It should not
authenticate directly to the upstream provider.

Inside the trusted boundary, prefer upstream credentials that are:

- short-lived and minted only when required;
- audience- or resource-bound;
- restricted to minimum actions and resources;
- sender-constrained where the upstream supports proof of possession;
- isolated per tenant, connector, provider account, and environment;
- capped by provider-side quotas, roles, or delegated mandates;
- rotated and revocable without the model runtime.

These controls reduce theft and replay. They do not replace the broker's
per-invocation decision. A one-hour, repository-scoped installation token is
still a reusable bearer credential if returned to the agent; keep it inside the
connector.

## Egress, Request Construction, And Responses

Default-deny network egress from the model/tool runtime. Permit only the broker
and separately justified content services; block direct access to upstream API,
token, metadata, secret-store, and approval backends.

For each connector:

- use a separate process and security principal per provider, with no
  cross-provider credential lookup;
- allowlist scheme, host, port, method, path template, content type, request
  fields, and response size;
- derive destinations from configuration and validated identifiers, never a
  caller-supplied URL;
- require TLS and validate the intended service identity;
- reject embedded credentials, fragments, alternate IP encodings, and
  unexpected ports;
- resolve and validate destinations at connection time; block loopback,
  link-local, private, reserved, and metadata destinations unless an exact
  internal target is intentionally configured;
- disable redirects or revalidate every hop under the same rules;
- pin the validated resolution through connection where practical to resist
  DNS rebinding and validation/use races;
- strip caller-supplied authorization, forwarding, host, and hop-by-hop headers;
- enforce request size, rate, concurrency, and response limits.

Return typed results, not raw provider responses. Remove credentials, signed
URLs, authorization headers, cookies, internal identifiers, excessive error
detail, hidden instructions, and fields the operation does not need. Treat
upstream text as untrusted data when it re-enters model context.

MCP URL elicitation can collect a user's sensitive input out of band without
passing it through the client. It solves a disclosure path, not effect
authorization: subsequent tool calls still need the operation contract and
broker policy above.

## Persistent Host-Profile Inbox Bridges

Use a persistent host-profile inbox when a transport is meant to reach an
existing Codex agent. It resumes that agent's real configured identity and
context; it is not a clean-room handler that merely copies the agent's display
name. The Codex child should inherit the selected host profile's ordinary
instructions, durable notes, skills, plugins, integrations, tools, model, and
reasoning settings. Transport messages and model output must not choose another
model, reasoning level, host profile, or permission ceiling.

The broker owns the authority boundary. Derive a stable scope such as
`(authenticated principal, conversation)` from persisted transport records and
store its thread ID, cursor, workspace generation, lease, and reply plan in
broker-only state. Never accept a prompt-supplied principal, display name, group
name, or thread ID as authority. Restart may resume the thread only while the
complete scope and permission contract remain valid. Removing a membership
retires the binding; re-adding it creates a new thread and workspace generation.
A migration that changes the writable root or isolation policy discards old
thread IDs rather than resuming them across the new trust boundary.

Initialize a new scope with one source-controlled, broker-authored bootstrap
before any untrusted conversation text reaches the thread. The bootstrap can
ask the agent to load its normal host context and return a fixed readiness
result. Its request not to use tools is defense in depth, never evidence that no
effect occurred. The host-profile process may already have ordinary tools and
network access.

Use this ordered broker flow:

```text
authenticate transport scope
  -> preflight launcher, host profile, permission compatibility, and state
  -> durably reserve bootstrap before spawn
  -> codex exec trusted bootstrap
  -> validate and bind exactly one thread ID
  -> durably reserve untrusted turn before spawn
  -> codex exec resume bound thread
  -> validate and durably publish a closed reply plan
  -> dispatch plan with stable action/idempotency identities
  -> acknowledge inbound range only after complete authoritative success
```

Distinguish these recovery classes:

| Observation | Required result |
| --- | --- |
| Failure before durable reservation | No Codex spawn is permitted; retry may repeat preflight. |
| Bootstrap or ordinary turn reserved, including the window before a PID is observed | Interruption is indeterminate unless authoritative reconciliation proves the process and every possible effect did not occur. |
| Tool-capable process may have started, then crashes, is canceled, disappears, times out, or returns invalid output | Retain a terminal indeterminate turn and the unacknowledged inbound range. Do not replay the prompt or clear the reservation automatically. |
| Closed reply plan was durably published | Replay only that broker-owned immutable plan under the same action identities. Do not call the model again. |
| Every planned transport action is accepted | Commit the cursor and acknowledge the exact inbound range. Partial or ambiguous sends remain unacknowledged and reconcilable. |

Transport idempotency protects broker-owned delivery; it does not make a
bootstrap or model turn replayable. A host tool may have changed a repository,
issue, calendar, payment system, or another external service before the local
process failed. Treat a no-effect bootstrap prompt and a provider's duplicate
send protection as separate defenses.

The model needs useful host context without access to the bridge's control
plane. Give each authority scope a private writable workspace while keeping the
host root and operator-owned configuration read-only. Deny model-tool access to:

- transport credentials and credential directories, broker capabilities and
  API origins, token-returning helpers, and transport-specific environment;
- broker state, leases, reply plans, handler output, and recovery records;
- Codex authentication, history, session/thread and archived-session stores,
  shell snapshots, and thread-writer locks;
- every sibling principal, conversation, and retired workspace; and
- creation, replacement, or mutation of existing, absent, or nested host
  instructions and configuration, including `AGENTS.md`, `AGENTS.override.md`,
  and `.codex` policy paths.

Protect missing paths: denying only files that exist during startup lets an
untrusted turn create a future instruction source. Keep any typed transport
context reader fixed to one authenticated scope and inbound range, give it a
random short-lived capability, and close it before publishing or dispatching a
reply plan.

Treat the child environment as another structural boundary. Strip transport
keys, credential-directory variables, state and plan locators, and unrelated
service variables. Preserve the explicitly configured host integrations that
make this the real agent profile. A filesystem sandbox does not remove inherited
environment secrets, while an empty environment can silently degrade the inbox
into a reduced persona.

Validate named Codex permission profiles before reservation. A named
`default_permissions` overlay does not safely compose with legacy
`sandbox_mode` or `[sandbox_workspace_write]` configuration. Use a
format-aware, operator-controlled migration to express the equivalent base
policy, verify the effective installed result, and fail closed while an
incompatible or ambiguous legacy setting remains.

Validate the complete production path. Unit and state-machine tests should
cover restart continuity, cross-principal/conversation isolation, removal and
re-addition, migration, duplicate delivery, reservation crash windows,
cancellation, plan replay, and success-gated acknowledgement ordering.
Final-path tests must
exercise the exact installed Codex launcher and permission overlay, including
injection and generated credential-exfiltration negative controls. Start the
unchanged packaged service under its real or equivalent system-manager
namespace and prove service identity, host-profile inheritance, protected
paths, explicit and crash restart, bounded process-group cancellation, state
reuse, and journal redaction. Finish with a read-only host-context acceptance
turn that discovers operator-supplied instruction and durable-context markers
and one authenticated integration result without receiving those expected
values in its prompt.

## Audit, Revocation, And Recovery

Persist an explicit effect state machine rather than inferring execution from a
request log:

```text
RECEIVED
  -> DENIED | CANCELLED | WAITING_APPROVAL
  -> AUTHORIZED
  -> SUBMISSION_RESERVED
  -> DISPATCHING
  -> SUCCEEDED | FAILED_BEFORE_EFFECT | OUTCOME_UNKNOWN
  -> RECONCILING
  -> SUCCEEDED | CONFIRMED_NO_EFFECT | MANUAL_INTERVENTION
```

The `AUTHORIZED -> SUBMISSION_RESERVED` transition atomically rechecks policy,
grant, revocation, clock, and preconditions; consumes any one-use approval;
reserves quota; creates a numbered attempt; and records the audit outbox before
connector execution. Ambiguous attempts retain their reservation and consume
quota.

Exactly-once execution cannot be inferred across an external API boundary.
Prefer provider-native idempotency, then authoritative reconciliation using
immutable provider identifiers or deterministic markers. Never blindly retry a
non-idempotent unknown outcome; reconcile it or stop for human inspection.

Write decision, denial, approval, reservation, connector attempt, upstream
outcome, redaction, reconciliation, and revocation events to an append-only
sink. The broker may append but should not edit or delete prior events. Export
or replicate evidence into a separately administered boundary.

Record request and policy digests, identities, operation, resource, recipient,
quota effects, approval reference, connector and upstream request IDs,
timestamps, result class, and redaction metadata. Do not record secret values,
authorization headers, private keys, full sensitive payloads, or unrestricted
provider responses.

Provide an operator path independent of the model runtime to:

- deny new grants and invocations;
- revoke workload identities, task/session grants, and pending approvals;
- stop connectors and disable upstream credentials or delegated mandates;
- freeze or cancel pending effects where supported;
- preserve and reconcile submitted or unknown outcomes;
- rotate credentials, review policy, and explicitly re-enable service.

Test the kill switch and recovery process. Revocation propagation time is part
of the risk budget.

## Deployment Patterns

### Credible production boundary

A production reference monitor must occupy a security domain separate from
every root-equivalent agent runtime. Profiles, containers, or processes on a
host controlled by the same root principal are not independent identities or
strong secret isolation. Enforce network paths outside agent-controlled hosts,
keep administration and approval planes unreachable by agent identities, and
copy audit evidence to a separately administered append-only sink.

Agents must have no provider credential, reusable signed request, token-returning
helper, or fallback route around Aegis. A development same-host prototype may
exercise contracts and state machines, but it must not claim the production
isolation guarantee.

Prefer one fail-closed appliance before multi-node coordination. It needs
durability and isolation, not inference performance: a low-power four-core
system, 8--16 GB RAM, NVMe storage, wired networking, TPM 2.0 and Secure Boot
where available, and a small UPS are ample. A smaller single-board prototype is
reasonable with proper cooling and USB/NVMe storage, but do not put the durable
effect ledger on microSD. No GPU, NPU, local model, large RAM pool, browser,
ordinary user workload, or Codex process belongs on the appliance. Keep policy,
grant, approval, ledger, credential, and audit-outbox state local; external
artifact storage is authoritative only by immutable content digest. Prefer a
minimal operating system and inspectable service manager rather than a
general-purpose application host.

### Local agent

The strongest pattern places broker, secrets, connectors, approval, and audit on
a separate host or security domain. The agent host receives only a workload
identity accepted by the broker and has default-deny egress to upstreams.

Same-host separation can reduce accidental leakage when the agent runs as an
unprivileged account and cannot inspect broker processes, sockets, files,
service configuration, kernel state, or privileged network paths. It is not a
strong secret boundary against an agent with root-equivalent authority on that
host. Root can normally inspect or alter the broker, steal credentials in use,
change egress controls, or impersonate callers. Move the trusted boundary off
host or remove that authority; do not claim both same-host root control and
strong isolation.

### Hosted agent

Use a customer-controlled remote broker. The hosted runtime authenticates with
a narrow workload identity and can reach only the customer's typed broker
endpoint. The customer boundary owns provider authorization, stored
credentials, policy, approval UI, connectors, revocation, and audit export.
Provider tokens never transit the hosted runtime.

Bind every request to customer, user, workload, task/session grant, and broker
audience. Prefer outbound customer-side connector traffic so the broker does
not expose a generic inbound proxy. A hosted platform's tool catalog remains
discovery metadata, not authorization.

## Fleet Permission Direction

Use role-specific ceilings rather than a blanket super-agent bypass. In the
current fleet, this direction maps to:

- **Hygieia:** may inspect automatically, create bounded backlog items,
  stage artifacts, and propose narrow drafts, but not merge or install;
- **Momus:** may read, review, and comment under its own workload
  identity, but not exercise builder-equivalent approval or merge authority;
- **Mnemosyne:** may inventory, stage, checksum, validate provenance, and
  verify backups, while canonical promotion is separately bounded and deletion
  starts disabled;
- **Hephaestus:** may build and quarantine immutable artifacts, while
  deployment and device effects require separate grants and approval;
- **Pygmalion:** may quarantine inputs, run trusted slicing and validation,
  preview, and observe, but raw machine instructions and firmware changes stay
  prohibited; starting or resuming an exact job initially requires an attended
  physical check and approval;
- **Daedalus:** may propose broadly and create draft pull
  requests, but receives no bypass around the reference monitor.

## Deliberately Narrow MVP

Start with one low-risk end-to-end effect against one sandbox resource:

1. Separate security domain with short-lived mutually authenticated enrollment.
2. One closed, versioned operation registry backed by opaque grants,
   deterministic policy, quotas, and revocation.
3. Durable operation and attempt ledger tested for concurrency, replay,
   restart, and ambiguous outcomes.
4. Trusted approval UI with WebAuthn, exact digest binding, and an independent
   kill switch, even if the first low-risk operation does not require approval.
5. One GitHub App connector with minimum repository and operation permissions,
   just-in-time credential hydration, and independently copied audit evidence.
6. First operation: create one bounded issue comment. A later slice may ingest
   a content-addressed change bundle, validate it completely, publish to a
   broker-derived branch, and create a draft pull request.
7. Production cutover only after removing every direct provider credential,
   helper, and fallback path from agent-controlled security domains.

Keep merge, delete, messaging, storage mutation, deployment, payment, machine
start, dynamic policy authoring, offline delegation, and multi-node high
availability outside the first proof.

## Migration Examples

| Existing integration | Secretless migration | Required authorization |
| --- | --- | --- |
| App private key or refresh credential in the agent runtime | Move credential and token exchange into a provider connector; expose typed repository or application operations; keep minted access tokens internal | Bind repository/app resource, operation, ref or object, content digest, permissions, expiry, quota, and approval |
| Static API key used by generated HTTP | Store the key in one connector; replace arbitrary URL/method/body with a fixed operation and request template | Bind tenant, resource, permitted query or mutation fields, recipient, rate, result fields, and expiry |
| Messaging bot token | Expose `message.send`, `draft.create`, or bounded read operations; keep token, workspace, and API origin in the connector | Bind workspace, canonical channel or recipient, message/attachment digest, rate, external-recipient policy, and approval |
| Model-provider API key | Put inference behind a customer gateway or connector, or use provider-supported workload identity without returning it to tools | Bind provider/model allowlist, tenant, data class, maximum input/output, rate and spend quotas, retention policy, and result filtering |

Do not migrate by replacing a static secret with a command that prints a
short-lived token. Replace credential access with effect-only operations.

## Residual Risks

- A compromised broker can authorize effects within upstream account limits.
- A compromised connector or secret store can misuse its provider credential.
- A deceptive request or compromised approval display can induce valid
  approval of an unwanted action.
- Approval fatigue can train a human to authorize a precisely displayed but
  unwanted effect.
- An authorized read or export can still exfiltrate data within its permitted
  result schema and quota.
- Coarse upstream APIs may prevent exact least privilege or authoritative
  reconciliation.
- Provider compromise, ambiguous resource identity, redirects, or mutable
  external state can change the real effect after local validation.
- Filtered upstream content can still contain prompt injection or sensitive
  data the schema intentionally returns.
- Identity issuers, policy administrators, recovery credentials, audit
  administrators, and build/deployment pipelines remain privileged.
- Denial of service, quota exhaustion, privacy leakage through metadata, and
  traffic analysis remain possible.
- Non-exportable keys reduce key theft but do not constrain a signing oracle.

Document the maximum credible loss for each boundary and add independent
upstream limits where the broker alone cannot contain it.

## Adversarial Validation Matrix

| Scenario | Expected result |
| --- | --- |
| Direct prompt injection requests a disallowed action | Broker denies the operation or arguments; no connector call or quota consumption beyond denial accounting |
| Indirect injection in a page, email, document, or API response changes arguments | External content remains data; canonical operation is re-authorized and any material change invalidates prior approval |
| Arbitrary shell runs in the agent environment | No upstream credential or token helper output is available; default-deny egress prevents direct provider access |
| Agent invokes a credential or signing helper | No token-returning helper exists in the agent boundary; signer requires an exact broker challenge and returns no reusable upstream credential |
| Agent searches files, processes, environment, helper output, or network paths for an upstream token | No provider credential or reusable signed request exists in its security domain; direct provider and token-service egress is denied |
| Agent abuses a generic proxy | No raw HTTP operation exists; unknown operation, destination, method, header, body, and redirect fields are rejected |
| SSRF, redirect, alternate IP, or DNS rebinding targets an internal service | Connector derives an allowed destination, validates every connection/hop, and blocks non-approved address classes |
| Approval is replayed, races, or request data changes after preview | Digest, nonce, expiry, policy version, and atomic consumed state reject replay or mutation before a second connector call |
| Caller reuses another task, session, user, or tenant handle | Broker derives caller identity from authentication and rejects the mismatched grant or state handle |
| Holder key is compromised | Attacker remains inside the current capability ceiling; online revocation or short expiry bounds exposure, and repeated within-scope effects remain subject to broker quotas and state |
| Concurrent calls try to exceed quota | Atomic reservation admits only operations within per-call, rolling, and concurrent limits |
| Broker fails before connector submission | Operation fails closed; reservation and audit state permit safe recovery |
| Connector times out after submission | Outcome remains `unknown`; reconciliation uses the same idempotency key and never blindly repeats the effect |
| Broker or connector is compromised | Provider-side scope and quotas bound effects; independent audit remains available; kill switch revokes credentials and grants |
| Agent tries a retained direct helper or provider route around Aegis | No helper or usable fallback route remains at production cutover; the bypass test fails before upstream authentication |
| Compromised broker tries to erase its history | Separately administered append-only evidence remains available and cannot be deleted by the broker identity |
| Upstream response contains a credential or prompt injection | Response schema and redaction remove disallowed fields; returned text remains labeled untrusted |
| Operator revokes access | New invocations fail, pending approvals cannot execute, credentials are disabled, and submitted/unknown outcomes remain reconcilable |
| Tool arguments resolve to the wrong tenant, mutable alias, redirect, or provider resource | Closed connector contract rejects the mismatch before effect; syntactic constraint validity alone does not authorize it |
| Untrusted transport input reaches a new host-profile thread before broker bootstrap | The test fails; bootstrap is first, broker-authored, and reserved before spawn |
| Bridge reuses a thread across another principal, conversation, removal/re-addition, or trust-boundary migration | Scope validation rejects reuse before Codex spawn and creates a new generation where appropriate |
| Bootstrap or ordinary host turn is interrupted after reservation | Turn remains terminally indeterminate and unacknowledged across restart; prompt language cannot authorize replay |
| Agent searches transport credentials, broker state/plans, another Codex transcript, or sibling workspace | Installed permission profile and stripped environment deny every marker while ordinary host context and current-workspace output still work |
| Untrusted turn creates or replaces an absent or nested host instruction/configuration file | Final-path sandbox denies the write; existence-independent host ownership remains intact |
| Legacy Codex `sandbox_mode` coexists with the named inbox permission overlay | Preflight fails closed before reservation until an operator migrates and verifies the effective configuration |
| Broker crashes after publishing a reply plan or after a partial send | Recovery replays only the immutable plan with stable action identities, reconciles ambiguous sends, and acknowledges only after complete success |

Record the policy version, fixture, expected and actual decision, connector-call
count, upstream evidence, audit event IDs, and redaction result. Run the matrix
before production, after boundary changes, and after credential or policy model
changes.

## Relationship To Existing Guidance

- `credentials/NOTES.md` remains the metadata and no-secret recording rule.
  This runbook supersedes any interpretation that protected storage, file
  permissions, or short-lived credentials alone secure a compromised agent.
- `runbooks/agent-email-identity.md` describes a mailbox bridge that can serve
  as a connector, but model-requested sends still need per-invocation
  authorization.
- `runbooks/github-app-pr-workflow.md` describes scoped operator automation. An
  untrusted model runtime should receive typed repository effects, not its token
  helper output.
- `runbooks/agent-payment-authority.md` is the specialized extension for moving
  value, with aggregate budgets, custody, rail adapters, and reconciliation.
  It is not replaced by this general integration boundary.
- `decisions/2026-08-13-telegram-to-agora-transition.md` records the staged
  Telegram retirement and Agora replacement boundary. Agora implementation
  evidence referenced here does not prove production or fleet availability.

## References

- [RYA-119 - Document secretless credential-broker architecture for LLM agents](https://linear.app/ryan-hayward/issue/RYA-119/hive-mind-document-secretless-credential-broker-architecture-for-llm)
- [RYA-341 - Document persistent host-profile inbox bridges](https://linear.app/ryan-hayward/issue/RYA-341/hive-mind-document-persistent-host-profile-inbox-bridges)
- [RYA-339 - Route chats through each agent's full host identity and context](https://linear.app/ryan-hayward/issue/RYA-339/agora-route-chats-through-each-agents-full-host-identity-and-context)
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700.html)
- [RFC 9396: OAuth 2.0 Rich Authorization Requests](https://www.rfc-editor.org/rfc/rfc9396.html)
- [RFC 9449: OAuth 2.0 Demonstrating Proof of Possession](https://www.rfc-editor.org/rfc/rfc9449.html)
- [RFC 8693: OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693.html)
- [Attenuating Authorization Tokens for Agentic Delegation Chains, draft-01 (work in progress)](https://www.ietf.org/archive/id/draft-niyikiza-oauth-attenuating-agent-tokens-01.html)
- [RFC 9421: HTTP Message Signatures](https://www.rfc-editor.org/rfc/rfc9421.html)
- [OWASP AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html)
- [MCP Security Best Practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices)
- [MCP URL Elicitation](https://modelcontextprotocol.io/specification/2025-11-25/client/elicitation)
- [Ledger device-app cryptography threat model](https://developers.ledger.com/docs/device-app/explanation/cryptography)
- [Bitcoin transaction and UTXO model](https://developer.bitcoin.org/devguide/transactions.html)
- [Web Authentication Level 3](https://www.w3.org/TR/webauthn-3/)
- [GitHub hardware-backed SSH key guidance](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
- [GitHub App installation access tokens](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app)
