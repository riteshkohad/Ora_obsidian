---
title: "Knowledge Base"
type: "index"
tags: ["knowledge-base"]
created: "2026-11-18"
modified: "2026-11-28"
source_review_date: "2026-11-28"
research_checkpoint: "KB-2026-11-28-01"
---

# Project Knowledge Base

> [!info] Source coverage
> Working knowledge base | Source review: November 28, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

## How the articles are organized

Each article begins with a project overview: what the project does, its features and scope, and the people identified in the sources. Architecture, integrations and delivery context follow within that overview. Dated changes appear below, newest first.

People are labeled as contributors, contacts or confirmed task owners. Formal service ownership is not assumed. Planned features and unresolved implementation details remain marked.

## Project articles

1. [[Knowledge Base/Tango/Tango|Tango: automated assessment and runbooks]]
2. [[Knowledge Base/Ticket Wizard/Ticket Wizard|Ticket Wizard: operator workflow and cloud integration]]
3. [[Knowledge Base/Repair V2 C&C - FRMS/Repair V2 C&C - FRMS|Repair V2 C&C / FRMS: repair lifecycle orchestration]]
4. [[Knowledge Base/Otter/Otter|Otter: procedures, work orders, and human repair]]
5. [[Knowledge Base/Operations Hub and Dashboards/Operations Hub and Dashboards|Operations Hub and dashboards: delivery visibility]]
6. [[Knowledge Base/DevOps Portal Migration/DevOps Portal Migration|DevOps Portal migration: access, parity, and cutover]]
7. [[Knowledge Base/Burninator/Burninator|Burninator: delivery testing and validation integration]]
8. [[Knowledge Base/Warminator/Warminator|Warminator: post-handover diagnostics integration]]
9. [[Knowledge Base/ROMA/ROMA|ROMA: delivery and post-handover project map]]
10. [[Knowledge Base/GoBig/GoBig|GoBig: delivery architecture and readiness dependencies]]
11. [[Knowledge Base/Manufacturing Automation and Reporting/Manufacturing Automation and Reporting|Manufacturing automation and reporting]]
12. [[Knowledge Base/Bootstrap Manager and L1 Rule Engine/Bootstrap Manager and L1 Rule Engine|Bootstrap Manager and L1 rule engine]]
13. [[Knowledge Base/Executive Reporting and GoBig Metrics/Executive Reporting and GoBig Metrics|Executive Reporting and GoBig Metrics]]

14. [[Knowledge Base/Multi-node Repair Automation/Multi-node Repair Automation|Multi-node Repair Automation: evidence-limited workstream]]

15. [[Knowledge Base/Beacon Telemetry Collection Engine/Beacon Telemetry Collection Engine|Beacon: Telemetry Collection Engine]]
16. [[Knowledge Base/Exec Services API/Exec Services API|Exec Services API]]

## Latest research: November 28, 2026

Updated six articles: GoBig, Burninator, Bootstrap Manager and L1 Rule Engine, Otter, Repair V2 C&C / FRMS, and Executive Reporting and GoBig Metrics. Other project articles retain their last evidence-backed update.

- Vera firmware validation signaled release of the Bootstrap hold. After attestation clearing, SPDM test failures now block the cohort. Missing Redfish identities and ERoT signature verification remain separate findings, with root cause unconfirmed.
- Four additional racks / 72 trays have source-verified Inventory identity backfill. This is not proof of successful Bootstrap. Latest handoff reports 179+ failing trays across 14 racks; earlier ten-rack scope needs reconciliation.
- E6 racks 2521, 2621 and 2627 still await NETWORK_READY and BURNINATOR. Cabling/optics remediation and readiness validation remain open. Rack 2621 PSU fault is reported cleared by cable reseating, without evidence that CHSSW-214 software/procedure work is closed.
- The Predev Otter reporting guide now explains pagination, local date filtering, exact current team/site matching and incomplete-result handling. No live report was run. Production guide retrieval failed.

## Coverage and update checkpoint

**Checkpoint KB-2026-11-28-01.** Research marker: November 28, 2026, 18:48:43 UTC / 10:48:43 a.m. PST. Seven targeted Slack channels were searched after November 25 and before November 29. All 40 results across eight pages were reviewed. Six project-email searches since November 26 reached the end. Both matching Zoom summary bodies were reviewed; neither supplied substantive project decisions. No new project correspondence established further delivery closure.

Directly reviewed [Predev Created and Resolved WorkOrder Counts, version 5](https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22765868175). Production guide retrieval returned an internal error. Modern Zoom Search/Ask tools remain unavailable; recent summaries were read through email. Direct recordings/transcripts and independent project-system tests were not reviewed. Historical/workspace coverage remains incomplete; complete watermarks stay unset.

Use [[Knowledge Base/knowledge-base-checkpoint.json|the checkpoint]] for next checks. Project overviews remain first, with dated changes newest first. Obsidian is the primary destination.

Previously reviewed: [Reporting source](<https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22766458861>).

## Rules for future updates

1. Always review Zoom summaries, Slack messages and project emails together, with at least a one-day overlap. Reread tracked older threads for new replies and backfill missing history.
2. Refresh the project overview when supported facts, features or responsibilities change. Keep uncertain ownership and implementation status visible.
3. Insert each new dated change entry above previous entries. Preserve older findings and source links, and clearly identify superseded status.
4. Distinguish review dates from event dates and deployment from validation. Advance source watermarks only when coverage supports it.
5. Verify all article links and the checkpoint after editing. No recurring automation is configured.

---

Working reference based on cited operational evidence and labeled meeting summaries. No project-system changes or independent deployment checks were performed during this research update.

## Maintaining this vault

[[Knowledge Base/Update Guide|Update guide and conventions]]
