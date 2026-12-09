---
title: "Executive Reporting and GoBig Metrics"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-12-03"
source_review_date: "2026-12-03"
research_checkpoint: "KB-2026-12-03-01"
source_html: "13-executive-reporting.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Executive Reporting and GoBig Metrics

> [!info] Source coverage
> Working knowledge base | Source review: December 3, 2026 | Sources: Zoom AI summaries, project emails, Slack and GoBig Delivery Reporting v14. Direct recording and authoritative interface specifications remain unreviewed.

## Project overview

Based on Zoom AI summaries, project emails, Slack, GoBig Delivery Reporting version 14 read November 26, and the Predev reporting guide version 5 read November 28. The interim method is documented; manager approvals and API enhancements remain pending. The Production guide could not be retrieved. No recordings or live API execution were reviewed in this update.

### Purpose and scope

Add GoBig delivery and repair views to the executive reporting system used for ROMA and Commercial. The project measures repair outcomes and automation effectiveness from repair and work-order lifecycle data. The current interim method uses Otter WorkOrders; the old OTS reporting model does not transfer unchanged.

### Features and scope

- Interim Created/Resolved WorkOrder counts from current Otter APIs, calculated manually.
- Planned cron automation after date-filter/finish-timestamp delivery and validation under CHSSW-947.
- Pending definitions for GPU count, Tango coverage/runbooks, TTR and Created vs Resolved Ratio.
- Current working table excludes Ticket Wizard assisted percentage/runbook counts; manager confirmation of GoBig applicability remains required.
- Earlier repair/event API and repair.events proposals remain historical context, not proof of a deployed pipeline.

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

**Current documented interim flow:** existing Otter APIs → manual WorkOrder collection/counting → current AI2CO assignment and reporting-period rules → draft leadership report input. Created uses createdAt; Resolved temporarily uses current Finished state and stateUpdatedAt. CHSSW-947 is needed for creation/finish filtering and a dedicated finishedAt timestamp. Scheduled cron automation is planned only after delivery and validation.

This WorkOrder count model differs from earlier repair-ID/cycle discussions. Keep both units explicit. Historical repair.events plans are separate from operational repair.timeline; no event pipeline deployment is established by the reporting page. The Predev guide documents GET /20180828/workOrders, authorized OCI request signing, opc-next-page pagination and local date filtering. The list contract lacks server-side date-range or aggregate-count parameters. Exact team/site scope must be checked by the consumer. These are documented rules, not a live API validation performed here; Production guide retrieval failed.

### ROMA and GoBig role

ROMA/Commercial provide the reporting pattern, but their OTS labels/component history do not directly define GoBig counts. Leadership needs comparable, defined metrics without double-counting repairs, work orders or escalations.

### Current project context

**Reviewed December 3, 2026:** The latest bounce report is 173 returns / 412 handoffs (42%), affecting 161 unique tickets. Coverage and weekly assisted counts differ by 65 tickets and need reconciliation. Dashboard freshness/count semantics remain unresolved; no fresh Otter API report or CHSSW-947 delivery was verified.

