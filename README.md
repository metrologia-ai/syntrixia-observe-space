# Syntrixia® ObserveSpace™

**Document:** README.md

**Copyright (c) 2024-2027 Metrologia, LLC. All Rights Reserved.**

**Created:** 2026-11-28

## 0. Solution Overview

Syntrixia® ObserveSpace™ is the shared observability plane of the Syntrixia® suite, and this repository gives its baseline solution architecture, to use as a reference architecture for your own site. It watches every installed suite product, TelemetryConnect™ AI, DataFabrica™ AI, DataFabrica™ Lakehouse, ModellusFabrica™ AI, EqpLife Ontology™ and the AI agents of SAOS™ (Syntrixia Agentic Operating System), through four kinds of signal: metrics, logs, distributed traces, and LLM and agent traces. It takes these signals in over OpenTelemetry (OTLP), by scraping metrics endpoints and with a log agent on every cluster node; tags log and audit events with tenant, source and namespace; keeps logs searchable for 31 days and archives the audit trail for 7 years on S3-compatible object storage; keeps LLM and agent traces and shows their LLM-as-judge evaluation scores, which the ModellusFabrica™ AI ML Development service provides; raises alerts from a rule library that covers every product; and shows it all on dashboards with links from a metric to its trace and from a trace to its log lines. ObserveSpace™ serves the observe domain that every installed suite product shares, so each product is observed the same way. It is bundled as seven functional domains, each a group of services addressed by a domain-style name such as `collect.<domain>`, and runs on a Kubernetes cluster at your site. The service tag is `observe-space`.

## 1. ObserveSpace™ Architecture

```text
 TelemetryConnect AI, DataFabrica AI, DataFabrica Lakehouse,
 ModellusFabrica AI, EqpLife Ontology, SAOS
                      |
 +--------------------v-------------------------------------+
 | Your site: a Kubernetes cluster on hardware you own      |
 |  collect.<domain>  OTLP intake, node logs, audit, scrape |
 |     |-> metrics.<domain>  store, monitors, rules ---+    |
 |     |-> logs.<domain>     hot 31 days, audit 7 yrs  |    |
 |     |-> traces.<domain>   traces, trace-to-log links|    |
 |     '-> llm.<domain>      LLM and agent spans, scores|    |
 |  metrics -> alerts.<domain>  rules, routing, notify  |    |
 |  metrics, logs, traces, llm -> dash.<domain>         |    |
 |  access.<domain>  shared: identity, secrets, policy -+    |
 +--------------------+-------------------------------------+
                      v
 Dashboards, alerts, audit archive, agent and LLM quality scores
```

- Control flow: every suite product sends its signals in at the top; ObserveSpace™ collects them once, keeps each kind of signal in its own store, and shows, alerts and reports at the bottom.
- Enrichment: log and audit events get the tenant, the source and the namespace before they are stored, so every later query can filter by tenant.
- Alerts: rules evaluated against the metric store raise alerts that are grouped and routed to your notification channels.
- Dashboards: one place to view metrics, search logs and open traces, with links between a trace and its log lines in both directions.
- Deployment: everything inside the frame runs at your site.

## 2. ObserveSpace™ Components

| Domain              | Capability                    | Service names                                                        |
|:--------------------|:------------------------------|:---------------------------------------------------------------------|
| `collect.<domain>`  | Gather every signal           | otlp.collect, nodelogs.collect, audit.collect, exporters.collect     |
| `metrics.<domain>`  | Store and evaluate metrics    | store.metrics, monitors.metrics, state.metrics, rules.metrics        |
| `logs.<domain>`     | Search and keep logs          | hot.logs, enrich.logs, archive.logs, auditindex.logs                 |
| `traces.<domain>`   | Follow every request          | store.traces, search.traces, links.traces, exemplars.traces          |
| `llm.<domain>`      | Watch AI agents and LLMs      | spans.llm (evaluations: ModellusFabrica™ AI ML Development service)  |
| `alerts.<domain>`   | Raise and route alerts        | library.alerts, route.alerts, notify.alerts, correlate.alerts        |
| `dash.<domain>`     | See it in one place           | boards.dash, explore.dash, tenant.dash, sso.dash                     |
| `access.<domain>`   | Shared with the suite         | idp.access, secrets.access, policy.access, audit.access              |

