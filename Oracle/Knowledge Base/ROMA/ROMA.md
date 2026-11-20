---
title: "ROMA"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-11-20"
source_review_date: "2026-11-20"
research_checkpoint: "KB-2026-11-20-01"
source_html: "09-roma.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# ROMA: delivery and post-handover project map

> [!info] Source coverage
> Working knowledge base | Source review: November 20, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

## Project overview

Purpose, features and people, followed by architecture and delivery context. Based on evidence reviewed through November 20, 2026. Feature descriptions do not imply Production readiness.

### Purpose and scope

The reviewed sources describe ROMA delivery and post-handover repair operations, existing GB200 GPU/switch support, OTS evidence, and Tango runbook automation. They do not provide an authoritative ROMA program specification or define its complete infrastructure architecture.

### Features and scope

- Delivery and post-handover GPU/switch repair operations.
- Existing OTS evidence and Tango runbook automation.
- Ticket Wizard investigations and operational dashboards.
- Migration of selected workflows to Repair V2/Otter; complete migration is not established.

### Roma Ingestion Phases

![[file-20261120084543439.png]]

### People and responsibilities

These are people identified in the reviewed sources. Contributor or contact status does not establish formal ownership. Unconfirmed owners remain marked.

| Person or team | Role supported by the evidence |
| --- | --- |
| Pratima Yadav | ROMA post-handover tracking and blocker discussions. |
| Darsh Parikh | Runbook, OTS-evidence and migration discussions. |
| Ritesh Kohad | Leadership follow-up on Tango blockers in the reviewed meeting summary. |
| Nikhil Mollay | Ramping with Pratima on Tango repair automation; no final ownership handoff established. |
| Program/service owners | Full accountable ownership across delivery and post-handover remains to be confirmed. |

### Current delivery responsibilities

The November 18 standup assigns Ritesh and Pratima to drive the post-handover Tango migration with Thomas. Nikhil is ramping alongside Pratima on repair automation; a final handoff is not established. Pratima also has normalization and CP metric-calculation follow-up. Migration scope excludes pre-handover under this direction, and completion depends on compatible tools, access and fallback validation.

### Existing workflow and migration

In the cited ROMA-Tango workflow, Tango records operations as OTS comments. Diagnostic descriptions, DCGM output, recovery history, rerun results, and job/log references inform repair decisions. Moving a runbook to Repair V2 requires preserving that evidence and translating its input and output contracts.

