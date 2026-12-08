# Circle

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Circle (circle.so) is an all-in-one community platform for creators, coaches, and brands - hosting discussions, courses, events, live streams, memberships, paywalls, and chat under a single branded space. This is the community software company at circle.so, NOT the USDC / stablecoin financial-services company. Circle exposes a documented public developer platform: an admin-authenticated Admin API (V2) for automations, migrations, and bulk administration; a Headless offering (Member API plus Auth API) for embedding Circle features into your own website or app via member-scoped JWT tokens; and a beta ActionCable WebSocket surface for realtime chat and notifications. API access is plan-gated to the Business plan and above.

**Areas:** Community · Creators · Courses · Membership · Event · Chat · Community Platform · Real-Time

## Circle on APIs.io

Everything profiled for Circle is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/circle-community/](https://apis.io/providers/circle-community/)** — or go straight to one of the APIs or properties below.

### APIs (8)

- [Circle Realtime WebSocket API](https://apis.io/apis/circle-community/circle-community-realtime-websocket-api/) — Beta ActionCable (Rails) WebSocket surface for realtime chat and notifications, connected at wss://app.circle.so/cable with a member Bearer access token and…
- [Circle Admin - Courses API](https://apis.io/apis/circle-community/circle-community-admin-courses-api/) — Course sections, lessons, and progress.
- [Circle Admin - Events API](https://apis.io/apis/circle-community/circle-community-admin-events-api/) — Events and event attendees.
- [Circle Admin - Members API](https://apis.io/apis/circle-community/circle-community-admin-members-api/) — Admin-authenticated community member management.
- [Circle Admin - Posts API](https://apis.io/apis/circle-community/circle-community-admin-posts-api/) — Posts, comments, and topics.
- [Circle Admin - Spaces API](https://apis.io/apis/circle-community/circle-community-admin-spaces-api/) — Spaces, space groups, and their memberships.
- [Circle Headless - Auth API](https://apis.io/apis/circle-community/circle-community-headless-auth-api/) — Member JWT token exchange for the Headless Member API.
- [Circle Headless - Member API](https://apis.io/apis/circle-community/circle-community-headless-member-api/) — Member-authenticated experience endpoints.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Circle Realtime WebSocket API (Beta)](https://apis.io/asyncapis/circle-community/circle-community-asyncapi/)

#### Event channels (4)

Individual events and webhooks the provider emits.

- [ChatRoomChannel](https://apis.io/channels/circle-community/chatroomchannel/)
- [ChatRoomMemberChannel](https://apis.io/channels/circle-community/chatroommemberchannel/)
- [ChatThreadChannel](https://apis.io/channels/circle-community/chatthreadchannel/)
- [NotificationChannel](https://apis.io/channels/circle-community/notificationchannel/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [circle-community](https://apis.io/servers/circle-community/circle-community/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Circle Agentic Access](https://apis.io/agentic-access/circle-community/circle-community-agentic-access/)

#### JSON Schema (1)

The data models the API reads and writes.

- [HeadlessAuthToken](https://apis.io/schemas/circle-community/circle-community-headless-auth-token/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Circle Community Context](https://apis.io/jsonld/circle-community/circle-community-context/)

#### Collections (8)

Postman and Open Collection request collections.

- [Circle Developer Platform API](https://apis.io/collections/circle-community/open-circle-community/)
- [Circle Developer Platform Admin - Courses API](https://apis.io/collections/circle-community/open-circle-community-admin-courses-api/)
- [Circle Developer Platform Admin - Courses Admin - Events API](https://apis.io/collections/circle-community/open-circle-community-admin-events-api/)
- [Circle Developer Platform Admin - Courses Admin - Members API](https://apis.io/collections/circle-community/open-circle-community-admin-members-api/)
- [Circle Developer Platform Admin - Courses Admin - Posts API](https://apis.io/collections/circle-community/open-circle-community-admin-posts-api/)
- [Circle Developer Platform Admin - Courses Admin - Spaces API](https://apis.io/collections/circle-community/open-circle-community-admin-spaces-api/)
- [Circle Developer Platform Admin - Courses Headless - Auth API](https://apis.io/collections/circle-community/open-circle-community-headless-auth-api/)
- [Circle Developer Platform Admin - Courses Headless - Member API](https://apis.io/collections/circle-community/open-circle-community-headless-member-api/)

#### Overlays (7)

OpenAPI overlays, including conversational phrasing for each operation.

- [Circle Admin Courses Api Phrasing Overlay](https://apis.io/overlays/circle-community/circle-community-admin-courses-api-phrasing-overlay/)
- [Circle Admin Events Api Phrasing Overlay](https://apis.io/overlays/circle-community/circle-community-admin-events-api-phrasing-overlay/)
- [Circle Admin Members Api Phrasing Overlay](https://apis.io/overlays/circle-community/circle-community-admin-members-api-phrasing-overlay/)
- [Circle Admin Posts Api Phrasing Overlay](https://apis.io/overlays/circle-community/circle-community-admin-posts-api-phrasing-overlay/)
- [Circle Admin Spaces Api Phrasing Overlay](https://apis.io/overlays/circle-community/circle-community-admin-spaces-api-phrasing-overlay/)
- [Circle Headless Auth Api Phrasing Overlay](https://apis.io/overlays/circle-community/circle-community-headless-auth-api-phrasing-overlay/)
- [Circle Headless Member Api Phrasing Overlay](https://apis.io/overlays/circle-community/circle-community-headless-member-api-phrasing-overlay/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Circle — asyncapi rules](https://apis.io/rules/circle-community/circle-community-asyncapi-spectral-rules/)
- [Circle API Rules](https://apis.io/rules/circle-community/circle-community-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Circle Authentication](https://apis.io/security/circle-community/circle-community-authentication/)
- [Circle Domain Security](https://apis.io/security/circle-community/circle-community-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Circle Plans Pricing](https://apis.io/plans/circle-community/circle-community-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Circle Rate Limits](https://apis.io/rate-limits/circle-community/circle-community-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Circle Finops](https://apis.io/finops/circle-community/circle-community-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://circle.so)
- [Documentation](https://api.circle.so)
- [Getting started](https://api.circle.so/apis/admin-api/quick-start)
- [API reference](https://api.circle.so/llms-full.txt)
- [Pricing](https://circle.so/pricing)
- [Support](https://help.circle.so)
- [Blog](https://circle.so/blog)
- [Trust centre](https://trust.circle.so/)
- [Terms of service](https://circle.so/terms)
- [Privacy policy](https://circle.so/privacy)
- [Status](https://status.circle.so)

## API Evangelist rating

**Kin Score 29.5** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 75.0 |
| Contract quality | 56.3 |
| Contract governance | 11.4 |
| Operational transparency | 7.1 |
| Developer ergonomics | 32.1 |
| Access clarity | 6.4 |

**Agent readiness 33.0** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | verified |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | verified |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | signal |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 5.9** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/circle-community/](https://apis.io/providers/circle-community/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Circle: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/circle-community/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
