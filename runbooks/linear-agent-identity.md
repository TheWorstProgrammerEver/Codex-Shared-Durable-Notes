# Linear Agent Identity

Use a Linear app user when a durable agent or unattended service needs its own
visible actor, audit trail, team access, and revocation boundary. A different
credential alone does not create a different actor: personal API keys and
user-authorized OAuth or MCP sessions still attribute mutations to the human
user who authenticated them.

## Identity Model

Prefer one private OAuth application per durable agent identity. Set the
application name and icon to the identity users should see, keep its
distribution private to the intended workspace, and install or authorize it
with `actor=app`. Linear then performs mutations such as issue creation,
comments, and status changes as that app user.

Do not use one fleet-wide app when agents need separate attribution or
revocation. Separate app users provide separate visible identities, workspace
installation IDs, client secrets, tokens, team grants, and kill switches.

These mechanisms are not equivalent:

- A personal API key acts as its human owner. Use it only as a temporary
  operator fallback or when the workflow intentionally acts as that human.
- OAuth with the default `actor=user` acts as the authorizing human. Use it for
  interactive work intentionally performed as the signed-in user.
- OAuth authorized with `actor=app`, and tokens from the client-credentials
  grant, act as the installed app user. Use them for durable agents and service
  accounts that need distinct attribution.
- `createAsUser` and `displayIconUrl` only add an upstream name and avatar to a
  supported app mutation. They do not create a separate agent identity,
  credential, team grant, or revocation boundary.

An email-backed Linear member or guest remains a fallback when a workflow
actually requires an interactive Linear login or a member-only capability.
Do not provision one merely to make API comments look distinct. An app user is
installed and managed as an application rather than signed in as a human, and
does not consume a billable user seat.

## Provisioning

1. Create a private OAuth application for the durable agent. Give it a stable,
   recognizable name and icon. Keep recovery and application administration
   with workspace administrators.
2. Enable only the grant types the integration needs. Authorization-code OAuth
   is always supported. Enable client credentials for an unattended worker.
3. For an authorization-code installation, include `actor=app` in the
   authorization URL. An administrator must approve the workspace-scoped app
   installation. Do not use the deprecated `actor=application` value for a new
   integration.
4. Request the narrowest ordinary scopes that cover the worker's reads and
   mutations. Use a targeted create scope instead of broad `write` when it is
   sufficient.
5. Treat `app:assignable` and `app:mentionable` as optional capabilities. Add
   them only when users must delegate issues to or mention the app. App actors
   cannot request the `admin` scope.
6. Restrict the installed app to the intended teams. A newly minted client
   credentials token initially has access to all public teams; narrow the app's
   team access from its app details after generation and verify the effective
   result before enabling the worker.
7. Query `viewer { id name }` with the app token and record the non-secret
   workspace-specific app-user ID and name with the integration's credential
   metadata.

The application definition may be kept as a secretless manifest when that
helps reproduce display and grant-type configuration. Keep client IDs where
local policy permits non-secret integration metadata, but never commit client
secrets, authorization codes, access tokens, refresh tokens, or API keys.

## Unattended Client Credentials

Use the OAuth `client_credentials` grant for a poller or service that cannot
complete an interactive user flow. Linear issues an app-actor access token
without a refresh token; the documented lifetime is 30 days.

The service should:

- mint a token during startup or just before first use, then pass it through
  the expected-viewer gate before any worker read/write cycle;
- keep the client secret in a protected secret store or service credential
  facility, readable only by the owning service identity;
- keep access tokens out of command arguments, environment dumps, logs, issue
  comments, durable notes, crash reports, and metrics;
- cache a token only in protected runtime state when reuse is needed;
- on a Linear `401`, discard the rejected token, request one replacement, and
  retry the original idempotent read or safely reconciled mutation;
- stop and alert rather than looping indefinitely when replacement fails.

Scope changes are a credential event. Requesting a client-credentials token
with different scopes revokes the app's existing app-actor tokens. Rotating the
client secret also invalidates its client-credentials tokens. Plan both changes
as controlled cutovers, not invisible configuration edits.

## Expected Viewer Gate

