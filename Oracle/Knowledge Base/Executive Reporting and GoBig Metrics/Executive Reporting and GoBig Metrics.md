---
title: "Executive Reporting and GoBig Metrics"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-11-18"
source_review_date: "2026-11-18"
research_checkpoint: "KB-2026-11-18-01"
source_html: "13-executive-reporting.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Executive Reporting and GoBig Metrics

> [!info] Source coverage
> Working knowledge base | Source review: November 18, 2026 | Sources: Zoom AI summary retrieved through email. Direct recording and authoritative interface specifications remain unreviewed.

## Project overview

Based on a November 17 Zoom AI meeting summary retrieved through email. The recording, API specification and implementation were not reviewed.

### Purpose and scope

Add GoBig delivery and repair views to the executive reporting system used for ROMA and Commercial. The project measures repair outcomes and automation effectiveness from Repair V2/C&C data rather than assuming the old OTS reporting model transfers unchanged.

### Features and scope

- Delivery and repair tabs, repair/work-order volumes, reopenings, AI2CO involvement and time-to-resolution metrics.
- Phase 1: time-bounded repair and event APIs feeding extraction, transformation and metric calculation.
- Phase 2: event-based collection using the proposed repair.events stream after an agreed schema and publication path exist.
- Runbook effectiveness measures rather than equating every Tango-routed repair with successful AI resolution.

### People and responsibilities

| Person/team | Role described by source |
| --- | --- |
| Roman Goncharuk / reporting team | Review contracts, plan extraction/metric pipeline, build GoBig reporting tabs. |
| Himanshu Anil Joshi | Coordinate metric requirements and track API time filters and event publication. |
| Darsh Parikh | Coordinate C&C/Otter data-source discussion and share documentation. |
| Himanish Pathak / C&C team | Clarify repair/event API capabilities and supply contract details; exact task assignment needs confirmation. |
| Ritesh Kohad | Coordinate delivery and contract/ETA follow-up with Priya. |
| Priya | Manager contact for interface/stream delivery prioritization; full identity and formal accountability are not established by this summary alone. |

### Architecture and integrations

Repair V2/C&C repair and lifecycle-event data → bounded API collection → reporting transformations → metric calculation → executive delivery/repair views. The intended later stream is repair.events. It is distinct from the operational repair.timeline integration and must not be assumed available simply because timeline events exist.

A repair can contain multiple work orders. The metric model must retain repair IDs, work-order identity, state/timestamps, reopening events and AI2CO involvement. The summary alternates between repair-level and work-order-level counts, so no final “created ticket” formula is adopted here.

### ROMA and GoBig role

ROMA/Commercial provide the reporting pattern, but their OTS labels/component history do not directly define GoBig counts. Leadership needs comparable, defined metrics without double-counting repairs, work orders or escalations.

## Changes, newest first

### November 18, 2026: initial research snapshot

The November 17 meeting summary records agreement on an API-first implementation, with event streaming later. Requested API time filters, exact schemas, event publication ETA and data availability remain dependencies. No pipeline deployment or validated dashboard result is established.

**Open definitions:** distinguish distinct repairs from work orders and AI2CO escalations; define reopen events, created/resolved windows, timezone, TTR start/stop clocks and mean/median aggregation. Treat Tango involvement as exposure, not proof of effective automation.

**Source uncertainty:** the summary alternates the tracking-ticket assignee between Himanshu and Himanish. Confirm the named accountable owner. The requested publication deadline is a meeting target, not a validated commitment.

**Recommended acceptance:** agree an example API contract and reconcile a seven-day sample of repairs, work orders and events against operator cases before publishing leadership metrics. This is a recommendation, not an action completed by this review.

**Sources:** [November 17 executive-metrics meeting: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpUAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

---

Source-reported requirements and labeled recommendations. No implementation or deployment was performed.