[[#December 3, 2026: incremental update|Read the latest changes and sources below.]]

## Changes, newest first

### December 3, 2026: incremental update

Review date: December 3. New source events: November 30–December 3. Earlier events are labeled. Meeting summaries can misname services or compress state transitions; source-reported tests were not repeated here.

**Week-to-date bounce is an event ratio.** The December 2 email reports 161 unique bounced tickets, 173 returns and 412 AI handoffs: 173/412 = 42.0%. Do not divide the unique-ticket count by the handoff count and call it the same metric. Highest-volume examples include ps_run_pwr_fault_other (18 unique, 18/32 returns/handoffs), network_boot_failure (10 unique, 14/35), backend_hca_repeated_link_flap (10 unique, 12/37) and unclassified (8 unique, 10/10). The email asks for owners/corrective actions and a 20% target; the December 3 summary says that timing is unlikely. No achieved improvement is established. [December 2 week-to-date bounce-rate email](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGEQ%2FAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 3 ROMA daily sync: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcnzABAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Coverage cohorts must be reconciled.** The December 1 email reports 860/1,856 unassisted (46.34%): missing runbook coverage contributes 288 misses, missing signatures 176, and remaining categories 396. The first two account for 53.95% of misses. The earlier weekly KPI email reports 1,061 Tango-assisted out of the same 1,856 created, or 57.2%; subtracting 860 from 1,856 instead gives 996 assisted. The 65-ticket difference is unresolved. Cohort/time/assistance definitions need reconciliation before publishing a combined trend. The weekly email also reports 1,774 resolved, mean TTR 20.5h and created/resolved 1.05, as historical source-reported figures, not fresh counts from this update. [December 1 ROMA coverage-gap email](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAaivJXAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 30 ROMA weekly project email](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAaivJBAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Freshness is an active risk.** The December 2 daily sync reports the rolling seven-day Bouncer chart still ending at November 30. A separate Asgard summary describes a duplicate cursor-close fix tested locally with Production ADB, ready for merge. These may affect different paths; do not assume one fixed the other. No deployed refresh/reconciliation proves the chart current. [December 2 ROMA daily sync: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHesAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 2 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHeuAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Do not adopt a development report as final metrics.** The November 30 Asgard summary mentions a GoBig report with 252 work orders and one resolved, while both report stories remain open and its exact window is unspecified. Iris is assigned additional assisted/runbook metrics, which is not proof that prior reporting-table exclusions changed. Keep the dated report claim and proposed metric work separate from manager-approved definitions. [November 30 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAaiyCBAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 2 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHeuAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Delivery counts need phases.** Two E6 racks have source-reported burn-in completion with handover context; Vera’s work orders and repair counts remain separate from validated GPUs. A later compute5 exception prevents treating rack-level status as universal current readiness. The Production reporting guide was not retried in this update and remains unread; CHSSW-947/finishedAt delivery is unconfirmed. [December 2: burn-in status](https://oracle.enterprise.slack.com/archives/C0C5H94G725/p1796265633784439); [December 3: device exception](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796308414440939).

### November 30, 2026: incremental update

Review date: November 30. New operational discussions: November 28–30; the failed completion event is dated November 27. Older thread evidence is labeled as a reread. Source-reported checks were not independently repeated.

**Keep current operational counts separate from delivery metrics.** Darsh confirms 251 Otter work orders Ready and clarifies that this enables procedure execution or team handoff. These cannot enter a Finished/Resolved numerator simply because the block cleared. Separately, the November 28 report counts 252 repair orders across 14 Vera racks; it does not reconcile the earlier 179+ compute-tray scope. Keep work orders, repair orders, trays, racks and GPUs labeled. [November 29: 251 work orders confirmed Ready](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795984617899849); [November 29: Ready is Otter task status](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795984829009689); [November 28: 252-repair snapshot across 14 Vera racks](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795894397816139).

**Reporting integration gap remains explicit.** The Production reporting guide, page 22765868188, was retried November 30 and returned an internal error. The Predev v5 guide remains documented from the November 28 review. No API request, fresh counts, confirmed finishedAt delivery or approved metric changes were obtained in this update.

### November 28, 2026: incremental update

Review date: November 28. Operational events: November 26–28. Reporting guide: November 25, version 5. Source-reported checks were not independently repeated.

**Documented Predev integration, read November 28.** The November 25 version 5 guide describes read-only GET /20180828/workOrders on the Predev Otter API in us-ashburn-1, using the operator's authorized OCI security-token session. API region is independent of WorkOrder site. Response records are in data.items; follow the opc-next-page header as the next request's page parameter, retaining other filters. The guide uses limit=1000 and sortBy=timeCreated, sortOrder=DESC. No report query or authentication was executed in this update.

**Count rules and safeguards.** Created omits isActiveOnly so finished/canceled orders remain eligible, counts distinct workOrderId, and filters createdAt locally. Finished uses state=Finished, not status, then filters stateUpdatedAt locally. The documented list contract has no server-side date-range or aggregate count. Team/site API filters are substring matches, so consumers enforce exact assignedTeam/siteRef matches. Apply inclusive start and exclusive end in the agreed timezone; America/Chicago in the October example is not an approved universal reporting timezone.

**Limits on interpretation.** Current assignment and current Finished state exclude historical team attribution and later-reopened orders. Pagination is not an atomic snapshot. Missing dates make coverage incomplete; API errors must stop reporting rather than become zero counts. The guide reports November 25 Predev verification at 73 created and nine currently Finished for October across all locations, with zero missing dates. These are historical source-reported results, not fresh counts or tests run here. CHSSW-947 date filters/finishedAt and reporting approval remain unconfirmed. The Production guide retrieval failed, so no Production endpoint or current count is inferred. [Predev Created and Resolved WorkOrder Counts, version 5](https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22765868175).

### November 26, 2026: incremental update

Review date: November 26. Events are from November 24–26. Source-reported tests, releases and meeting plans were not independently repeated. The reporting-document version is identified separately.

**Direct document review supersedes the unresolved-input snapshot.** GoBig Delivery Reporting version 14, authored by Darsh and read November 26, defines a current short-term manual calculation with existing Otter APIs. Long term is a scheduled cron job after updated APIs are delivered and validated; the ETA is blank. The page copies ten field names from the saved November 16–22 ROMA report and says no GoBig tab exists there. It is a working reference needing manager confirmation, not an approved program metric specification.

| Working measure | Current documented population/time rule | Remaining limitation |
| --- | --- | --- |
| Created | Distinct WorkOrders currently assigned to AI2CO; createdAt in the reporting period, any current state. | Current assignment is not team-at-creation history. |
| Resolved | Distinct WorkOrders currently assigned to AI2CO, currently Finished; stateUpdatedAt in the period. | State update is an interim proxy, not guaranteed actual finish time. |
| Future finish reporting | Revisit after CHSSW-947; use finishedAt when delivered. | Date filters, timestamp semantics, delivery and validation remain pending. |

**Count units changed from earlier discussions.** These interim fields count WorkOrders, while earlier meeting summaries discussed distinct repair IDs and cycles. Do not blend those units or silently present this as the same finalized Created metric. A repair can contain several work orders. Whether GoBig Resolved means Otter Finished, and how reopened work orders and historical team changes are treated, still needs a decision.

**Field scope and approvals.** The document marks AI Assisted (Ticket Wizard) % and Ticket Wizard Runbooks as not needed for GoBig/ROMA in this working table. GPU count, AI Agent (Tango) %, Tango runbooks, mean/median TTR and Created vs Resolved Ratio still need definitions. Confirm timezone/week boundaries, trailing-four-week averaging, inclusion rules, denominators and TTR clocks. No metric values were inferred, and no accepted CP ticket-count reconciliation or GoBig report delivery is established.

**Integration references.** CHSSW-947 requests Otter creation/finish filters and dedicated finish time. The page links separate [Predev instructions](<https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22765868175>) and [Production instructions](<https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22765868188>) covering authentication, raw requests, pagination and local date filtering. Their contents were not fetched in this update. The prior repair.events design remains historical proposal, distinct from repair.timeline and the current documented Otter interim method.

**Sources:** [GoBig Delivery Reporting, version 14, read November 26](<https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22766458861>); [November 24: GoBig reporting page and CHSSW-947 created](<https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1795592420694679>); [November 24 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh3AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 24, 2026: incremental update

Review date: November 24. Events are from November 21–24. Meeting summaries and source-reported deployments/tests are attributed evidence, not independently repeated validation.

**Data anomaly needs reconciliation.** The November 23 dashboard review describes an incorrect all-management-ready rack distribution and then a display recovery. Lifecycle-repair/source refresh ages and a jump in weekly created-ticket counts remain open. Pratima is to verify the figures and share the collection method with Roman and backup contacts. No accepted corrected totals, denominator or root-cause analysis for the ticket jump is supplied.

**Cache behavior affects interpretation.** Sreeram confirms ROMA Redis is local to the backend pod, with deployment resets causing temporary incomplete/wrong rack-phase and repair views during rebuild. Treat those windows as a freshness/coverage issue, not a real bulk lifecycle transition. This source is explicitly ROMA; GoBig cache topology must be checked separately.

**Milestones and service names need boundaries.** Hajar now schedules GPU ingestion to begin December 3. Detailed GDY handoffs still show three E6 racks waiting on network readiness despite portfolio burn-in/Done statements. The portfolio also contains a contradictory November VR date. Do not publish those tracking labels as measured acceptance. Beacon and Exec Services API now release independently, but the announcement does not define this project's metrics API, report schema or pipeline readiness.

**Sources:** [November 23 dashboard and CP data review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh0AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 23: ROMA backend deployment resets local Redis cache](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795478764163039>); [November 23 GPU ingestion schedule: December 3](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795461468796429>); [November 24: three E6 racks still failing network readiness](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795516330123409>); [November 23 portfolio status excerpt received through email](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWApwyAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 23: Beacon and Exec Services API independent releases](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795478073679019>).

### November 21, 2026: incremental update

Review date: November 21. Events are from November 20–21. Meeting summaries are AI-generated; tests, releases and plans are attributed to their sources and were not independently repeated.

**Reporting inputs remain the immediate gap.** Ritesh clarified that the CP sync is for leadership incident/delivery reporting. Darsh is to align with Himanshu on sources for created/resolved Tango and Ticket Wizard counts, then involve Roman in delivery planning. Iris is mentioned as a possible Ticket Wizard data contact, but the AI summary transcribes the name inconsistently. No reviewed endpoint, schema, delivered dataset or reconciled report is supplied.

**Do not publish unsupported performance claims.** Hajar reports no concerning incidents and improved MTTR/bounce trends in the summary, but no accepted numbers, cohort or time window are present. The ROMA standup contains conflicting bounce numerators/percentages. Keep these as source discussion, not validated program metrics. A first ingestion signal also does not prove dashboard freshness or zero repair volume.

**Milestones must retain their meaning.** Hajar says E6 ingestion has started while Burninator performs bootstrapping. Yan Sun separately targets VR batch-1 bootstrap readiness for December 3. Construction RFS milestones, energization, bootstrap readiness, ingestion and customer handover are different events. The AI summaries mix dates and terminology; use explicit source milestones rather than collapsing them into one delivery date.

**Architecture still needs a contract.** The CP sync does not finalize the reopened GoBig reporting design or settle API versus event collection. The proposed Hub tenancy split may affect source placement/access; it is still under review. Keep `repair.events`, `repair.timeline`, distinct repair IDs and work-order/cycle definitions separate until agreed.

**Sources:** [November 20 GoBig CP sync: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hQxAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20 ROMA post-handover standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwOAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20, 10:27 a.m. PST: E6 ingestion started; Burninator bootstrapping](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795199250046309>); [November 20: Yan Sun gives December 3 VR batch-1 bootstrap-readiness target](<https://oracle.enterprise.slack.com/archives/C07D3PAMN91/p1795216595115549>); [November 20 GoBig weekly program update](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hQ0AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20 Hub infrastructure design-review invitation](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hQtAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 20, 2026: incremental update

Review date: November 20. Events are from November 19–20; source times are retained where material. Meeting summaries are AI-generated and reported tests were not independently repeated.

**Report freshness and population need explicit checks.** Himanshu says GoBig Production ingestion had not started as of November 20, 5:59 a.m. PST. An empty dashboard at that time is not evidence of zero repairs or zero failures. ROMA 22.3 dashboard data is separately reported stale and unusable for rack-progress tracking. Keep these source-readiness gaps visible before publishing leadership figures.

**Normalization progress is not reconciliation.** Pratima reports query/OTS-normalizer optimization and a same-day completion target. No validated backlog-completion result or reconciled metric sample is supplied. Planned backend separation also needs a confirmed data boundary and transition design; the summary's policy rationale was not independently verified.

**Acceptance remains open.** The stakeholder review asks teams to log end-to-end testing results in a common tracker and notes live integration failures plus a mocked Otter result used for downstream testing. Do not count mock-assisted tests as completed live repairs or assume a successful next action means the work order closed. No new agreed replacement for the reopened GoBig reporting design or final metric dictionary was found.

**Sources:** [November 20, 5:59 a.m. PST: Production ingestion had not started](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795183165118529>); [November 19: ROMA 22.3 dashboard stale](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795098525247049>); [November 19 ROMA post-handover standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpdAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 19 Repair V2 stakeholder review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwNAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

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
