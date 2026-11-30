---
title: "Knowledge Base"
type: "index"
tags: ["knowledge-base"]
created: "2026-11-18"
modified: "2026-11-30"
source_review_date: "2026-11-30"
research_checkpoint: "KB-2026-11-30-01"
---

# Project Knowledge Base

> [!info] Source coverage
> Working knowledge base | Source review: November 30, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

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

## Latest research: November 30, 2026

Updated eight articles: GoBig, Burninator, Bootstrap Manager and L1 Rule Engine, Otter, Repair V2 C&C / FRMS, Tango, Ticket Wizard, and Executive Reporting and GoBig Metrics. Other articles retain their last evidence-backed update. Project overviews stay first and changes remain newest first.

- Operators confirm all 251 affected Vera Otter work orders Ready. This enables procedures or team handoff; it does not prove Bootstrap or repair completion.
- Burninator attributes investigated Redfish 404s to host power state. Test-bundle PR 918 passes its build but awaits release. Separate ERoT signature verification remains blocking; automatic HoPS ticket closure did not fix it.
- E6 optics and missing-run work progressed. Compute-interface/hostname validation, a faulty DAC and exact ownership remain unresolved. NETWORK_READY and burn-in start remain unconfirmed.
- RMCS-40417 now separates Tango completion-artifact selection failure from Repair rejecting FAILED without a recommendation. Recovery requires coordinated current-state review; no deployed fix or successful retry is shown.
- Reported Tango access recovered; TANGO-854 remains active, and proactive alerts are requested. New tracker ETA requests name follow-up contacts but do not establish dates.
- WorkOrder, repair-order, tray and delivery counts remain separate. Production reporting guide retrieval failed again; no new live report was run.

## Coverage and update checkpoint

**Checkpoint KB-2026-11-30-01.** Research marker: November 30, 2026, 14:31:46 UTC / 6:31:46 a.m. PST. Seven targeted Slack channels were searched after November 27 and before December 1. All 95 search results across ten pages were reviewed. Four tracked threads were retrieved, including three pages of the E6 thread. Eight email searches since November 28 reached the end: no matching Zoom summaries, one unrelated RADIUS change-approval notice and no new project correspondence. No new Zoom decisions were inferred.

Production reporting guide retrieval returned an internal error. Direct recordings/transcripts remain unreviewed; modern Zoom Search/Ask tools are not exposed. No independent project-system, deployment or API tests were run. Historical/workspace coverage is incomplete; complete watermarks stay unset.

Use [[Knowledge Base/knowledge-base-checkpoint.json|the checkpoint]] for sources and next checks. Obsidian remains the primary destination.

Previously reviewed reporting sources: [Source](<https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22765868175).>); [Source](<https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22766458861>).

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
