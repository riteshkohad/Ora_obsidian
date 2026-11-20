---
title: "Knowledge Base"
type: "index"
tags: ["knowledge-base"]
created: "2026-11-18"
modified: "2026-11-20"
source_review_date: "2026-11-20"
research_checkpoint: "KB-2026-11-20-01"
---

# Project Knowledge Base

> [!info] Source coverage
> Working knowledge base | Source review: November 20, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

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

## Latest research: November 20, 2026

Updated 12 existing project articles and added [[Knowledge Base/Multi-node Repair Automation/Multi-node Repair Automation|Multi-node Repair Automation]] as an evidence-limited workstream. Manufacturing remains unchanged because no new service-specific facts were established. Project overviews come first; dated changes remain newest first.

- GoBig Production ingestion had not started as of November 20, 5:59 a.m. PST. An empty Production view is not a zero-repair metric or evidence of eventual start time.
- TANGO-813 blocks PS-rack switch-IP resolution through Montreal NMC. Production and SJC preproduction deployment/retest remain unconfirmed.
- TANGO-688 hold/release is reported released to Prod Tango ABL; operator experimentation is pending. Kill-switch readiness remains separate and unconfirmed.
- C&C clarified PRE_REPAIR_DIAGNOSTICS naming. Otter procedure mapping, part availability and work-order completion still affect validation. A recovered old cancellation is confirmed for one repair only.
- Mayank proposes Otter work orders/C&C next actions instead of Jira as the final service-team escalation route. The cross-team outcome and second-engagement contract remain open.
- ROMA 22.3 dashboard data is reported stale. Normalizer optimization, backend separation and platform cutover remain unverified.
- Ticket Wizard's walkthrough adds grouping, bulk actions and administrator-reviewed runbook creation. Multi-node automation still needs a proper SOP and input contract.

## Coverage and update checkpoint

**Checkpoint KB-2026-11-20-01.** Research marker: November 20, 2026, 15:17:05 UTC / 7:17:05 a.m. PST. Reviewed six targeted Slack channels after November 18 and before November 21, reaching the end of all searches, plus six tracked full threads. Reviewed five new Zoom summary notices through email: four substantive summaries and one insufficient-transcript notice. Also reviewed project-email searches, a forwarded stakeholder invitation and a FRMS infrastructure approval request.

Modern Zoom Search/Ask tools were unavailable, so summaries were read through email. Direct recordings, the newly linked architecture documents and independent deployment validation remain unreviewed. Historical and all-workspace coverage remain incomplete; complete watermarks stay unset. Release notices, estimates and mocked test inputs are not end-to-end acceptance.

Use [[Knowledge Base/knowledge-base-checkpoint.json|the checkpoint]] for reviewed messages, tracked issues and missing history. Obsidian is the primary knowledge-management destination. HTML originals remain migration backups and OneNote updates remain disabled.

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
