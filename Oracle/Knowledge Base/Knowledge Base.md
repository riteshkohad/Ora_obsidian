---
title: "Knowledge Base"
type: "index"
tags: ["knowledge-base"]
created: "2026-11-18"
modified: "2026-11-19"
source_review_date: "2026-11-19"
research_checkpoint: "KB-2026-11-19-01"
---

# Project Knowledge Base

> [!info] Source coverage
> Working knowledge base | Source review: November 19, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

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

## Latest research: November 19, 2026

Updated 11 project articles using Zoom AI summary emails, Slack discussions and project correspondence. Burninator and Warminator remain unchanged because this review did not establish new service-specific facts. Each updated overview reflects current evidence; dated history remains newest first.

- AI2CO-targeted escalations through Tango now have C&C BESA-31329, Tango TANGO-981 and Otter CHSSW-884. Implementation and the second-assessment contract remain open.
- NVSwitch tool/runbook retests are reported successful after configuration updates. Full coverage and TANGO-963 closure are unverified.
- TANGO-779 preproduction fallback incident is reported resolved. TANGO-978 one-minute default is merged, with deployment unconfirmed and broader timeout behavior disputed.
- The GoBig reporting design is under review after Ritesh canceled the Repair-data meeting. The prior API-first plan is historical context. Distinct repairs and AI-assisted population are clarified; cycle/reopen definitions remain open.
- Current ROMA migration direction covers post-handover only. CP normalization, metric correctness, tool/fallback validation and Tango-side kill-switch testing remain dependencies.
- Backend tenancy separation is proposed. Production ConfigMap capacity and mounted configuration blocked deployment. AGA4 still targets November 20 in the latest reviewed readiness message; E6/Ring-1 remains undated.

## Coverage and update checkpoint

**Checkpoint KB-2026-11-19-01.** Research marker: November 19, 2026, 14:14:14 UTC / 8:14:14 a.m. CST. Reviewed six targeted Slack channels with November 18–19 overlap, reached the end of each search, and reread fallback, cancellation, kill-switch and Ticket Wizard migration threads. Reviewed eight new Zoom email notices: seven substantive AI summaries and one insufficient-transcript notice. Also reviewed project correspondence and relevant FRMS approval-request emails. The checkpoint records exact queries and message IDs.

Direct Zoom Search/Ask tools were unavailable; summaries were read through email. No direct recording/transcript or live deployment validation was performed. Broader historical/workspace coverage remains incomplete, and complete watermarks stay unset. Source-reported tests and release notices are not independent validation.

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
