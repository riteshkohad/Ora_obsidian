---
title: "Knowledge Base"
type: "index"
tags: ["knowledge-base"]
created: "2026-11-18"
modified: "2026-11-24"
source_review_date: "2026-11-24"
research_checkpoint: "KB-2026-11-24-01"
---

# Project Knowledge Base

> [!info] Source coverage
> Working knowledge base | Source review: November 24, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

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

## Latest research: November 24, 2026

Updated 13 existing articles and added separate [[Knowledge Base/Beacon Telemetry Collection Engine/Beacon Telemetry Collection Engine|Beacon]] and [[Knowledge Base/Exec Services API/Exec Services API|Exec Services API]] pages. Warminator remains unchanged without new service-specific evidence. Project overviews remain first; history stays newest first.

- GPU ingestion is now scheduled to begin December 3. Three tracked GDY1 E6 racks completed bootstrap but still await network readiness/BURNINATOR start; a separate Ring1 classification defect was corrected.
- TANGO-813 has a reported successful retest after routing configuration correction. A null-BMC inventory block, mock-verifier mismatch, manual-job ingestion policy bug and unfinished handback/reboot fixes remain separate gaps.
- LSE stop is reported live. Invalid post-handover hall lookups continue through fallback. TANGO-688 still has no passing hold-release retest.
- ORCA access PR 266 is reported deployed to Otter Production, with requester validation still missing. SCU/IDC onboarding and end-to-end repair checks remain open.
- ROMA backend deployments reset local Redis and can temporarily distort dashboard phases. A display recovered, but lifecycle refresh and a CP ticket-count jump still need reconciliation.
- Pareto V2 label/query compatibility is reported fixed; MTM and QUANTA CDU dependencies remain. Manufacturing Production polling is reported enabled, with handoff acceptance pending.
- Beacon and Exec Services API have independent build/release targets in the same codebase. The MADC automation leadership announcement is recorded without inferring project service ownership.

## Coverage and update checkpoint

**Checkpoint KB-2026-11-24-01.** Research marker: November 24, 2026, 15:20:00 UTC / 7:20 a.m. PST. Seven targeted Slack channels were searched after November 20 and before November 25, with all pages reviewed. The new daily-handoff channel was included. Three full tracked threads were reread. Six email queries reached the end and eleven full messages were reviewed: five Zoom summaries, an organization announcement, a portfolio excerpt and four FRMS change-request notices.

Three Zoom summaries supplied project evidence. One only coordinated a war room; personnel/career material in a 1:1 was excluded from project notes. Direct recordings, linked design pages and independent project-system checks remain unreviewed. Modern Zoom Search/Ask tools were unavailable, so summaries were read through email. Complete historical/workspace coverage and watermarks remain unset.

Use [[Knowledge Base/knowledge-base-checkpoint.json|the checkpoint]] for sources, tracked issues and next checks. Obsidian remains the primary destination; OneNote and historical HTML files are not updated.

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
