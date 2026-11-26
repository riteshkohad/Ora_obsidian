---
title: "Knowledge Base"
type: "index"
tags: ["knowledge-base"]
created: "2026-11-18"
modified: "2026-11-26"
source_review_date: "2026-11-26"
research_checkpoint: "KB-2026-11-26-01"
---

# Project Knowledge Base

> [!info] Source coverage
> Working knowledge base | Source review: November 26, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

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

## Latest research: November 26, 2026

Updated 13 existing articles. Beacon, Exec Services API and Multi-node Repair Automation remain unchanged without new service-specific evidence. Overviews stay first and incremental history remains newest first.

- All three tracked E6 racks still lack burn-in results. Vera SPDM inventory backfill is reported complete, but bootstrap is held for a firmware decision; the latest handoff shows 10/14 management-ready and zero bootstrap completions.
- The mock-tool renaming workaround is reported deployed. The platform verifier fix is merged for the next release, with rollout/retest unconfirmed. Project-access, missing-BMC and regional-connectivity issues remain separate blockers.
- GoBig Delivery Reporting v14 now documents manual Otter WorkOrder counts using current AI2CO assignment. CHSSW-947 requests date filters/finishedAt before validated cron automation. These units differ from earlier repair-count discussions.
- The E6 PSU work order has a confirmed Otter issue plus access renewal pending. NGLR order creation succeeded, while final validation, preproduction Inventory fixtures, UI list responses and broader repair modeling remain open.
- Cache preservation, four-service/cache separation and operational alarms are described as work/plans. Manufacturing CDU changes are reported complete, but handover acceptance and cron cadence still need confirmation.
- ROMA dev/preproduction setup progressed; Production/Platform migration completion and PHX feature dates remain unconfirmed.

## Coverage and update checkpoint

**Checkpoint KB-2026-11-26-01.** Research marker: November 26, 2026, 17:40:53 UTC / 9:40:53 a.m. PST. Seven targeted Slack channels were searched after November 23 and before November 27, all pages reviewed. Three full tracked threads were reread. Six email searches reached the end. Seven full emails were read: four Zoom summaries, a temporary-contact reply and two change requests. Three summaries supplied project evidence; one was scheduling only. Two 1:1 summaries were excluded from project research.

Directly reviewed [GoBig Delivery Reporting v14](<https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22766458861>). Its environment-specific API guides remain linked but unread. Modern Zoom Search/Ask tools were unavailable; summaries were read through email. No direct recordings or independent project/deployment tests were reviewed. Historical/workspace coverage remains incomplete and complete watermarks stay unset.

Use [[Knowledge Base/knowledge-base-checkpoint.json|the checkpoint]] for exact evidence and next checks. Obsidian remains the primary destination; HTML backups and OneNote are unchanged.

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
