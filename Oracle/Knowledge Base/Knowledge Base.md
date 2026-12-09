---
title: "Knowledge Base"
type: "index"
tags: ["knowledge-base"]
created: "2026-11-18"
modified: "2026-12-03"
source_review_date: "2026-12-03"
research_checkpoint: "KB-2026-12-03-01"
---

# Project Knowledge Base

> [!info] Source coverage
> Working knowledge base | Source review: December 3, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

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

## Latest research: December 3, 2026

Updated 13 articles. Beacon, Exec Services API and Multi-node Repair Automation retain their last evidence-backed update. Project overviews remain first; material architecture details are refreshed and incremental changes stay newest first.

- ROMA PHX migration is source-reported complete, while formal tracker closure and several routing behaviors still need acceptance. Current gaps include exact-signature restrictions, OTS handoff explanations and duplicate-event replay qualification.
- E6 racks 2521/2621 have source-reported burn-in completion and later rack-handoff progress. Rack 2627 still has PCIe3/validation issues. A later 2621 compute5 assessment timeout requires separate recovery and reconciliation with rack-level status.
- Vera ERoT recovery is coordinated through OHD/SCU/Burninator. SCU owns firmware upgrades; Burninator changes sequencing. Passing firmware/SPDM/Bootstrap outcomes and PR 918 deployment remain unconfirmed.
- The original failed assessment passed reassessment and reached AI2CO triage. Prevention and a new timeout remain open. No-remediation Otter completion is clarified; completed orders cannot be reopened.
- Engage Tango keeps summary/optional Object Storage contracts, with loop prevention and hydration work still pending. ORCA PR 281 is reported deployed to Predev/Production.
- Manufacturing architecture is documented from a directly read v7 page. Existing attempts APIs return retained history despite date context; GoBig automatic-site L10/L11 integration remains proposed.
- GoBig dashboard requirements now have a named epic. Active/open repair semantics, blocked-rack thresholds, Bouncer freshness and Ticket Wizard reconnect/approval reports remain unresolved.
- Week-to-date bounce is 173/412 handoffs (42%) over 161 unique bounced tickets. Coverage/assisted counts differ by 65 tickets across emails and require reconciliation.

## Coverage and update checkpoint

**Checkpoint KB-2026-12-03-01.** Research marker: December 3, 2026, 15:17:07 UTC / 7:17:07 a.m. PST. Eight email searches since November 30 reached the end across 12 pages. Eighteen full bodies were reviewed: 13 meeting-summary emails, participant-forwarded Engage Tango notes and four project emails, including one duplicated weekly thread. Mixed candidate/personnel content was excluded from project articles.

Seven tracked Slack channels returned 188 results across 12 pages. A targeted E6 search added 12 results. Vera and ORCA threads were reread in full; an E6 historical thread page was retrieved but not exhausted, with current findings verified through targeted search. Directly reviewed Manufacturing architecture v7. The GoBig export detail page returned an internal error; source SQL and object paths there remain unread.

Modern Zoom Search/Ask tools remain unavailable; emailed summaries supplied meeting evidence. Direct recordings/transcripts, repositories and live project-system tests were not reviewed in this update. Historical/workspace coverage remains incomplete and complete watermarks stay unset.

Use [[Knowledge Base/knowledge-base-checkpoint.json|the checkpoint]] for exact evidence and next checks. Obsidian is the primary destination.

Earlier reviewed reporting sources: [Source](<https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22765868175).>); [Source](<https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22766458861>).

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
