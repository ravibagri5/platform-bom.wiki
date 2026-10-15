# Vision

> **PBOM becomes the system of record for the lifecycle of an internal platform across a fleet of clusters:** what runs where, whether it is supported and secure, what to upgrade next, who is affected, and the evidence to prove it, without write access to your clusters.

The priorities and issues are in [ROADMAP.md](https://github.com/ravibagri5/platform-bom/blob/main/ROADMAP.md). This page explains the reasoning behind them.

## The problem

Platform teams answer the same questions every week, and each tool they have sees only part of the picture:

| Job | The question | Covered today by |
| --- | --- | --- |
| **Know** | What runs where, at which version, owned by whom? | Partly: Trivy's Kubernetes BOM, Argo CD, spreadsheets |
| **Keep current** | What is end of life, what is compatible, in which order do we upgrade? | Barely: Pluto, compatibility tables in each project's docs, commercial tools |
| **Keep safe** | Which clusters run a vulnerable version, right now? | Per image or per cluster, not per platform component across a fleet |
| **Change safely** | What changed, and what will an upgrade affect? | Git history, if everything goes through Git |
| **Communicate** | Which teams use the offering we are changing? | Nobody: portals list services, not which platform capabilities they consume |
| **Prove** | Show the auditor the assets, versions, patch status and history | Manual evidence collection |
| **Show value** | How fast do we patch, how far behind are we, who uses what? | Nobody |

*Keep current* and *keep safe* have the most urgent demand. *Communicate* and *show value* are where nobody else is. PBOM's first releases cover *know*; the roadmap builds outward from there.

A concrete example of the pain: when a critical vulnerability hits a widely used add-on, such as IngressNightmare in ingress-nginx in March 2025, teams spend hours finding which clusters run an affected version. PBOM already knows the versions; answering in seconds is a short step.

## Three building blocks

### 1. A platform knowledge graph

Components, versions, environments, offerings, consumers, owners, advisories and compatibility constraints, linked. PBOM already has most of the nodes. The missing ones are **consumers** (which teams use what), **owners** and **history**.

History needs no database: signed inventory snapshots stored in Git or an OCI registry fit GitOps, work air-gapped, and make *what changed* a diff.

### 2. A lifecycle knowledge base

For each component: Kubernetes compatibility, end of life, removed APIs and advisories. Published as a **signed data bundle**, released daily and separately from the binary, mirrorable for air-gapped clusters, like a vulnerability database.

Most of it can be collected automatically:

| Data | Source |
| --- | --- |
| Kubernetes compatibility | `kubeVersion` constraints in Helm charts |
| Removed APIs | The Kubernetes deprecation schedule, and the API versions each cluster serves |
| End of life | endoflife.date and managed Kubernetes calendars |
| Advisories | OSV and the GitHub Advisory Database |
| Unknown tools | The CNCF landscape (already used) |

The community curates only the gaps, through the component catalog. Over time this data is worth more than the code.

### 3. Plan and propose, never write

The core stays read-only towards clusters. It helps you act by proposing:

- **Upgrade plans**: `pbom plan --to <kubernetes version>` with removed APIs in use, add-on order and rollout waves.
- **Pull requests** to GitOps repositories, one per step, with summaries of upstream release notes, opened by PBOM or Renovate.
- **Gates** in CI that fail on end-of-life or vulnerable versions.
- **An AI assistant** over MCP, grounded in PBOM's data: *plan our upgrade*, *are we affected?*

## Offerings as contracts

An offering is the contract between the platform team and application teams, not a group of components.

| Type | Example |
| --- | --- |
| Self-service resources | PostgreSQL, buckets, queues, DNS records |
| Runtime environments | Team namespaces, clusters, preview environments |
| Golden paths | Build-and-deploy templates, GitOps promotion |
| Guarantees | mTLS everywhere, metrics and logs by default, nightly backups |
| Developer experience | Portal, docs, CLI |
| Services by people | Onboarding, on-call support, reviews |

New optional fields: `type`, `owner`, `interface` (the API teams use), `lifecycle` (status, sunset, successor) and `environments`. PBOM then derives what nobody declares by hand:

- **Availability**: the interface is served and its components run in that environment.
- **Consumers**: instances of the interface per namespace or team, which gives adoption and the blast radius of a change.
- **Guarantees met**: evidence such as a strict mTLS policy or succeeding backup schedules.

*Guarantees* are what platform teams sell most and can show least. Evidence for them is a strong differentiator.

## Ownership

Every component has an owner: inherited from the offering it implements, or set explicitly. Owners belong to your platform definition, not to the shared catalog. Consuming teams come from namespace labels or a Backstage catalog, not a new registry.

Ownership is used everywhere: unowned components are an audit finding, alerts carry an `owner` label for routing, and upgrade plans and notices name who has to act.

## Audit and evidence

Auditors check the same chain again and again: **approved baseline, actual state, deviations, how deviations were handled**. PBOM's model fits it:

| Auditors check | PBOM |
| --- | --- |
| Approved baseline | `PlatformRelease`, approved through a pull request |
| Actual state | Inventory per environment, with evidence |
| Deviations | Drift against the target release |
| Unsupported or vulnerable software | Freshness today; end-of-life data and advisories next |

What makes it audit-grade:

- **Point in time and history**: scheduled, signed snapshots with retention.
- **Tamper evidence**: signatures and hash chaining between snapshots.
- **Completeness**: a coverage report of environments declared versus reached.
- **Exceptions with expiry**: `PlatformException` resources with owner, reason and expiry.
- **Controls over time**: *no end-of-life components in prod*, *critical advisories fixed within 14 days*.
- **Reports**: `pbom audit report` as a signed bundle, HTML for people, CycloneDX for assets and optionally OSCAL for control results.

Typical controls this serves include ISO 27001:2022 A.5.9, A.8.8, A.8.9 and A.8.32, SOC 2 CC7.1 and CC8.1, and the asset inventory requirements of DORA. PBOM provides evidence; auditors decide compliance.

## Capability coverage and health

Two questions from every platform review:

1. **What is missing?** Catalog components declare the capabilities they provide. Coverage is measured against a profile you choose, based on the CNCF Platforms white paper; capabilities you do not offer can be marked out of scope.
2. **Does what we have work?** Read-only checks on custom resource status, declared as data in the catalog:

| Capability | Evidence |
| --- | --- |
| Backup and restore | A schedule exists, the last backup succeeded within 24h, **a restore completed within 30 days** |
| Certificates | None expiring within 14 days, issuers ready |
| Policy | Policies enforcing rather than auditing |
| Platform components | At least 2 replicas and a PodDisruptionBudget for critical controllers |

Results are shown per category with reasons, not as one number, and feed metrics, alerts and audit controls.

## Show value

From history, PBOM can compute the numbers that make a platform team's impact visible: **patch latency** (time from an upstream fix to running in prod), **upgrade lag**, **share of the fleet on supported versions** and **offering adoption**. These are the numbers the platform-as-a-product argument needs.

## Principles

- Read-only towards clusters; actions go through Git pull requests.
- Bring in other tools' results (Trivy, Kyverno, kube-bench, Argo CD, Flux) instead of rebuilding them.
- The data is the product: signed, offline-capable, community-curated.
- Integrate with portals such as Backstage; do not become one.
- Declared state is code: platforms, releases, offerings and exceptions are resources reviewed in pull requests.

## Risks

- **Too broad too early.** If upgrade planning and advisory exposure do not convincingly solve real pain, nothing after them matters. *Now* comes first for that reason.
- **Data that goes stale.** The knowledge base must be mostly collected automatically, or it loses trust.
- **Vendors.** Managed Kubernetes providers cover their own control-plane upgrades. PBOM's place is add-ons, multi-cloud fleets and on-premises clusters.

## Help shape it

The best signal is real usage: open an issue or a discussion describing how your team plans upgrades, responds to advisories or prepares for audits, and what breaks.
