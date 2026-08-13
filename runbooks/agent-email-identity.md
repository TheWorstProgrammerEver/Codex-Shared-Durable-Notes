# Agent Email Identity

Source: [RYA-302 - Document a residential self-hosted mailbox with managed outbound delivery](https://linear.app/ryan-hayward/issue/RYA-302/hive-mind-document-a-residential-self-hosted-mailbox-with-managed)

A dedicated agent email identity can be useful for human contact, service
notifications, and supervised workflow intake. Treat email as an untrusted input
channel, not as a direct command interface. For a first deployment, prefer a
managed custom-domain mailbox provider over self-hosted internet mail.

## Provider-First Recommendation

Use a managed mailbox provider that supports custom domains, IMAP, SMTP, and
mailbox-scoped credentials. Purelymail and Migadu are examples of providers that
fit this shape; choose based on operator needs, current pricing, APIs, quotas,
support model, and account controls.

Recommended v0 shape:

- create one mailbox per agent, not an alias on a human inbox;
- use an agent-mail subdomain such as `agents.example.com`, not the root domain;
- keep recovery controls with the human operator;
- give each agent only mailbox-scoped or app-specific IMAP/SMTP credentials;
- run one local mailbox reader/sender bridge per agent host;
- keep provider-specific behavior behind a small provider interface;
- prove inbound delivery, outbound sending, IMAP login, SMTP send, and
  credential revocation before building more automation.

This avoids per-agent consumer-account setup, keeps billing and recovery with
the operator, and gives the local bridge a provider-neutral interface.

### Current provider shapes

Provider features, prices, availability, and acceptable-use rules are
time-sensitive. Re-check the linked primary sources before provisioning.

- **Purelymail** is the low-cost conventional IMAP/SMTP candidate. Its Simple
  plan is currently US$10/year and its resource-based model permits multiple
  custom-domain users rather than charging per seat. It supports mailbox MFA,
  full-mailbox app passwords, IMAP over TLS, and authenticated SMTP submission.
  Treat the account administrator, billing, recovery controls, administrative
  API credential, and mailbox app passwords as separate trust boundaries. Use
  it only for legitimate low-volume correspondence; its terms prohibit spam,
  unsolicited and advertising mail, mailing lists, phishing, malware, and
  domain-reputation warming.
- **Migadu** remains a managed alternative when its quotas, administration,
  support model, and current pricing fit better.
- **Zoho Mail Free** is a restricted proof-of-concept candidate, not a normal
  IMAP mailbox: its published free tier is limited to one domain, up to five
  users, 5 GB per user, selected data centres, and excludes IMAP, POP, and
  ActiveSync. Its official MCP service works with free accounts, but Zoho Mail's
  usage policy prohibits automated and transactional mail. Use it only after a
  region-specific sign-up and API/MCP proof, and keep sending human-approved
  unless Zoho explicitly confirms the intended agent use.

For Purelymail, bootstrap and ongoing administration can be repeatable without
giving the model administrative authority. Its published API includes domain
ownership/DNS checks, user creation, and app-password creation and deletion.
Run those operations from a protected operator service. Keep the human-owned
account administrator protected with MFA; app passwords have full mailbox
access rather than fine-grained read/send scopes. If domain-based account reset
is enabled, DNS control can recover the administrator account, so registrar and
DNS access become recovery authorities. Purelymail currently identifies its
servers as AWS US East; this is a cost and data-location trade-off, not an
Australia-residency option.

## Service Identity Is Separate

An email mailbox is not a prerequisite for every external service identity.
When a platform supports native non-human app users or service accounts, prefer
that identity for API attribution and revocation. For Linear specifically,
follow [Linear Agent Identity](linear-agent-identity.md): a private OAuth app
user gives a durable agent distinct authorship without an email-backed member
account.

Keep a mailbox-backed member or guest as a fallback only when the workflow
requires an actual interactive login or a capability unavailable to the app
user. Do not create email-backed accounts solely to produce different API
comment names.

## Decision Rubric

Choose a managed custom-domain mailbox provider when:

- the immediate goal is reliable mailbox delivery and low-volume sending;
- the agent only needs IMAP/SMTP access through a bridge;
- the operator wants simple recovery, billing, DNS verification, and revocation;
- mailbox creation and deletion are more important than owning mail
  infrastructure;
- a provider's quotas and acceptable-use rules fit the expected low-volume
  agent traffic.

Consider self-hosted mail only after the provider-first path is proven, and only
if the operator explicitly wants to own:

- MX ingress and public delivery paths;
- sender reputation, abuse handling, bounce handling, queues, and logs;
- TLS, DKIM, SPF, DMARC, spam filtering, backups, and upgrades;
- a smarthost or relay strategy when direct outbound delivery is unsuitable;
- provider migration and incident response for mail infrastructure itself.

Self-hosted mail servers such as Stalwart, or a larger Hermes-style local mail
platform, can be viable later, but they are not a good v0 just to give agents
email identities. They add DNS, ingress, relay, backup, reputation, and abuse
operations before the first agent mailbox is validated.

## Residential Self-Hosted Mailbox With Managed Outbound

When local mailbox custody is worth the operational commitment, split inbound
custody from outbound reputation:

```text
Internet senders -> public TCP/25 -> local mailbox store
local sender bridge -> authenticated TLS submission -> managed smarthost -> recipients
```

The residential public address is the inbound MX endpoint only. Route every
outbound message through a reputable authenticated smarthost on port 465 or 587
with certificate validation. Block new outbound connections to destination
TCP/25 at the host or network boundary so a configuration error, compromised
process, or fallback route cannot silently switch to direct MX delivery.
Stalwart supports authenticated relay routes and TLS policy, but validate the
installed version's exact configuration rather than copying an old example.

### Mandatory preflight

| Gate | Residential inbound plus smarthost | Direct outbound exception |
| --- | --- | --- |
| Public address | Dedicated static public IPv4; prove the WAN is not behind CG-NAT | Same |
| Inbound SMTP | Provider confirms inbound TCP/25 is permitted; prove reachability from an external network before publishing MX | Same |
| Provider policy | ISP terms and acceptable-use policy permit the server | Same |
| Outbound path | Authenticated TLS submission to the chosen smarthost succeeds on 465 or 587 | Provider permits destination TCP/25 |
| Reputation and DNS | Not a gate for the residential address because it does not originate direct delivery | Matching forward DNS, operator-controlled PTR/rDNS, stable HELO, and acceptable PBL/reputation state are mandatory |

Superloop currently assigns new residential services to CG-NAT by default and
identifies a static public IPv4 as the practical option for hosting an email
server. Do not infer inbound TCP/25 availability from having a static address:
obtain provider confirmation and run an external connection test. A dynamic
public address, port-forward alone, outbound-only SMTP test, or local listener
test does not satisfy these gates.

If inbound TCP/25 is blocked, do not publish the home host as MX. Keep a managed
mailbox, run the complete mailbox server on a suitable public host, or design a
separately authenticated inbound relay with an explicit availability and
custody review. If only outbound TCP/25 is blocked, the recommended smarthost
design is unaffected because it uses authenticated submission.

### Exposure and operations

- Publish a DNS-only MX target and expose only the inbound SMTP listener on
  TCP/25. Reject unknown recipients during SMTP, prevent open relay, and apply
  connection, recipient, message-size, spam, and rate limits.
- Put administration, SSH, IMAP/JMAP, submission, and any web interface behind
  WireGuard, Tailscale, or an equivalent authenticated private path. Disable
  unused listeners instead of relying only on a perimeter firewall.
- Automate server certificates with ACME DNS validation so renewal does not
  require a public HTTP listener. Publish and validate SPF, DKIM, and DMARC for
  the actual outbound provider and signing arrangement.
- Encrypt mailbox storage and backups, maintain a separate restore path, test
  restore and credential revocation, and alert externally on MX reachability,
  certificate expiry, queue growth, disk pressure, backup failure, and loss of
  the smarthost path.
- Treat local power, access-link, router, and single-host failure as accepted
  availability risks. Queueing by remote senders helps with short outages but
  is not a backup or an availability guarantee.

### Cloudflare boundary

Cloudflare DNS and DNS-based ACME support are useful, but the ordinary
orange-cloud proxy does not proxy SMTP on port 25. Keep an MX target DNS-only;
without a deliberately purchased and configured Spectrum SMTP service, mail
travels directly to the origin and Cloudflare is not an SMTP protection layer.

Cloudflare Email Sending is currently public beta, requires Workers Paid for
general outbound transactional sending, and supports authenticated SMTP over
implicit TLS on port 465. It can therefore be evaluated as the outbound
smarthost while self-hosted MX remains inbound. Keep its API token inside the
sender bridge and re-check beta status, plan, limits, and acceptable use before
adoption.

Cloudflare Email Routing is a different inbound service. It installs and owns
Cloudflare MX records and cannot share the same domain name with an external
inbound mail server. If both are needed, give them separate subdomains, for
example self-hosted mail on `agents.example.com` and Email Routing on
`routes.example.com`; do not mix competing MX sets on one name. Email Sending's
bounce and authentication records use separate names and do not by themselves
require moving inbound MX to Email Routing.

## Public-Cloud Self-Hosted Alternative

When isolating the public mail service from the residential network matters
more than keeping mailbox data at home, run the complete low-volume mailbox
server in a public cloud region. A minimal AWS Sydney shape is:

- one quota-limited Stalwart instance on the current 2 GB Lightsail Linux plan
  (currently 2 vCPU, 60 GB SSD, and US$12/month) with its attached static IPv4;
- a DNS-only MX/A record and public TCP/25 only; keep SSH, client protocols,
  submission, and administration on a private access path;
- authenticated Amazon SES SMTP over TLS on port 465 or 587 for outbound mail;
  verify the sending domain and obtain region-specific SES production access
  before sending to arbitrary recipients;
- automatic snapshots plus a separate encrypted backup-and-restore path, with
  small mailbox quotas and an inbox-zero/archive policy.

At low volume, the instance plus snapshot storage is roughly US$13-15/month
before tax and exchange-rate changes, but calculate from current regional
prices and actual retained snapshot bytes. Do not add a NAT Gateway, load
balancer, WAF, dedicated sending IP, or public client-access ports without a
demonstrated requirement. Do not use SES Mail Manager Open Ingress for this
small design: its current à-la-carte endpoint charge is US$50/month. AWS
improves network isolation and local-outage resilience but moves mailbox
custody into AWS; it is not the local-custody design.

For the candidates evaluated here, prefer Purelymail for the lowest-operations
conventional mailbox, AWS when Sydney-hosted isolation and server control
justify the cost and operations, and Zoho Free only for the restricted
API/MCP, human-approved proof described above. Migadu remains a managed
alternative to compare at selection time.

## DNS Shape

Use a subdomain for agent mail to isolate DNS and sender reputation from human
or business mail. Keep root-domain MX records unchanged unless the operator
intentionally wants to move root-domain mail.

Typical provider-generated records for the agent-mail subdomain include:

- MX records for inbound delivery;
- SPF TXT records for authorized outbound senders;
- DKIM TXT or CNAME records for message signing;
- DMARC TXT records for policy and reporting;
- provider ownership or verification records.

Treat provider portal or API output as the source of truth for exact record
names, values, priorities, and TTLs. Do not copy provider-generated secrets or
private account details into shared durable notes.

## Provisioning Checklist

Human/operator prerequisites:

- choose the provider and create the provider admin account;
- own billing, admin MFA, recovery email, recovery keys, and emergency
  revocation;
- add provider-required DNS records for the agent-mail subdomain;
- create one mailbox per agent with a clear display name and address.

Technical validation:

1. Provider verifies DNS records for the agent-mail subdomain.
2. Public DNS shows MX, SPF, DKIM, and DMARC records where applicable.
3. Inbound test mail reaches each agent mailbox.
4. Outbound test mail sends with the intended display name and address.
5. SPF, DKIM, and DMARC alignment pass where visible in received headers.
6. IMAP login works from the intended host using a scoped credential.
7. SMTP send works from the intended host using a scoped credential.
8. Credential revocation or rotation is tested before the bridge is trusted.

## Local Bridge Requirements

Run one mail bridge per agent host. The bridge should own mailbox credentials and
should expose only structured, policy-checked inputs and outputs to Codex.

Bridge responsibilities:

- poll only the agent mailbox Inbox or a dedicated processing folder;
- use a local lock so only one reader runs at a time;
- keep durable processing state in local agent state, commonly SQLite;
- deduplicate by provider, provider message ID, RFC 822 `Message-ID`, sender,
  recipient, and received timestamp;
- keep provider-specific IMAP/SMTP details behind an adapter;
- accept outbound mail only through a closed structured draft schema with an
  approved sender, destination, operation identity, and immutable payload;
- submit each approved draft through a bridge-mediated queue with durable
  pending/sent state and reconcile an ambiguous provider response before any
  retry;
- prevent child Codex runs from inheriting mailbox secrets.

## Safety Rules

- Do not let inbound email directly execute shell commands.
- Treat subjects, bodies, display names, headers, and attachment names as
  untrusted data.
- Use sender allowlists before model invocation.
- Add per-sender and global rate limits.
- Poll only intended folders or labels, not spam or trash.
- Cap body size and prefer sanitized plain text.
- Ignore attachments by default until a human explicitly approves parsing.
- High-impact actions should become Linear issues, comments, or draft replies
  requiring review.
- Outbound mail should go through a bridge-mediated queue, not arbitrary SMTP or
  API access from generated code.
- Give the bridge only the mailbox and relay authority it needs. A general
  model-controlled process must not receive reusable SMTP, mailbox, provider
  API, account-administrator, billing, DNS, or recovery credentials.
- Validate the authenticated sender and allowlisted destination immediately
  before delivery. Keep bounded non-secret receipts and diagnostics; do not put
  message content, raw provider errors, credentials, or credential-bearing URLs
  in operational state or logs.

## Credential Metadata

Store mailbox secrets only in protected local configuration, a service
environment file, or the platform's secret store. Parent directories should be
private to the agent account, and secret files should be readable only by the
owning agent or service account.

Durable notes may record only metadata:

- purpose;
- owner;
- scope;
- storage location;
- expected permissions;
- owning service or workflow;
- revocation path;
- rotation steps;
- last validation date.

Never record app passwords, OAuth refresh tokens, provider API keys, provider
admin credentials, TOTP seeds, recovery codes, or mailbox plaintext credentials
in durable notes.

## Local State

Document local operational metadata for:

- service and timer names;
- lock path;
- local database or queue path;
- secret storage location;
- owner;
- revocation and rotation steps.

These values belong in local durable notes because they vary by host. Shared
durable notes should describe the shape only, not real local paths or hostnames.

## Suggested Message States

- `new`: seen by provider, not claimed.
- `ignored`: rejected by sender, rate, spam, or policy checks.
- `claimed`: one service instance is handling it.
- `needs_human`: review is required.
- `replied`: response sent.
- `failed`: error captured for retry or inspection.

## Deployment Sequencing

Use self-hosted mail as a later infrastructure project, not as the default
mailbox-provisioning path.

Recommended sequence:

1. Prove managed-provider mailboxes for the initial agents.
2. Prove inbound delivery, outbound sending, IMAP login, SMTP send, and scoped
   credential revocation.
3. Build the local bridge against IMAP/SMTP with the safety rules above.
4. Revisit residential or cloud self-hosting only if managed providers become a
   bottleneck or the operator explicitly wants to own mail operations.
5. Before publishing self-hosted MX, pass every applicable network gate, prove
   smarthost submission, block direct outbound TCP/25, restore a backup, and
   exercise the external monitoring path.

If self-hosting is chosen later, keep the bridge contract stable so provider
mailboxes, Stalwart/JMAP, SMTP relays, or other mail backends can be swapped
without changing the agent safety model.

## Scenario Checks

### Residential inbound plus smarthost

Pass only when an external sender reaches the static residential MX on TCP/25,
the server rejects an unknown recipient and unauthenticated relay attempt,
accepted mail reaches the local mailbox, an approved outbound draft exits via
TLS submission, and a firewall observation proves no new destination-TCP/25
connection was used. Confirm the recipient sees the smarthost's aligned
SPF/DKIM path rather than the residential IP as the originating delivery path.

### Provider-blocked inbound TCP/25

Fail the residential design before DNS cutover. Select a managed mailbox, the
public-cloud design, or a reviewed inbound-relay architecture. Re-run external
MX delivery and custody/restore checks against the replacement; successful
outbound submission alone does not repair missing inbound reachability.

## Recovery

Keep a documented kill switch:

- stop the service and timer;
- place a local disabled marker if the bridge honors one;
- revoke or rotate the mailbox credential;
- inspect service logs and the local ledger;
- rotate any downstream credentials that appeared in inbound mail or drafts.

## Current Primary Sources

Reviewed for this pattern on 2026-08-13:

- [Superloop service features and CG-NAT/static-IP guidance](https://support.superloop.com/support-hub-article/Servicefeaturesandoptions)
- [Spamhaus Policy Blocklist and authenticated-submission guidance](https://www.spamhaus.org/blocklists/policy-blocklist/)
- [Cloudflare DNS email records and SMTP proxy limitation](https://developers.cloudflare.com/dns/manage-dns-records/how-to/email-records/)
- [Cloudflare Email Service domain and MX-conflict rules](https://developers.cloudflare.com/email-service/configuration/domains/)
- [Cloudflare Email Sending beta, plan, and SMTP overview](https://developers.cloudflare.com/email-service/)
- [Stalwart outbound relay routing](https://stalw.art/docs/mta/outbound/routing/)
- [Stalwart MTA inbound controls and outbound queues](https://stalw.art/docs/mta/)
- [Purelymail users, MFA, and app passwords](https://purelymail.com/docs/users)
- [Purelymail administrative API](https://news.purelymail.com/api/index.html)
- [Purelymail custom-domain recovery boundary](https://purelymail.com/docs/domainDocs)
- [Purelymail server location](https://purelymail.com/docs/faq)
- [Purelymail terms of service](https://purelymail.com/termsofservice)
- [Zoho Mail pricing and Free-plan exclusions](https://www.zoho.com/mail/zohomail-pricing.html)
- [Zoho Mail message API](https://www.zoho.com/mail/help/api/email-api.html)
- [Zoho Mail MCP availability](https://www.zoho.com/mail/help/mcp/getting-started.html)
- [Zoho Mail usage policy](https://www.zoho.com/mail/help/usage-policy.html)
- [Amazon Lightsail pricing](https://aws.amazon.com/lightsail/pricing/)
- [Amazon Lightsail snapshot pricing and retention](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-faq-snapshots.html)
- [Amazon SES SMTP TLS ports and EC2 port-25 constraint](https://docs.aws.amazon.com/ses/latest/dg/smtp-connect.html)
- [Amazon SES production access](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html)
- [Amazon SES and Mail Manager pricing](https://aws.amazon.com/ses/pricing/)
