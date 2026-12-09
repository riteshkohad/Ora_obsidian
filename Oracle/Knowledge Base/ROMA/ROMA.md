---
title: "ROMA"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-12-03"
source_review_date: "2026-12-03"
research_checkpoint: "KB-2026-12-03-01"
source_html: "09-roma.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# ROMA: delivery and post-handover project map

> [!info] Source coverage
> Working knowledge base | Source review: December 3, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

## Project overview

Purpose, features and people, followed by architecture and delivery context. Based on evidence reviewed through December 3, 2026. Feature descriptions do not imply Production readiness.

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

**Organization update, November 23:** Mohamed Laharraf leads MADC automation and reports to Oleksii Korshenko. Hajar reports directly to Oleksii. Commercial repair execution moves to Safaa Aithagga's organization. This does not establish every project's service owner. [November 23 MADC repair and automation organization announcement](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWApwfAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### Current delivery responsibilities

The November 30 project email reports ROMA Repair migrated to Tango Platform in PHX, while the December 3 follow-up still requests formal TANGO-508 closure. Nikhil leads current ROMA Repair features and architecture, with Mohamed Laharraf’s team implementing. Hossam investigates unclassified failures; Meryem handles network-boot coverage; Saif works on repeated-link-flap tools. Pratima remains a transition/runbook knowledge source. Dev/preproduction Hub infrastructure work is separate from the reported post-handover migration.

### Existing workflow and migration

In the cited ROMA-Tango workflow, OTS comments retain operations, diagnostic output and recovery history. The November 20 review reports post-handover CPVTier1 traffic running on Tango Platform with temporary RMC fallback for failed/canceled jobs. Full rollout and repository transition remain gated on tests and monitoring. The old and new repositories must stay synchronized for a week after transition under the reported plan. Earlier onboarding identified the [ROMA repository](<https://github.oci.oraclecorp.com/tango-platform-devs/roma>); the new Platform repository URL was not retrieved.

```mermaid
flowchart LR
    A[OTS post-handover CPVTier1 traffic] --> B[Tango Platform: ROMA v3]
    B --> C[Platform processing]
    B -- Failure or cancellation --> D[Temporary RMC fallback]
```

The diagram records the earlier staged migration design. The November 30 project email now reports the post-handover PHX migration complete, with monitoring ongoing and formal tracker closure still requested. The diagram does not establish current acceptance of every routing path. Tools/endpoints differ across repositories; use the explicit pre/post-handover repository split below.

### How the projects fit

- Tango: automated assessment and runbook operations.
- Ticket Wizard: operator investigation and repair visibility.
- Operations dashboards: delivery and post-handover queue/reporting views.
- Repair V2/C&C and Otter: the target integration discussed for migrating existing GPU/switch repair SOPs and workflows.
- Warminator: the cited post-handover diagnostics path before Tango.

This is an integration map assembled from operational discussions, not a statement that every ROMA flow has already migrated.

[[#Changes, newest first|See dated changes and their source links below.]]

### Current architecture and integration details

Post-handover CPVTier1 uses roma-platform; pre-handover AI2CO uses roma. SOPs define runbook logic; tools expose operations used by the agent. Poller eligibility, current evidence, runbook applicability and OTS handoff explanations all affect whether a ticket receives useful automation. The reported PHX migration does not establish that every routing behavior has passed acceptance. [December 2 repository instruction](https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1796242503810409); [November 30 ROMA transition: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAaiyCDAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### Current project context

**Reviewed December 3, 2026:** PHX migration and runbook enhancements are reported complete, with post-migration monitoring ongoing. Nikhil leads project architecture/features and Mohamed’s team implements. Current priorities include unclassified coverage, context-aware routing, missing handoff explanations and reconciled bounce metrics.

[[#December 3, 2026: incremental update|Read the latest changes and sources below.]]

## Changes, newest first

Dates below are knowledge-base review dates. Event dates remain in the text and source links. Future updates belong above the prior entry.

### December 3, 2026: incremental update

Review date: December 3. New source events: November 30–December 3. Earlier events are labeled. Meeting summaries can misname services or compress state transitions; source-reported tests were not repeated here.

**PHX migration is now reported complete, with monitoring ongoing.** Ritesh's November 30 weekly email reports ROMA Repair migrated to Tango Platform in PHX and context-aware routing configured. It lists enhancements for backend_hca_opcode_transceiver_error_strike_1, ofr_requested_via_mechanic, gpu_count_mismatch and backend_hca_full_nic_error_strike_1; frontend_hca_opcode_port_error_strike_1 analysis found no further improvement. Treat this as the project status report, while the December 3 Slack follow-up still requests formal TANGO-508 completion and tracker closure. Backend portal migration is a separate effort. [November 30 ROMA weekly project email](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAaivJBAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 3: formal migration closure still requested](https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1796305953157949).

**People and repository boundary.** The December 2 daily sync assigns Nikhil end-to-end ROMA Repair feature/architecture leadership, with Mohamed Laharraf's team implementing. Hossam investigates unclassified failures; Meryem handles network-boot coverage; Saif works repeated-link-flap/tool issues. The explicit repository instruction is post-handover CPVTier1 → roma-platform, pre-handover AI2CO → roma. These are project working responsibilities, not a broader organizational change. [December 2 ROMA daily sync: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHesAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 2: pre/post-handover repository split](https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1796242503810409).

**Coverage work is broader than adding runbooks.** Investigate signatures absent on arrival versus added/removed in processing, runbook applicability, tool execution, routing policy and OTS handoff explanations. The Telos summary's possible correlation between a power event and NVSwitch failures is a hypothesis requiring ticket-time/hall checks, not an accepted RCA. Network-boot changes are reported merged/tested and under monitoring, while other tools and release work remain open. [December 2 Telos standup: forwarded Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHevAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 3 ROMA daily sync: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcnzABAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Context-aware selection has a concrete applicability gap.** In a reported network_boot_failure ticket, Tango prioritized newer Warminator PCIe evidence. A relevant PCIe runbook existed but required exact ilom_pcie_root_port_fatal_error and described a different component path. Krishna and Niklas attribute non-selection to that restriction. They discuss tuning custom guidance; no accepted fix is shown. Escalation details exist in Tango, but Niklas says posting the no-runbook explanation into OTS would need implementation. Do not equate a configured context-aware feature with useful remediation or complete handoff notes. [December 2: reported selection and missing OTS explanation](https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1796259600412889); [December 2: applicability findings](https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1796267106303849); [December 3: exact-signature restriction and OTS gap](https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1796294614733719).

**Duplicate jobs did not mean duplicate reboots in the investigated pair.** Ayush reports that a first job's OTS Open→In Progress write was rediscovered as a new poller event while the component was still AITriage. Replay later created follow-up jobs after AI2CO handback because the production workflow build did not recheck the original policy against the current ticket. The Router saw aitriage_pending_human_action and stopped both follow-ups before device calls. A fix in main adds that policy recheck and skips job creation; qualification/rollout is tracked in TANGO-1126, with no deployed retest shown. [December 2: duplicate-event/replay investigation](https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1796284608224759); [December 3: TANGO-1126 tracking](https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1796296040536709).

**Dates and connectivity have different acceptance scope.** Hajar asks whether TANGO-688 remains on track for PHX December 4 and asks for an assignment-based ownership release date. These are pending confirmations. Jitu reports the NMC API change deployed and Tango PHX→NMC TP5 SYD connectivity working after policy changes. Darsh requires a temporary ILOM tool/runbook plus C&C repair/work-order evidence before accepting TANGO-527 end-to-end. The December 3 follow-up still asks whether an E6 runbook executes successfully. Network API reachability alone is not that acceptance. Platform logs are reported in Lumberjack, not Loki. [December 1: NMC connectivity report](https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1796154854044269); [December 2: required end-to-end acceptance example](https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1796205055523929); [December 3: remaining dates/status requests](https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1796305953157949); [November 30: platform logging location](https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1796056827930389).

**Week-to-date bounce is an event ratio.** The December 2 email reports 161 unique bounced tickets, 173 returns and 412 AI handoffs: 173/412 = 42.0%. Do not divide the unique-ticket count by the handoff count and call it the same metric. Highest-volume examples include ps_run_pwr_fault_other (18 unique, 18/32 returns/handoffs), network_boot_failure (10 unique, 14/35), backend_hca_repeated_link_flap (10 unique, 12/37) and unclassified (8 unique, 10/10). The email asks for owners/corrective actions and a 20% target; the December 3 summary says that timing is unlikely. No achieved improvement is established. [December 2 week-to-date bounce-rate email](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGEQ%2FAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 3 ROMA daily sync: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcnzABAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Coverage cohorts must be reconciled.** The December 1 email reports 860/1,856 unassisted (46.34%): missing runbook coverage contributes 288 misses, missing signatures 176, and remaining categories 396. The first two account for 53.95% of misses. The earlier weekly KPI email reports 1,061 Tango-assisted out of the same 1,856 created, or 57.2%; subtracting 860 from 1,856 instead gives 996 assisted. The 65-ticket difference is unresolved. Cohort/time/assistance definitions need reconciliation before publishing a combined trend. The weekly email also reports 1,774 resolved, mean TTR 20.5h and created/resolved 1.05, as historical source-reported figures, not fresh counts from this update. [December 1 ROMA coverage-gap email](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAaivJXAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 30 ROMA weekly project email](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAaivJBAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Freshness is an active risk.** The December 2 daily sync reports the rolling seven-day Bouncer chart still ending at November 30. A separate Asgard summary describes a duplicate cursor-close fix tested locally with Production ADB, ready for merge. These may affect different paths; do not assume one fixed the other. No deployed refresh/reconciliation proves the chart current. [December 2 ROMA daily sync: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHesAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 2 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHeuAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 26, 2026: incremental update

Review date: November 26. Events are from November 24–26. Source-reported tests, releases and meeting plans were not independently repeated. The reporting-document version is identified separately.

**Migration progress has not closed acceptance.** Nikhil reports dev/preproduction setup complete and plans another architectural-integration test before closing stories and preparing Production. Hajar's November 26 status request still asks what remains in TANGO-508 after a reported roughly 90% ticket-flow snapshot. No authoritative repository green signal or full cutover is supplied. The percentage is a reported snapshot, not measured completion across tools and fallback paths.

**Runbooks and root-cause work.** Hossam reports backend HCA and NVMe SOP updates. Meryem is implementing an ILOM access check before SSHFS to avoid unnecessary handbacks. Her job-based bounce analysis differs from a dashboard showing zero; no accepted program rate is adopted from the summary's small sample. Saif tracks RMCS-40117 for signatures changing from link-flap to physical-ops after CT replacement, plus ILOM login and stale GNMI checks. Those investigations do not establish a general remediation or data-refresh fix.

**Controls and dashboard dependencies.** Hajar requests PHX dates for TANGO-688 and context-aware matching. The reread Abilene hold-release thread still has its failed operator test and no passing update. Conditional enrichment has TANGO-1042 but no deployment confirmation. Cache-preservation work and the discussed December dashboard transition are pending rather than completed data-quality corrections.

**Sources:** [November 24 ROMA standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh1AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 26: PHX deployment and migration completion status requested](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795699331140969>); [November 24: TANGO-1042 conditional enrichment requested](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795539244562309>); [November 24 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh3AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 24, 2026: incremental update

Review date: November 24. Events are from November 21–24. Meeting summaries and source-reported deployments/tests are attributed evidence, not independently repeated validation.

**Platform transition remains conditional.** Pratima's November 23 standup still says engineers will be notified when to use Tango Platform and the new repository. No final contribution green signal, full-traffic cutover or removal of RMC fallback is established. Nikhil reports dev infrastructure ready, preproduction build in progress and artifact deployment planned. Keep these separate from completed Production migration.

**Manual runs retain ingestion behavior.** Niklas explains that a live OTS comment came from the original SSHFS ingestion hook, not a tool call. Subsequent manually triggered jobs inherited that policy; TANGO-1040 tracks the bug. Do not treat a development tool profile as suppressing all ingestion writes. TANGO-1028 separately tracks failed-remediation tickets not returning from AITriage.

**Runbook evidence and identifiers.** Hossam reports agent-v13 changes and bulk updates to open tickets. His proposed SSD SOP addresses serial numbers changing after reboot and needs Tier 2 review before adoption. A custom customer signature has no standard SOP; the team plans to document why that ticket is closed rather than claim remediation coverage. Saif is following CHS routing, SSHFS/ILOM checks and reader-logic fixes. PR 79 addresses an NVSwitch empty-target mismatch that paused jobs after the underlying action succeeded; release/retest is unconfirmed.

**Controls and dashboards.** Iliass reports LSE stop live; invalid-hall post-handover enrichment uses a continue fallback in the sampled jobs. TANGO-688 still has no passing hold-release retest. ROMA backend deployments reset local Redis, temporarily distorting rack phases. A later view reportedly recovered, but lifecycle refresh and CP created-ticket counts remain under investigation.

**People.** The organization announcement names Mohamed Laharraf as MADC automation lead and Safaa's organization for commercial repair execution. The standup identifies Saif, Hossam and Meryem transitioning into the automation team. Treat those as team/reporting changes; per-project service ownership and acceptance duties still need explicit assignment.

**Sources:** [November 23 ROMA standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwhwAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 24: TANGO-1040 manual jobs inherit ingestion policy](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795523632344879>); [November 23: ingestion hook posts OTS comment outside tool profile](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795454446333419>); [November 23: TANGO-1028 tracks unsuccessful jobs left in AITriage](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795455835695439>); [November 21: runbook/tool target mismatch causes human pauses](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795299726206859>); [November 24: PR 79 accepts empty NVSwitch reboot target](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795508572196979>); [November 22: LSE stop flow reported live](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795375166920589>); [November 23: LSE API 409s with continue fallback](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795473710495389>); [November 24: enrichment also runs for post-handover tickets](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795516862255159>); [November 23: ROMA backend deployment resets local Redis cache](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795478764163039>); [November 23 dashboard and CP data review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh0AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 23 MADC repair and automation organization announcement](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWApwfAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 21, 2026: incremental update

Review date: November 21. Events are from November 20–21. Meeting summaries are AI-generated; tests, releases and plans are attributed to their sources and were not independently repeated.

**Migration now has a staged plan.** The November 20 review reports post-handover CPVTier1 traffic processed on Tango Platform/ROMA v3, using connectivity and tools in the Platform tenancy. Failed/canceled jobs fall back to RMC temporarily. Tomas is to validate remaining fixes, return to RMC over the weekend, and aim for all-traffic processing from Monday if testing succeeds. Repository contribution switches only after a green signal, tentatively Wednesday after monitoring. The summary's timing varies, so these are conditional next-week targets, not completed milestones. Based on the meeting date, Monday/Wednesday refer to November 23/25, but confirmation is required.

**Continuity and acceptance.** For one week after the repository transition, keep old and new repository changes synchronized daily to preserve fallback. The new repository differs in tools/endpoints. Some tool coverage remains untested, including power-cycle/SSHFS concerns. Source-reported job/tool counts lack a consistent observation window and do not establish a stable success rate. The migration plan invitation links TANGO-508 and the ABL-to-PHX plan; the plan page itself was not retrieved.

**Controls differ.** Pratima's TANGO-688 experiment failed to release the human-action hold and Hridya is investigating. Mahesh separately reports an initial successful LSE pause test through OpsHub; Iliass still needs final changes and Production enablement. These are separate controls with separate acceptance evidence.

**Runbooks and backend.** Hossam reports an NVLink-related change merged/released, with validation still needed and a job-creation limit after repeated AI-triage visits. Treat that limit as a reported case, not a verified global threshold. Nikhil is setting up dev/preproduction infrastructure and DB connectivity; Pratima/Nikhil are to maintain a migration milestone tracker and plan DB migration if live data begins arriving. A Monday Production push was discussed but not confirmed. Bounce counts in the AI summary conflict, so no new accepted bounce rate is recorded.

**Sources:** [November 20 ROMA platform migration review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwTAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20 migration invitation and plan link](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hQzAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20: hold-release test failed; Hridya investigating](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795207588771159>); [November 20: initial LSE pause test works; final enablement pending](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795196402002259>); [November 20 ROMA post-handover standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwOAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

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

