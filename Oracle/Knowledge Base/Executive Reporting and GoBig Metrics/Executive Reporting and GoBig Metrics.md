---
title: "Executive Reporting and GoBig Metrics"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-11-19"
source_review_date: "2026-11-19"
research_checkpoint: "KB-2026-11-19-01"
source_html: "13-executive-reporting.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Executive Reporting and GoBig Metrics

> [!info] Source coverage
> Working knowledge base | Source review: November 19, 2026 | Sources: Zoom AI summaries, project emails and Slack. Direct recording and authoritative interface specifications remain unreviewed.

## Project overview

Based on November 17–18 Zoom AI summaries, project emails and Slack. The reporting design is under review following the November 18 cancellation. Recordings, API specifications and implementation were not reviewed.

### Purpose and scope

Add GoBig delivery and repair views to the executive reporting system used for ROMA and Commercial. The project measures repair outcomes and automation effectiveness from Repair V2/C&C data rather than assuming the old OTS reporting model transfers unchanged.

### Features and scope

- Delivery and repair tabs, repair/work-order volumes, reopenings, AI2CO involvement and time-to-resolution metrics.
- Earlier Phase 1 proposal, now under review: time-bounded repair and event APIs feeding extraction, transformation and metric calculation.
- Earlier Phase 2 proposal, now under review: event-based collection using repair.events after an agreed schema and publication path exist.
- Runbook effectiveness measures rather than equating every Tango-routed repair with successful AI resolution.

### People and responsibilities

| Person/team | Role described by source |
| --- | --- |
| Roman Goncharuk / reporting team | Review contracts, plan extraction/metric pipeline, build GoBig reporting tabs. |
| Himanshu Anil Joshi | Coordinate metric requirements and track API time filters and event publication. |
| Darsh Parikh | Coordinate C&C/Otter data-source discussion and share documentation. |
| Himanish Pathak / C&C team | Clarify repair/event API capabilities and supply contract details; exact task assignment needs confirmation. |
| Ritesh Kohad | Coordinate delivery and contract/ETA follow-up with Priya. |
| Priya Walia | Repair interface/stream prioritization contact, identified by the November 18 meeting email. Formal accountable ownership remains to be confirmed. |

### Architecture and integrations

**Prior proposed architecture, under review:** Repair V2/C&C repair and lifecycle-event data → bounded API collection → reporting transformations → metric calculation → executive delivery/repair views. The proposed later stream was repair.events. It is distinct from the operational repair.timeline integration and must not be assumed available simply because timeline events exist.

A repair can contain multiple work orders. The metric model must retain repair IDs, work-order identity, state/timestamps, reopening events and AI2CO involvement. The November 18 summary clarifies distinct repair IDs for created counts; exact work-order/cycle/reopen mapping and reporting-window semantics remain open.

### ROMA and GoBig role

ROMA/Commercial provide the reporting pattern, but their OTS labels/component history do not directly define GoBig counts. Leadership needs comparable, defined metrics without double-counting repairs, work orders or escalations.

### Current project context

**Reviewed November 19, 2026:** The November 17 API-first plan is now under review after Ritesh canceled the November 18 Repair-data meeting because the design changed. Distinct repair counts and AI-assisted population are clarified in the standup; cycle/reopen definitions, source contracts and delivery dates still need agreement.

[[#November 19, 2026: incremental update|Read the latest changes and source links below.]]

## Changes, newest first

### November 19, 2026: incremental update

Events below are from November 18–19. Meeting summaries are AI-generated and source-reported tests were not independently repeated.

**Design status changed.** At 15:27 UTC on November 18, Ritesh's Repair-data meeting request proposed sourcing Repair data for a report by Friday, November 20, with event sourcing longer term. At 18:28 UTC he canceled the meeting, saying the design had changed and would return to the whiteboard. **Inference:** the November 17 API-first proposal needs reconfirmation. The cancellation provides no replacement contract or confirmed delivery commitment.

**Metric population clarified, formulas still open.** The Asgard summary says created metrics should count distinct repair IDs. AI-assisted metrics cover the assisted population, rather than only successfully resolved cases. It alternates between work orders and cycles, so their mapping, repeated work and reopenings still need agreement. Do not equate Tango exposure with resolution effectiveness or assume a GoBig reopen status exists.

**CP data quality and owners.** Hajar described manual weekly GoBig collection and discrepancies to reconcile with Roman's team. Ritesh's CP-sync email asks for ROMA and GoBig metric correctness. The ROMA standup assigns Pratima normalization/cron repair and exact metric logic, including separate pre/post-handover data, with Ritesh coordinating. Friday implementation and Monday manual fallback/readiness are targets, not confirmed outcomes. The summary's fetched, normalized and visible counts cannot support a completion forecast.

**Integration decisions still needed.** Ritesh is coordinating with Priya/Himanish for data contracts to Roman. The same AI summary alternates APIs and events; the later cancellation means neither is promoted to a settled new design. Keep `repair.events` separate from `repair.timeline`. The proposed second Tango assessment before AI2CO work will also affect AI-assisted counts and cycle definitions once its contract is agreed.

**Recommended next acceptance step.** Agree a metric dictionary with repair/work-order/cycle IDs, reporting window/timezone, pre/post-handover cohort, AI-assisted versus AI-resolved states and TTR clocks. Reconcile a sample against operator cases before publishing leadership figures. This is a recommendation, not a completed validation.

**Sources:** [November 18 earlier Repair reporting meeting request](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQR0y0AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 email: reporting design changed and meeting canceled](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQR0y7AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpXAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 email: ROMA and GoBig CP data validation](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQR0y3AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 ROMA post-handover standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpWAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 Slack: three escalation stories created](<https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1795053522101979>).

### November 18, 2026: initial research snapshot

The November 17 meeting summary records agreement on an API-first implementation, with event streaming later. Requested API time filters, exact schemas, event publication ETA and data availability remain dependencies. No pipeline deployment or validated dashboard result is established.

**Open definitions:** distinguish distinct repairs from work orders and AI2CO escalations; define reopen events, created/resolved windows, timezone, TTR start/stop clocks and mean/median aggregation. Treat Tango involvement as exposure, not proof of effective automation.

**Source uncertainty:** the summary alternates the tracking-ticket assignee between Himanshu and Himanish. Confirm the named accountable owner. The requested publication deadline is a meeting target, not a validated commitment.

**Recommended acceptance:** agree an example API contract and reconcile a seven-day sample of repairs, work orders and events against operator cases before publishing leadership metrics. This is a recommendation, not an action completed by this review.

**Sources:** [November 17 executive-metrics meeting: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpUAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

---

Source-reported requirements and labeled recommendations. No implementation or deployment was performed.