On November 5, an onboarding message identified [tango-platform-devs/roma](<https://github.oci.oraclecorp.com/tango-platform-devs/roma>) as the migrated repository. Repository content and deployment state were not inspected.

### How the projects fit

- Tango: automated assessment and runbook operations.
- Ticket Wizard: operator investigation and repair visibility.
- Operations dashboards: delivery and post-handover queue/reporting views.
- Repair V2/C&C and Otter: the target integration discussed for migrating existing GPU/switch repair SOPs and workflows.
- Warminator: the cited post-handover diagnostics path before Tango.

This is an integration map assembled from operational discussions, not a statement that every ROMA flow has already migrated.

[[#Changes, newest first|See dated changes and their source links below.]]

### Current project context

**Reviewed November 20, 2026:** The 22.3 operations dashboard is reported stale. Runbook fixes and OTS-normalizer optimization progressed, but deployment coverage, backlog completion and the platform cutover remain unverified. TANGO-688 is reported released in Abilene Production and awaits operator experimentation.

[[#November 20, 2026: incremental update|Read the latest changes and source links below.]]

## Changes, newest first

Dates below are knowledge-base review dates. Event dates remain in the text and source links. Future updates belong above the prior entry.

### November 20, 2026: incremental update

Review date: November 20. Events are from November 19–20; source times are retained where material. Meeting summaries are AI-generated and reported tests were not independently repeated.

**Operational visibility is impaired.** Jihane reported stale 22.3 dashboard data on November 19, preventing rack-progress tracking. No confirmed recovery is present. Pratima reports an optimized OTS query/normalizer, but a same-day backlog-completion target is not evidence of complete or correct historical data.

**Runbook changes have remaining cases.** Hossam reports a published/tested transceiver-error runbook, with SSH/tool limitations and five agent-runbook edge cases still under investigation. Saif reports a merged correction for cable-cartridge naming variants in NVSwitch repair handling. Production regression coverage is not shown. Hossam is to list manually removed blocking labels for rehydration follow-up; do not assume all hold/release behavior is automated.

**Platform transition is not complete.** The walkthrough describes substantial Tango migration progress and the intended ability to develop tools/runbooks with less external release dependency. Thomas still needs to confirm next steps and when the team can use it. The percentage is a meeting estimate, not measured acceptance. The previously directed scope remains post-handover only. Nikhil and Pratima also plan an OpsHub backend-separation architecture/transition review with Ritesh.

**Hold/release release status changed.** Hesam reports TANGO-688 released to Prod Tango ABL, and Ritesh asks Pratima to organize experimentation with Hridya and Tomas. Acceptance is not confirmed and this is distinct from kill-switch readiness. A separate unsupported Phoenix signature needs SOP approval and a dedicated runbook under AI2CO-2042; source authors requested TANGO-790 closure, but closure is unconfirmed.

**Sources:** [November 19: ROMA 22.3 dashboard stale](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795098525247049>); [November 19 ROMA post-handover standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpdAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 19 Tango migration and Ticket Wizard walkthrough: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpgAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 19: TANGO-688 released to Prod Tango ABL](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795125471666109>); [November 20: operator discussion requested for TANGO-688](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795187330785379>); [November 20: unsupported error signature needs SOP and runbook](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795175067528389>); [November 20: AI2CO-2042 created for follow-up](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795177974192759>).

### November 19, 2026: incremental update

Events below are from November 18–19. Meeting summaries are AI-generated and source-reported tests were not independently repeated.

**Migration scope clarified.** Oleksii directed that the current Tango migration and tool testing cover post-handover devices only. Ritesh and Pratima are to drive it with Thomas. Do not expand this direction to pre-handover. The separate walkthrough describes an earlier RMC deployment and a Tango Kubernetes platform, but its completion percentages are ambiguous. Tool compatibility, access, Thomas's review and fallback behavior still need validation.

**People and reporting.** Nikhil is assigned to ramp with Pratima on repair automation. The summary is inconsistent about the later Commercial transition, so no final ownership handoff is recorded. Pratima is assigned normalization/cron remediation and exact CP metric logic, separating pre- and post-handover populations. Ritesh coordinates reporting and interface dependencies. Friday implementation and Monday readiness/manual fallback are meeting targets, not verified delivery.

**Data quality remains open.** The summary mixes fetched, normalized and visible counts and gives no reliable historical-completion forecast. The demonstrated `100 - bounce rate` coverage calculation is not adopted as a general formula without a denominator and reporting cohort. Ritesh's CP-sync email asks for ROMA and GoBig data correctness checks. Pending-human-action labels and automated hold/release remain Tango follow-ups. The LSE-stop Hub integration is reported complete, but Tango Production deployment/testing remains outstanding.

**Dependency tracking.** The tracker discussion calls for Tango requirements across ROMA, GoBig and Manufacturing in one tracker, with non-Tango GoBig dependencies tracked separately. Darsh coordinates ticket/status/owner updates and cross-team ETA review; Ritesh supports escalation of missing commitments.

**Sources:** [November 18 ROMA post-handover standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpWAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 Tango platform walkthrough: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpcAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 email: ROMA and GoBig CP data validation](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQR0y3AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpXAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 project-tracker discussion: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpbAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 18, 2026: incremental update

New source evidence from November 17–18. Reported tests and recovery are attributed to source authors; no project-system actions were performed in this review.

**Runbook evidence gaps:** November 17 AI summaries report Meryem blocked on an official SOP for a manual-network-acceptance leaf-node-link signature, with inconsistent remediation in prior tickets. Iris and Ritesh investigated available tickets/runbooks; the authoritative SOP owner is not reliably identified by the summaries. Hossam has backend I2C work under review and is expected to monitor deployed invariant-fault automation trends once reporting is trustworthy.

**Bounce-report state:** a later summary reports the report published in Production but undercounting because of timeout/cron failures. Use it for backlog prioritization only after reconciliation; deployment is not data correctness.

**ROMA release inclusion:** a thread first confirms a commit in preproduction, then Sreeram reports a revert/remerge and uncertainty that his change remains included. Verify the active artifact before claiming delivery.

**Sources:** [November 17 ROMA post-handover standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpOAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 17 SOP investigation: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpQAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 17 bounce-report/SOP discussion: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpTAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 17: ROMA release inclusion uncertainty](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794930286653549>).

### November 17, 2026: incremental update

New evidence from November 14–17. Slack statements and emailed portfolio content are distinguished from Zoom AI meeting summaries. Source-reported tests were not independently rerun.

**Post-handover backlog:** Pratima’s November 16 AI meeting summary describes using bounce reports and error signatures to identify runbook gaps, with a Production-report fix/deployment and a categorized backlog tracker still to do. Two reported source weeks are November 2–8 and November 9–15. Relative coverage estimates in the summary are not verified outcomes.

**Migration and controls:** TANGO-508’s November 13 target remains in the red-item follow-up; TANGO-229 is linked for context-aware matching, and TANGO-688 hold/release has a November 18 target. The November 17 tracker-update message does not establish delivered features. The November 16 kill-switch discussion says the control was not ready.

**Leadership coordination:** a November 16 AI summary assigns Ritesh standup/backlog leadership and CP status reporting, with Hajar on GoBig/NVSwitch follow-up. Knowledge transfer between Nikhil and Pratima is planned; the final duty split and completion are not established by these summaries.

**Sources:** [November 16 bounce-report discussion: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpMAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 16–17: tracker follow-up](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794851359065139>); [November 16: kill switch not ready](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794866290641709>); [November 16 leadership discussion: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpNAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

#### Overview context retained from the prior review

**Current coordination, reviewed November 17:** Pratima’s bounce-report work supports error-signature backlog prioritization. A leadership AI summary assigns Ritesh standup/backlog and CP reporting coordination; knowledge transfer involving Nikhil and Pratima is planned, not confirmed complete. [November 16 bounce-report discussion: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpMAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 16 leadership discussion: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpNAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 14, 2026: incremental update

The recovered November 13 project-overview AI summary describes ROMA as the Abilene delivery program and distinguishes ongoing delivery from post-handover work. It provides useful onboarding context, but program counts and schedule claims are not independently verified here.

A separate Ritesh/Pratima summary reports some ROMA post-handover OTS tickets were not being picked up by Tango. It identifies three red tracker items, including first-hall migration and context-aware behavior, requiring status/ETA follow-up. The summary gives a revised November 13 migration target but does not confirm completion or identify every item precisely.

The same summary associates the issue with bounce-rate concerns but supplies no measured causal analysis. Do not present a quantified impact or causal conclusion. Confirm ticket samples, tracker IDs, an accountable owner, and actual release status.

**Sources:** [Zoom AI summary received November 13: Tango tracker discussion](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAK6VuRAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [Zoom AI summary received November 13: project overview](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAK6VuPAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 12, 2026: initial research snapshot

Initial findings, risks, open questions and source links. Newer entries supersede older status where they differ; stable project explanations have moved to the overview above.

#### Leadership implications

Preserving automation behavior alone is insufficient if operator history or diagnostic context is lost. Prioritize evidence parity, explicit routing ownership, and completed end-to-end tests. Dashboard staleness and migrated-history differences can obscure actual repair progress.

#### Open questions

Confirm which ROMA repair types remain on OTS, which run in Repair V2, who owns post-handover service outcomes, and which SOPs are registered/versioned in Otter. Separate repository migration, application deployment, and operational acceptance.

#### Evidence

- [November 5: ROMA repository migration](<https://oracle.enterprise.slack.com/archives/C0CEQ74CWF6/p1793858972178419>)
- [November 4: OTS evidence needed for Repair V2 migration](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1793833262989349>)
- [November 5: portal parity review](<https://oracle.enterprise.slack.com/archives/C0CE5HRKCMD/p1793889296609279>)
- [November 2: expected post-handover diagnostics flow](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1793665002148159>)
- [September 28: proposed network-device repair integration](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1790639226941289>)

---

Facts are attributed to source discussions and labeled meeting-summary evidence. Inferences and recommendations are labeled. Reported tests are tests described by source authors; no project systems or deployments were tested in this review. Follow the checkpoint in the index for updates.