- Rows: each row is one domain; read a service as `service.domain.<domain>`, for example `otlp.collect.<domain>`.
- Portability: names describe function, so the same map holds whichever implementation sits behind a service.

## 3. Integration Architecture

```text
  Configuration sources            Controlled rollout               Running observability plane
 +--------------------------+     +---------------------------+    +------------------------------+
 | Site deployment values   |--+  | Versioned configuration   |    | One observability namespace: |
 | namespace, storage       |  +->| repository, reviewed      |    |  collectors, stores, alerts, |
 | class, retention,        |  |  | changes                   |    |  dashboards                  |
 | replicas                 |  |  +-------------+-------------+    | Two independent stacks:      |
 +--------------------------+  |                v                  |  metrics and alerts;         |
 | Monitors and alert rules |--+  +---------------------------+    |  logs and dashboards         |
 | service and pod monitors,|  |  | Validation                |    | LLM trace store beside the   |
 | rules per suite product  |  |  | render, dry run, rule     |    |  agents; evaluation in the   |
 +--------------------------+  |  | check                     |    |  MF ML Development service   |
 | Dashboards               |--+  +-------------+-------------+    | Per-tenant labels: tenant on |
 | versioned dashboard      |                   v                  |  logs, model metrics, LLM    |
 | definitions, one folder  |     +---------------------------+    |  spans                       |
 +--------------------------+     | Packaged rollout          |--->| Retention: logs 31 days hot, |
 | Secrets                  |     | one package per stack     |    |  audit 7 years archived      |
 | held in the secrets      |     +---------------------------+    | Applied by rolling update:   |
 | manager, referenced only |------- secret references only ------>|  dashboards and rules load   |
 +--------------------------+                                      |  automatically               |
                                                                   +------------------------------+
```

Deployment profiles (same configuration model at every size):

| Deployment profile | Shape                                                                 |
|:-------------------|:----------------------------------------------------------------------|
| Pilot              | one cluster, every stack, single replicas                             |
| Production         | two-replica audit aggregator with disk buffer, alert routing to you   |
| Multi-region       | a regional aggregator tier per region                                 |

- Source: site values, monitors, alert rules and dashboards are kept as versioned definitions in a repository, so every change is reviewed.
- Validation: each stack renders its configuration and lists what it will apply in a dry run before anything changes.
- Rollout: the metrics-and-alerts stack and the logs-and-dashboards stack share one namespace but are deployed and updated independently.
- Secrets: store credentials are held in the secrets manager and synchronized as references; they never sit in the configuration repository.
- Multitenancy: the tenant identifier is a label on log streams, on model-serving metrics and on LLM spans, and drives per-tenant dashboard views.
- Multi-region: a regional aggregator tier per region, using the same configuration model as the pilot.
- New product or service: add its monitor, its alert rules and its dashboard definition; the dashboard loads into the shared folder without a restart.
- Deployment profiles: Pilot (one cluster, every stack, single replicas), Production (two-replica audit aggregator with a disk buffer, alert routing to your channels), Multi-region (a regional aggregator tier per region).
- AWS path: the audit archive already speaks the S3 API, so it can move to Amazon S3 by changing its endpoint and region; the other stores move to managed equivalents. Cloud use needs the general license.
- Sizing: workload dependent; Metrologia can advise.

## 4. License Information

<!-- BEGIN COMMON LICENSE SECTION -->

This Syntrixia® product is available under the free Metrologia License to Use. In short (the license text controls):

- Eligibility: 100 to 3000 employees, counted together with all affiliates.
- On-premises only: run it on hardware you own and control at your own sites; no public cloud or third-party hosting.
- Internal use only: no resale, sublicensing, hosting for others or providing it as a service.
- No disclosure: no code or other artifact may be shown to anyone without Metrologia's prior written consent.
- Modifications: you may modify it for your own use and must share your modifications with Metrologia.
- Everything else: the general license governs all other use, including consulting and support.

Full terms and how to apply:

- [METROLOGIA-FREE-LICENSE.md](licenses/METROLOGIA-FREE-LICENSE.md)
- [METROLOGIA-LICENSE.md](licenses/METROLOGIA-LICENSE.md)
- [LICENSE-REQUEST.md](licenses/LICENSE-REQUEST.md)
- [Apply for the FREE License to Use](https://www.metrologia.io/apply_license.html)
- [Contact sales](https://www.metrologia.io/contact_sale.html)

<!-- END COMMON LICENSE SECTION -->