Every unattended worker must bind both fresh and cached bearer tokens to the
configured app actor before the worker performs its first GraphQL or MCP
read/write cycle. Use the
[`linear-agent-oauth`](https://github.com/TheWorstProgrammerEver/codex-skills/tree/main/linear-agent-oauth)
skill for local credential-file checks, token minting, viewer validation,
attribution probes, revocation tests, and redacted diagnostics. This runbook
defines the runtime contract; do not copy secret-handling details into shared
notes.

Record only non-secret expectation metadata with the worker's protected
credential descriptor:

- expected Linear workspace app-user ID;
- expected Linear app-user display name;
- expected OAuth client ID when local policy treats it as non-secret
  integration metadata;
- expected token endpoint and audience or API host;
- expected scopes, team grants, and rotation or cutover generation.

No secret, access token, refresh token, authorization code, API key, client
secret, private key, private host fact, or local filesystem path belongs in
shared notes, issue comments, pull requests, validation records, cache metadata,
or examples. Keep protected runtime state and credential locations private to
the service owner.

On startup, restart, rotation, or app-identity cutover, the worker should:

1. load the expected non-secret metadata before reading any cached token;
2. reject any cache whose client metadata, token endpoint, audience, scopes, or
   generation differs from the configured expectation;
3. query `viewer { id name }` with a reusable cached token before first use;
4. mint a replacement token when no acceptable cache exists or when a cached
   token receives `401`, then query `viewer { id name }` before first use;
5. compare both returned viewer fields exactly with the expected app-user ID
   and name;
6. enable GraphQL or MCP mutations only after the viewer check and intended-team
   access check pass for the token that will be used;
7. invalidate and replace the cache on any metadata or viewer mismatch, then
   stop the worker before mutation if the replacement still differs; and
8. record only bounded non-secret validation evidence: timestamp, expected
   viewer ID/name, observed viewer ID/name, cache generation, endpoint class,
   pass/fail result, and follow-up action.

Path names, credential-file names, app display names, client IDs, successful
token minting, successful bearer reads, and cache freshness are not proof of
the Linear actor that will author mutations. A token is usable for unattended
writes only after the runtime process proves the actual `viewer { id name }`
matches the configured expected app user.

## GraphQL And MCP

Use the same app OAuth bearer token with Linear's GraphQL API and with the
hosted Streamable HTTP MCP endpoint:

```text
Authorization: Bearer <app-oauth-access-token>
```

- GraphQL: `https://api.linear.app/graphql`
- Read-write MCP: `https://mcp.linear.app/mcp`
- Structurally read-only MCP tool surface: `https://mcp.linear.app/mcp/readonly`

The MCP endpoint accepts OAuth access tokens directly, so interactive MCP tools
and an unattended GraphQL worker can share the same visible app identity when
they are intentionally given tokens from the same per-agent application. The
client must support supplying a bearer token without replacing it through an
interactive user OAuth flow.

Do not confuse endpoint selection with token authority. The `/readonly`
endpoint exposes only read tools; a read-scoped token also prevents writes at
the API authorization layer. Prefer both when rolling back an interactive tool
to read-only operation.

## Verification And Cutover

Use a disposable issue in an intended test team. Preserve only identifiers,
timestamps, and outcomes in the validation record; do not preserve tokens or
secret-bearing request output.

1. Exercise the expected-viewer gate for both cache paths: a reusable cached
   token and a freshly minted replacement token. Confirm each accepted token's
   `viewer { id name }` is the expected app user, not the installing
   administrator, agent operator, or another app.
2. Read one intended-team issue and attempt to read a non-granted private-team
   issue. Confirm the first succeeds and the second is absent or denied.
3. Create a disposable comment with the app token. Inspect Linear's activity
   UI or query the comment author and confirm attribution to the app user.
4. Move the disposable issue to another test status, then restore it. Confirm
   both status mutations are attributed to the app where Linear exposes actor
   history.
5. Connect to `https://mcp.linear.app/mcp` with the same app bearer token. Read
   the disposable issue and perform a reversible comment or status mutation;
   confirm the same app attribution.
6. Revoke one disposable access token and confirm it receives `401` from
   GraphQL and MCP. Mint a replacement and confirm access returns without
   widening team permissions.
7. In a separate rotation rehearsal, rotate the client secret and confirm the
   old client-credentials token and old secret no longer work. Update the
   service's protected credential, clear stale cache state, restart the worker,
   and require the expected-viewer gate plus a visible app-authored mutation
   before enabling unattended operation.
8. During an app-identity cutover, stop the old worker first, install the new
   expectation metadata and credential, reject any old-app cached token, and
   restart only after the service's actual bearer actor and mutation
   attribution match the intended app user.
9. Remove test comments and restore the issue's original status when the test
   environment permits cleanup.

Keep manual comment signatures only until app attribution is proven. Once the
author and activity history show the correct app user, remove signatures from
routine automation so one authoritative actor identity is presented.

## Revocation, Rotation, And Rollback

Maintain non-secret credential metadata for each agent: application name,
expected workspace app-user ID and name, owner, scopes, team grants,
secret-store category, rotation date, and revocation procedure. Never copy the
credential value, a private host fact, or a local path into shared notes.

For routine rotation, mint and validate a replacement token before retiring
the old token when Linear's same-scope parallel-token behavior permits it.
Run the expected-viewer gate against the replacement and either update cache
metadata to the new generation or clear the cache entirely before restart.
Changing scopes or rotating the client secret invalidates existing tokens, so
stop the worker, apply the change, install the replacement secret, re-run the
viewer, access, and attribution checks, then restart it.

For immediate revocation, stop the worker and interactive clients, revoke the
token or remove the app's team/workspace access, and verify rejected GraphQL
and MCP requests. Rotate the client secret if its confidentiality may have been
lost. Inspect recent app-authored mutations before restoring service.

If app attribution, expected-viewer binding, or authorization is wrong, fail
closed:

1. Stop writes and preserve non-secret validation evidence.
2. Remove the app token and any mismatched cache from workers and MCP clients.
3. Continue essential inspection through the read-only MCP endpoint with a
   read-scoped user OAuth session, or pause automation entirely.
4. Use a personal API key or email-backed member/guest only as an explicit,
   time-bounded fallback. Record that actions will be attributed to that human
   account and revoke the fallback credential after recovery.
5. Correct the app installation, scopes, and team grants; repeat the full
   verification sequence before restoring writes.

## Developer Preview Boundary

Linear's app actor authorization and ordinary app-authored issue, comment, and
status mutations are documented in the standard OAuth guidance. They do not
require the agent-session interaction model.

Linear for Agents APIs are separately marked Developer Preview. Treat agent
session events, activity streaming, mention-triggered sessions, and delegation
workflows as preview capabilities whose contracts may change. The optional
`app:mentionable` and `app:assignable` scopes belong to that interaction shape;
omit them when a background worker only polls and performs ordinary API
mutations.

## Official References

- [OAuth actor authorization](https://linear.app/developers/oauth-actor-authorization)
- [OAuth 2.0 authentication](https://linear.app/developers/oauth-2-0-authentication)
- [OAuth application manifests](https://linear.app/developers/oauth-app-manifests)
- [Linear for Agents: Getting Started](https://linear.app/developers/agents)
- [AI Agents in Linear](https://linear.app/docs/agents-in-linear)
- [Linear MCP server](https://linear.app/docs/mcp)
