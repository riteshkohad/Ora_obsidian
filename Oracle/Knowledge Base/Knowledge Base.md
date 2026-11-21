---
title: "Knowledge Base"
type: "index"
tags: ["knowledge-base"]
created: "2026-11-18"
modified: "2026-11-21"
source_review_date: "2026-11-21"
research_checkpoint: "KB-2026-11-21-01"
---

# Project Knowledge Base

> [!info] Source coverage
> Working knowledge base | Source review: November 21, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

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

## Latest research: November 21, 2026

Updated 12 of the 14 project articles using seven new substantive Zoom summaries, Slack and project emails. Warminator and Multi-node Repair Automation remain unchanged because no new service-specific evidence was established. Overviews stay first; dated changes remain newest first.

- E6 ingestion/bootstrapping is reported started on November 20. VR batch 1 is targeted ready for bootstrap by December 3, a separate milestone.
- TANGO-688 failed its single-ticket hold-release test. A separate initial LSE pause test worked, with final Abilene enablement pending.
- The Jira review describes service-team ticket creation/monitoring before Otter work orders. Darsh must implement the GoBig runbook's timeout/fallback; customer-tool ownership transitions to the GoBig team with Tango support.
- ROMA v3 reports post-handover traffic and RMC fallback. Weekend rollback, next-week full-traffic monitoring and repository transition are conditional plans, not completed cutover.
- CT triage PR 78 distinguishes pre/post-handover teams. ORCA GetWorkOrder access is tracked in CHSSW-929. Neither is confirmed deployed end to end.
- The Hub proposal keeps DevOps Portal shared over separate ROMA/GoBig/HPC backends/data. Manufacturing stabilization, backfill and handoff to Jialin's team remain planned.
- A flagged GPU-burn tool/runbook was removed and released; scan closure and replacement coverage are unconfirmed. CP source counts and dashboard freshness still need validation.

## Coverage and update checkpoint

**Checkpoint KB-2026-11-21-01.** Research marker: November 21, 2026, 17:57:07 UTC / 9:57:07 a.m. PST. Six targeted Slack channel searches after November 19 and before November 22 reached the end, with five full threads read, including a forwarded VR schedule update. Six email searches reached the end. Sixteen full emails were reviewed: seven unique Zoom summary meetings, two forward/reply copies, and seven project/administrative messages. Duplicate copies were not counted as additional meetings.

Modern Zoom Search/Ask tools were unavailable, so summaries were retrieved through email. Direct recordings, linked design-page contents and independent project/deployment checks remain unreviewed. Some fetched fields were withheld by the connector; missing fallback details were not reconstructed. Historical and workspace-wide coverage remain incomplete; complete watermarks stay unset.

Use [[Knowledge Base/knowledge-base-checkpoint.json|the checkpoint]] for reviewed messages, tracked issues and missing history. Obsidian remains the primary destination. HTML backups and OneNote are not update destinations.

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
