# TeamPager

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

TeamPager provides a modern incident response and on‑call management platform that helps engineering teams coordinate alerts, automate escalations, and resolve incidents faster. The service offers features such as real‑time alert routing, on‑call schedules, escalation policies, incident timelines, and integrations with popular monitoring and chat tools. Teams can customize notification channels, track post‑mortems, and analyze incident metrics to improve reliability. TeamPager aims to reduce mean time to resolution and improve operational visibility across the software development lifecycle.

**Areas:** Company · Incident Management · On-Call Scheduling · Alerting · DevOps

## TeamPager on APIs.io

Everything profiled for TeamPager is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/teampager-io/](https://apis.io/providers/teampager-io/)** — or go straight to one of the APIs or properties below.

### APIs (7)

- [TeamPager Boards API](https://apis.io/apis/teampager-io/teampager-io-boards-api/) — Boards (on-call schedules), their rotas, coverage and escalation chains.
- [TeamPager Heartbeats API](https://apis.io/apis/teampager-io/teampager-io-heartbeats-api/) — Pages when a job stops checking in.
- [TeamPager On call API](https://apis.io/apis/teampager-io/teampager-io-on-call-api/) — Who has the pager.
- [TeamPager Pages API](https://apis.io/apis/teampager-io/teampager-io-pages-api/) — Pages (alerts): list, acknowledge, resolve, reopen, or page someone.
- [TeamPager People API](https://apis.io/apis/teampager-io/teampager-io-people-api/) — The directory, how we reach each person, and mutes.
- [TeamPager Setup API](https://apis.io/apis/teampager-io/teampager-io-setup-api/) — Set up paging from an app: who am I, verify my phone, named webhook URLs, test pages.
- [TeamPager Time off API](https://apis.io/apis/teampager-io/teampager-io-time-off-api/) — Absences: the person's slots become holes, nothing slides.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Teampager Io Webhooks](https://apis.io/asyncapis/teampager-io/teampager-io-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [TeamPager Agentic Access](https://apis.io/agentic-access/teampager-io/teampager-io-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [Alert](https://apis.io/schemas/teampager-io/teampager-io-alert/)
- [AlertDetail](https://apis.io/schemas/teampager-io/teampager-io-alert-detail/)
- [BoardDetail](https://apis.io/schemas/teampager-io/teampager-io-board-detail/)
- [Channel](https://apis.io/schemas/teampager-io/teampager-io-channel/)
- [OnCall](https://apis.io/schemas/teampager-io/teampager-io-on-call/)
- [Source](https://apis.io/schemas/teampager-io/teampager-io-source/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Teampager Io Context](https://apis.io/jsonld/teampager-io/teampager-io-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [TeamPager API Rules](https://apis.io/rules/teampager-io/teampager-io-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [TeamPager Authentication](https://apis.io/security/teampager-io/teampager-io-authentication/)
- [TeamPager Domain Security](https://apis.io/security/teampager-io/teampager-io-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [TeamPager Plans Pricing](https://apis.io/plans/teampager-io/teampager-io-plans-pricing/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://teampager.io/)
- [Documentation](https://www.teampager.io/docs/api)
- [Getting started](https://www.teampager.io/docs/mcp)
- [API reference](https://www.teampager.io/docs/api)
- [Pricing](https://www.teampager.io/pricing)
- [Support](https://www.teampager.io/help)
- [Changelog](https://www.teampager.io/changelog)
- [Terms of service](https://www.teampager.io/terms)
- [Privacy policy](https://www.teampager.io/privacy)

## API Evangelist rating

**Kin Score 58.2** — strong · rubric 0.30.0 · scored 2026-12-28

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 70.6 |
| Contract governance | 79.1 |
| Operational transparency | 21.4 |
| Developer ergonomics | 61.2 |
| Access clarity | 40.9 |

**Agent readiness 65.1** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | partial |
| Rate Limit Signal | verified |
| Event Surface Described | verified |
| Agent Skills | unknown |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 18.6** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/teampager-io/](https://apis.io/providers/teampager-io/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for TeamPager: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/teampager-io/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
