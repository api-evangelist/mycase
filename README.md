# MyCase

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

MyCase is a cloud-based legal practice and case management platform used by more than 18,000 law firms for matter management, contacts and companies, calendaring, events, tasks, documents, time tracking, billing and invoicing, payments via LawPay, lead intake, eSignature, and client communications through a secure portal. MyCase was acquired by AffiniPay (now 8am, LLC — which also owns LawPay, CasePeer, and Docketwise) in 2022. In late 2023 MyCase released a public Open API available exclusively on its Advanced tier, with documentation hosted at mycaseapi.stoplight.io. The Open API exposes the firm, cases, contacts, companies, case stages, events, tasks, documents, client relationships, and webhook subscriptions, and is positioned as the integration surface for third-party software vendors building on MyCase.

**Areas:** Billing · Calendaring · Case Management · Client Portal · Document Management · Invoicing · Law Firms · Legal · Legal Practice Management · Legal Tech · Matter Management · OAuth

## MyCase on APIs.io

Everything profiled for MyCase is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/mycase/](https://apis.io/providers/mycase/)** — or go straight to one of the APIs or properties below.

### APIs (8)

- [MyCase Webhooks](https://apis.io/apis/mycase/webhooks/) — MyCase Webhooks deliver event notifications when records change in the MyCase platform (for example case, event, task, and document lifecycle events).…
- [MyCase Case Stages API](https://apis.io/apis/mycase/mycase-case-stages-api/) — Configured case stages for the firm.
- [MyCase Cases API](https://apis.io/apis/mycase/mycase-cases-api/) — Cases (matters) for the firm, and case-scoped sub-resources.
- [MyCase Companies API](https://apis.io/apis/mycase/mycase-companies-api/) — Companies visible to the authorized user.
- [MyCase Contacts API](https://apis.io/apis/mycase/mycase-contacts-api/) — People and client relationships associated with cases.
- [MyCase Documents API](https://apis.io/apis/mycase/mycase-documents-api/) — Documents and document folders associated with a case.
- [MyCase Events API](https://apis.io/apis/mycase/mycase-events-api/) — Calendar events on the firm calendar.
- [MyCase Firm API](https://apis.io/apis/mycase/mycase-firm-api/) — The authorized firm of the current API user.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [MyCase Agentic Access](https://apis.io/agentic-access/mycase/mycase-agentic-access/)

#### JSON Schema (11)

The data models the API reads and writes.

- [Case](https://apis.io/schemas/mycase/mycase-case/)
- [CaseStage](https://apis.io/schemas/mycase/mycase-case-stage/)
- [ClientRelationship](https://apis.io/schemas/mycase/mycase-client-relationship/)
- [ClientRelationshipInput](https://apis.io/schemas/mycase/mycase-client-relationship-input/)
- [Company](https://apis.io/schemas/mycase/mycase-company/)
- [Document](https://apis.io/schemas/mycase/mycase-document/)
- [DocumentInput](https://apis.io/schemas/mycase/mycase-document-input/)
- [DocumentsFolder](https://apis.io/schemas/mycase/mycase-documents-folder/)
- [Event](https://apis.io/schemas/mycase/mycase-event/)
- [EventInput](https://apis.io/schemas/mycase/mycase-event-input/)
- [Firm](https://apis.io/schemas/mycase/mycase-firm/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Mycase Context](https://apis.io/jsonld/mycase/mycase-context/)

#### Collections (8)

Postman and Open Collection request collections.

- [MyCase Open Case Stages API](https://apis.io/collections/mycase/open-mycase-case-stages-api/)
- [MyCase Open Case Stages Cases API](https://apis.io/collections/mycase/open-mycase-cases-api/)
- [MyCase Open Case Stages Companies API](https://apis.io/collections/mycase/open-mycase-companies-api/)
- [MyCase Open Case Stages Contacts API](https://apis.io/collections/mycase/open-mycase-contacts-api/)
- [MyCase Open Case Stages Documents API](https://apis.io/collections/mycase/open-mycase-documents-api/)
- [MyCase Open Case Stages Events API](https://apis.io/collections/mycase/open-mycase-events-api/)
- [MyCase Open Case Stages Firm API](https://apis.io/collections/mycase/open-mycase-firm-api/)
- [MyCase Open API](https://apis.io/collections/mycase/open-mycase-open-api/)

#### Overlays (7)

OpenAPI overlays, including conversational phrasing for each operation.

- [MyCase Case Stages Api Phrasing Overlay](https://apis.io/overlays/mycase/mycase-case-stages-api-phrasing-overlay/)
- [MyCase Cases Api Phrasing Overlay](https://apis.io/overlays/mycase/mycase-cases-api-phrasing-overlay/)
- [MyCase Companies Api Phrasing Overlay](https://apis.io/overlays/mycase/mycase-companies-api-phrasing-overlay/)
- [MyCase Contacts Api Phrasing Overlay](https://apis.io/overlays/mycase/mycase-contacts-api-phrasing-overlay/)
- [MyCase Documents Api Phrasing Overlay](https://apis.io/overlays/mycase/mycase-documents-api-phrasing-overlay/)
- [MyCase Events Api Phrasing Overlay](https://apis.io/overlays/mycase/mycase-events-api-phrasing-overlay/)
- [MyCase Firm Api Phrasing Overlay](https://apis.io/overlays/mycase/mycase-firm-api-phrasing-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [MyCase API Rules](https://apis.io/rules/mycase/mycase-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [MyCase Authentication](https://apis.io/security/mycase/mycase-authentication/)
- [MyCase Domain Security](https://apis.io/security/mycase/mycase-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [MyCase Plans Pricing](https://apis.io/plans/mycase/mycase-plans-pricing/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.mycase.com/)
- [Documentation](https://mycaseapi.stoplight.io/docs/mycase-api-documentation/k5xpc4jyhkom7-getting-started)
- [Getting started](https://developers.8am.com/quickstart/quickstart)
- [Pricing](https://www.mycase.com/pricing/)
- [Support](https://supportcenter.mycase.com/)
- [Blog](https://www.mycase.com/blog/)
- [Security](https://www.mycase.com/features/security/)
- [Privacy policy](https://www.mycase.com/privacy-policy/)

## API Evangelist rating

**Kin Score 37.0** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 66.1 |
| Contract quality | 58.4 |
| Contract governance | 11.4 |
| Operational transparency | 4.8 |
| Developer ergonomics | 45.2 |
| Access clarity | 27.7 |

**Agent readiness 23.3** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 18.8** — Payments

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/mycase/](https://apis.io/providers/mycase/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for MyCase: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/mycase/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
