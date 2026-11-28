---
title: "GoBig"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-11-28"
source_review_date: "2026-11-28"
research_checkpoint: "KB-2026-11-28-01"
source_html: "10-gobig.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# GoBig: delivery architecture and readiness dependencies

> [!info] Source coverage
> Working knowledge base | Source review: November 28, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

## Project overview

Purpose, features and people, followed by architecture and delivery context. Based on evidence reviewed through November 28, 2026. Feature descriptions do not imply Production readiness.

### Delivery objective

The November 9 launch announcement sets two objectives: deliver GPU capacity to customers, and stabilize tools/processes while exercising automation, dashboards, and pipelines. The operating approach begins with a war room and transitions to standard delivery as the system stabilizes.

### Features and scope

- GPU capacity delivery and stabilization of delivery tools/processes.
- Vera Rubin/E6 runbooks, repair orchestration, human procedures and validation.
- Ticket Wizard, operational dashboards and GDY data onboarding.
- Operational readiness, training, access and global shift coordination; actual ingestion status and end-to-end readiness remain unverified.

### People and responsibilities

These are people identified in the reviewed sources. Contributor or contact status does not establish formal ownership. Unconfirmed owners remain marked.

| Person or team | Role supported by the evidence |
| --- | --- |
| Oleksii Korshenko | Delivery-team launch plan and operating direction. |
| Hajar Belmehdi | Operational readiness tracker, runbook coordination and operator preparation. |
| Darsh Parikh | Runbooks, E6 dependencies and GDY exports. |
| Himanshu Anil Joshi; MuthuKutti Raja Selvakumar; Sreeram Kollu | Application/dashboard integration contacts; consult the individual project pages for scope. |
| Tango, FRMS/C&C, Otter, Inventory and Burninator teams | Cross-team integration dependencies; a complete program RACI is not established. |
| Ritesh Kohad | Named with Oleksii in the November 16 portfolio project row; standup and CP-status coordination described in the leadership AI summary. |

**Organization update, November 23:** Mohamed Laharraf leads MADC automation and reports to Oleksii Korshenko. Hajar reports directly to Oleksii. Commercial repair execution moves to Safaa Aithagga's organization. This does not establish every project's service owner. [November 23 MADC repair and automation organization announcement](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWApwfAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### Architecture map

**Working integration model:** delivery/testing services generate results and repair needs; Repair V2/C&C orchestrates repair state and prerequisites; Tango performs assessment/automation; Otter handles human procedures; validation confirms repair outcome; Ticket Wizard and dashboards expose work and progress. This synthesis combines several source scenarios. A single authoritative end-to-end GoBig design was not available.

### Project contributions

- Tango: adapt and test runbooks for Vera Rubin and E6, including host/ILOM connectivity and appropriate failure context.
- Repair V2/C&C: coordinate Inventory, diagnostics, assessment, procedures, state, and event history.
- Otter: register and execute procedures, route teams, and identify compatible spares.
- Ticket Wizard: provide operator access, repair visibility, and the operations calendar.
- Dashboard/GDY pipeline: ingest per-hall data and combine repair/health information.
- DevOps migration: preserve usable operator access and functional parity during cutover.
- Burninator/Warminator: testing, validation, and the cited post-handover diagnostic integration.

[[#Changes, newest first|See dated changes and their source links below.]]

### Current project context

**Reviewed November 28, 2026:** Vera Bootstrap is now failing SPDM checks after firmware validation and attestation clearing. Four more racks have source-verified Inventory backfill. E6 still awaits network readiness; rack 2621 PSU hardware is reported healthy. Reporting has a documented Predev API method, with Production details unverified.

[[#November 28, 2026: incremental update|Read the latest changes and sources below.]]

## Changes, newest first

Dates below are knowledge-base review dates. Event dates remain in the text and source links. Future updates belong above the prior entry.

### November 28, 2026: incremental update

Review date: November 28. Operational events: November 26–28. Reporting guide: November 25, version 5. Source-reported checks were not independently repeated.

**Vera moved past the firmware hold into failing Bootstrap tests.** Deepak reports 1.0.0 RC firmware validation complete late November 26 and tells the team to clear the Bootstrap block. Arindam reports clearing failed workflow attestations on November 27. This supersedes the earlier waiting-for-signal status, but does not prove the firmware installed on every tray or Bootstrap passed. [November 26: firmware validation signal](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795764351674209); [November 27: failed Bootstrap attestations cleared](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795775698786899).

**Two data/test boundaries must stay separate.** Four additional racks, outside the earlier ten-rack backfill, failed job preparation because Inventory had no SPDM identities. Dhiraj reports all 72 trays now have 26 identities each, verified through Production Inventory API and database, under RMCS-40357. Iris later reports clearing four-rack attestations. Source verification of Inventory is not a successful Burninator rerun. [November 27: four-rack Inventory backfill](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795808463826549).

**Current SPDM failure.** The latest handoff reports 179+ affected trays across 14 racks under RMCS-40397; an earlier handoff says 179 across ten. Treat the latest figure as source-reported scope requiring reconciliation. Rohith's sampled investigation, drafted with Codex assistance, reports 26 expected Inventory identities versus 11 advertised by OLOM, with 15 CPU/GPU/BlueField/CX identities missing and sampled HTTP 404 responses. A separate ERoT measurement signature failed despite matching nonce, identity and certificate-chain checks. Firmware versus verifier compatibility is not isolated. The source's possible known firmware defect is a hypothesis, not an accepted root cause. Muze/Jaya are asked to engage firmware/SPDM owners; accountable owner, correction and ETA remain unconfirmed. [November 27: source-reported SPDM investigation](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795851519701719); [November 28, 9:30 a.m. PST handoff](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795887054657209).

**E6 remains blocked at network readiness.** Racks 2521, 2621 and 2627 still await NETWORK_READY and BURNINATOR. The November 27 handoff reports eight reseated DAC connections with issues persisting and four inter-rack connections still missing. The November 28 handoff says direct Ring1 compute-to-MTOR connections are intentional and match DCMS; updated cutsheets are under IDNA-10312. CHS/LVV must confirm cabling/optics remediation, then NMC must confirm readiness and burn-in start. No passing readiness or burn-in result is shown. [November 27: PSU recovery and outstanding cabling](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795800468821559); [November 28, 9:30 a.m. PST handoff](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795887054657209).

**Rack 2621 PSU recovery has a narrower scope than Otter closure.** The November 27 handoff reports power-cable reseating cleared the PSU fault and ILOM checks showed the host healthy. This supersedes the prior hardware-fault status. It does not establish a CHSSW-214 code fix, operator-access restoration, accepted Otter procedure completion, or completed C&C repair validation. [November 27: PSU recovery and outstanding cabling](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795800468821559).

**Delivery impact.** Inventory recovery alone does not release the Vera cohort. Firmware/SPDM investigation and passing Bootstrap remain gates. E6 cabling/readiness is a separate gate. The reviewed evidence does not establish either December 3 delivery milestone complete. IDC handover contacts are confirmed, with the remaining-year coverage schedule maintained in Confluence rather than the Hub calendar. [November 26: IDC coverage reference](https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795749857101759).

**Reporting:** [Predev Created and Resolved WorkOrder Counts, version 5](https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22765868175) documents the Predev list/count method; see [[Knowledge Base/Executive Reporting and GoBig Metrics/Executive Reporting and GoBig Metrics|reporting details]].

### November 26, 2026: incremental update

Review date: November 26. Events are from November 24–26. Source-reported tests, releases and meeting plans were not independently repeated. The reporting-document version is identified separately.

**Current rack stages, as of November 26 at 9:27 a.m. PST.** E6 racks 2521, 2621 and 2627 completed bootstrap but remain MANAGEMENT_READY with no burn-in results. The handoff reports LVV validation at 2/16, 2/16 and 3/12. Corrected utility-switch configuration is deployed and CHS reports RoT links up, but successful readiness validation, NETWORK_READY and BURNINATOR start are still not confirmed under NMC-6770. Rack 2621's PSU work is separately blocked by a confirmed Otter issue and operator access renewal; no completed repair is shown.

**Vera data gap fixed, next gate remains.** RMCS-40275 affected ten Vera racks/180 compute trays ingested before SPDM persistence support reached GDY; existing records had not been backfilled. Dhiraj reports backfilling 4,680 factory identities across 1,260 component records with API/database checks, and Muze confirms visibility. Burninator then explicitly holds bootstrap pending the firmware signal, 0.8 versus 1.0.0 RC. The latest handoff reports 10 of 14 management-ready and zero bootstrap completions. This is preparation-stage evidence, not proof the December 3 ingestion schedule has been completed or replaced.

**Reporting moved from discussion to a working document.** Darsh created GoBig Delivery Reporting and CHSSW-947 for Otter creation/finish filters and a dedicated finish timestamp. Version 14 documents manual WorkOrder counts now and cron automation after API changes are delivered and validated. Its Created/Resolved definitions use current AI2CO team assignment, unlike earlier repair-level counting discussions. Other definitions and manager approval remain open; see the reporting article for precise field/metric boundaries.

**Tango testing has a deployed workaround, not final acceptance.** Arush reports PR 94 merged/deployed, renaming 11 mock tools across ten runbooks to avoid evidence-name collisions. Milos says the platform fix is merged for the next deployment. No platform rollout or successful simulated-timeout retest is shown. Missing PS BMC endpoint resolution, intermittent project access and TANGO-527 regional connectivity are still tracked. Hajar is seeking PHX dates for hold release/context-aware matching and completion details for TANGO-508; the quoted roughly 90% traffic figure is not a verified migration-complete metric.

**Delivery readiness is still layered.** Network Generic Link Repair order creation succeeded after an Inventory workaround on November 25, but final validation/closure is not shown. The November 24 stakeholder summary still targets Repair V2 GA for December 3 while raising validation/data/access gaps. Keep that GA target distinct from the GPU ingestion schedule on the same date. The standup also proposes cache preservation, pod/queue alarms and command-center TPM coverage, with no delivered end-to-end acceptance.

**Sources:** [November 26, 9:27 a.m. PST: E6, PSU and Vera handoff](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795714039278329>); [November 26: RoT links up; burn-in still pending](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795685982603029>); [November 25: SPDM inventory backfill verified by source team](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795647184536309>); [November 25: bootstrap held for firmware decision](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795653766514939>); [November 24: GoBig reporting page and CHSSW-947 created](<https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1795592420694679>); [GoBig Delivery Reporting, version 14, read November 26](<https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22766458861>); [November 25: PR 94 mock renaming workaround deployed](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795665489286549>); [November 26: platform verifier fix merged, next deployment pending](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795701655205239>); [November 26: PHX deployment and migration completion status requested](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795699331140969>); [November 25: intermittent Tango project-access failure](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795672830158129>); [November 26: TANGO-527 regional connectivity status requested](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795694943313909>); [November 25: Generic Link Repair order creation succeeds](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795652969985089>); [November 24 Repair V2 stakeholder review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh4AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 24 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh3AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 24, 2026: incremental update

Review date: November 24. Events are from November 21–24. Meeting summaries and source-reported deployments/tests are attributed evidence, not independently repeated validation.

**GPU schedule is now explicit.** Hajar's November 23 message schedules the first GPU rack ingestion batch to begin Thursday, December 3, 2026. This advances the earlier wording of bootstrap readiness to a current ingestion-start schedule; it remains a future schedule, not completed delivery.

**Use rack-specific stage evidence.** The portfolio email says E6 bootstrap is complete and burn-in in progress, and labels readiness milestones Done. The more specific November 24 handoff says all three tracked GDY1 E6 racks completed bootstrap but Network_Readiness remains IN_PROGRESS; compute-to-frontend validation still fails and BURNINATOR start is unconfirmed. NMC-6770 tracks that gate. CHS reports DAC corrections done; two fiber replacements on one rack remain with LVV and a missing NMC device record is under investigation. These facts do not support calling all E6 burn-in complete or every milestone accepted. The portfolio also contains a November/December date inconsistency; use Hajar's explicit December 3 message for the current GPU schedule.

**Lifecycle and repair paths progressed independently.** RMCS-40122's Ring1 rack was corrected from NETWORK to SERVER and advanced to INSTALLING/MANAGEMENT_READY, a fix for that rack rather than the full network-readiness problem. Two repairs initially blocked by FRMS SJC-to-Chicago Inventory connectivity reportedly progressed to waiting on Tango after connection recovery. ORCA's Otter access PR 266 is reported deployed in Production, with requester validation not yet recorded. Some IDC participants still report incomplete Repair V2 onboarding/access.

**NVSwitch readiness remains case-specific.** TANGO-813 has a successful routing retest after removal of the ZHE16 override. A separate PS-rack null-BMC inventory issue now blocks endpoint resolution. A mock verifier changed a simulated-timeout test into a live-success path, so that result does not validate timeout recovery. PR 79 addresses empty-target semantics in ROMA reboot requests but lacks verified release/acceptance.

**Operations and people.** Hajar designates `#gobig-ai2co-burninator-initial-handoff` for daily shifts/progress/issues; the existing ingestion-team channel remains for major updates and partner collaboration. This is the posted operating guidance, not a new organization-wide policy. Jialin's announcement names Mohamed Laharraf as MADC automation lead and separates commercial repair execution under Safaa Aithagga; exact project accountability still needs per-workstream assignment.

**Tooling and reporting.** The Asgard summary reports production pod-alarm tickets needing context, platform-specific pipeline-phase UI work, manufacturing poller enabled and a multi-node runbook in validation. Transcribed E6 feature/region names are unclear and are not adopted as verified specifications. The monolith now has separately released Beacon and Exec Services API components. Cache reset/data-quality findings remain relevant to leadership reporting; source labels of Done do not close those gaps.

**Sources:** [November 23 GPU ingestion schedule: December 3](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795461468796429>); [November 23 portfolio status excerpt received through email](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWApwyAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 24: three E6 racks still failing network readiness](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795516330123409>); [November 24 shift handoff: bootstrap complete, burn-in start unconfirmed](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795512929783009>); [November 23: RMCS-40122 rack classification corrected](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795485118411739>); [November 21: FRMS-Inventory connectivity recovered for two repairs](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795325800403399>); [November 23: Otter PR 266 reported deployed to Production](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795452410498849>); [November 22: IDC Repair V2 onboarding incomplete](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795420202454509>); [November 23: Tango device access/health-check retest succeeded](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795457334808589>); [November 24: PS rack null BMC address blocks endpoint resolution](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795522194128349>); [November 24: verifier confuses mock and real tool log names](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795514945806139>); [November 24: PR 79 accepts empty NVSwitch reboot target](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795508572196979>); [November 23 operational handoff channel guidance](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795460965930219>); [November 23 MADC repair and automation organization announcement](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWApwfAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 23 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwhxAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 23: Beacon and Exec Services API independent releases](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795478073679019>).

### November 21, 2026: incremental update

Review date: November 21. Events are from November 20–21. Meeting summaries are AI-generated; tests, releases and plans are attributed to their sources and were not independently repeated.

**E6 status supersedes the earlier not-started snapshot.** Hajar reports E6 racks already in ingestion at 10:27 a.m. PST on November 20, with Burninator handling bootstrapping and possible operator assistance later. Ritesh's message one minute later still says likely later that day. Preserve the terminology/stage mismatch rather than inventing a precise end-to-end start. Neither message proves completion, customer handover or fresh dashboard population. Jialin requested shadow coverage while another team was focused on ROMA L4 targets.

**VR date is a readiness target.** The forwarded GDY message from Yan Sun says VR batch 1 is scheduled to be ready for bootstrap by December 3. This is stronger than the AI summaries that inconsistently assign December 3 to E6 or GPU ingestion. It is not a guaranteed ingestion start or completion date. E6 front-end validation, ASIC-related prerequisites and GPU ramp timing remain distinct. Confirm dates with Ravi/Charles and the relevant owners. The wider GoBig construction newsletter also describes separate RFS milestones, not repair/ingestion completion.

**Service escalation direction progressed.** The Jira review describes Tango creating/monitoring NMC/Burninator tickets before Otter work-order creation and resuming after resolution. Darsh is to implement the GoBig runbook with timeout/fallback using existing tools. The example two-day wait is not a standard, and the fallback destination remains unconfirmed. Customer tools/runbooks move to GoBig-team ownership with Tango transition support; detailed boundaries still need agreement. Second Tango engagement from Otter remains separate planned work.

**Integration and test coverage still need checks.** Tango Production serves ZHE/SJC preproduction test labs; the TANGO-813 release remains unconfirmed. PR 78 proposes Generic Manual Triage for inconclusive CT assessments, revised to AI2CO for pre-handover and CPVTier1 for post-handover; merge/deployment is not shown. A flagged GPU-burn tool and its runbook were removed and released by Sreeram; replacement coverage and scan closure are unverified. CHSSW-929 now tracks ORCA GetWorkOrder access, not a completed external API rollout.

**Platform and reporting.** The Hub design invitation proposes separate ROMA, GoBig and HPC backend/data tenancies with DevOps Portal as the common frontend. Exact placement and DB transition remain under review. CP sync still needs sourced created/resolved Tango and Ticket Wizard counts for Roman's team; apparent metric improvements in the AI summary have no defined cohort or verified figures. The first ingestion signal does not close the reporting design or data-quality gaps.

**Sources:** [November 20, 10:27 a.m. PST: E6 ingestion started; Burninator bootstrapping](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795199250046309>); [November 20: first-day war-room staffing request](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795199306814509>); [November 20: Yan Sun gives December 3 VR batch-1 bootstrap-readiness target](<https://oracle.enterprise.slack.com/archives/C07D3PAMN91/p1795216595115549>); [November 20 ingestion workflow discussion: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwPAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20 GoBig CP sync: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hQxAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20 GoBig weekly program update](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hQ0AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20 NMC/Burninator Jira integration review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwSAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20: Tango Production connects to SJC preproduction test labs](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795214138184419>); [November 20: routing PR revised for pre/post-handover teams](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795210350952049>); [November 20: flagged tool and runbook removed and released](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795218830986899>); [November 20: CHSSW-929 tracks ORCA GetWorkOrder access](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795243000032409>); [November 20 Hub infrastructure design-review invitation](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hQtAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 20, 2026: incremental update

Review date: November 20. Events are from November 19–20; source times are retained where material. Meeting summaries are AI-generated and reported tests were not independently repeated.

**Latest ingestion fact.** At 5:59 a.m. PST on November 20, Himanshu said GoBig Production ingestion had not started, explaining the empty Production Hub view. This supersedes relying only on the earlier November 20 target. It does not establish a revised start date or that the target will be missed for the entire day. No newer E6/Ring-1 readiness date was found.

**Tango readiness is rack and environment specific.** TANGO-813 blocks switch-IP resolution for the ZHE17 PS rack through Montreal NMC; the QS rack works in the source report. Production deployment was described as likely on November 20, and SJC preproduction deployment was requested for testing. Completion is not confirmed. The earlier successful NVSwitch checks remain limited to their tested path.

**Human-work and validation gaps persist.** Tango selected a broken Otter demo procedure, and a fresh order then hit procedure/team and part-availability issues. No completed post-repair validation is shown. The stakeholder summary reports intermittent work-order closure failures, NMC 404 validation errors, pending RMA/onsite cross-region access and deferred Generic Link Repair post-handover testing. A mocked Otter success used to test downstream validation must not count as a live end-to-end pass.

**Escalation architecture needs a decision.** Mayank proposes Otter work orders and C&C next actions instead of Jira for long-term service-team tracking. The second Tango engagement remains planned. The November 20 discussion was scheduled but its outcome is not available. Cross-team stories do not establish delivery before ingestion.

**Training and multi-node work.** Hajar shared Himanshu's Ticket Wizard walkthrough. Mohamed is working on a multi-node agent runbook but needs Krishna's team to clarify the SOP, repair-order type and test error code/label. See [[Knowledge Base/Multi-node Repair Automation/Multi-node Repair Automation|Multi-node Repair Automation]] for the evidence-limited workstream note. The exact project acronym in the AI summary is unconfirmed.

**Reporting and platform limits.** An empty Production view is not a zero-repair or zero-failure metric. The ROMA dashboard is separately stale, and backend separation/normalization work remains in progress. These findings do not settle the previously reopened GoBig reporting design.

**Sources:** [November 20, 5:59 a.m. PST: Production ingestion had not started](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795183165118529>); [November 19: TANGO-813 PS-rack switch-IP blocker](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795105038395759>); [November 19 evening: likely next-day Production deployment](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795150780792159>); [November 19: SJC preproduction deployment requested](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795156330826149>); [November 19: broken demo procedure mapping identified](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795140429549239>); [November 19: part availability and procedure/team mismatch](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795145243310619>); [November 19 Repair V2 stakeholder review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwNAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 19: Otter/C&C next-action route proposed instead of Jira](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795110062283329>); [November 19: cross-team discussion scheduled for November 20](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795120069549519>); [November 19: Ticket Wizard training session shared](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795109231719239>); [November 19 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpfAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 19: ROMA 22.3 dashboard stale](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795098525247049>); [November 19 ROMA post-handover standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpdAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 19, 2026: incremental update

Events below are from November 18–19. Meeting summaries are AI-generated and source-reported tests were not independently repeated.

**Readiness remains milestone-specific.** The latest reviewed ingestion update still targets November 20 for AGA4 GPUs and gives no E6/Ring-1 start date. Subsequent Slack reports successful NVSwitch tool/runbook retests after GoBig configuration changes. This supersedes the earlier configuration blockage for those checks without proving full hardware/runbook readiness or ingestion completion.

**Escalation gap is now tracked.** Darsh created BESA-31329, TANGO-981 and CHSSW-884 for AI2CO-targeted escalations from any team to pass through Tango first. The planned path needs Engage Tango next-action support, Otter mapping and a second-assessment contract. It is not an implemented universal work-order rule. C&C/Otter tests also expose physical-access, status-detail and Close Run issues; Predev deliberately bypasses blocked-state checks and cannot prove Production enforcement.

**Reporting is being redesigned.** Ritesh's earlier Repair-data request set a November 20 report goal and longer-term events. His later cancellation says the design changed and will return to the whiteboard. The prior API-first plan therefore requires reconfirmation. The standup clarifies distinct repairs for created counts and AI-assisted population separately from AI-resolved outcomes. Work-order/cycle mapping and metric denominators remain unresolved. Hajar still reports manual weekly collection and discrepancies needing reconciliation.

**Shared platform dependencies.** GDY E6 gateway integration is reported complete in the standup, not independently validated. A backend split into Commercial/HPC and GoBig tenancies is planned. OpsHub-side LSE stop is reported complete, but Tango Production MCP deployment/testing remains a dependency. TANGO-978 fallback changes are merged, with deployment unconfirmed; TANGO-985 tracks service-team Jira handoff/follow-up while interim AI2CO routing remains in use.

**Tracking and handover.** Darsh is to keep a Tango requirements tracker and a separate GoBig tracker for non-Tango work, with statuses, owners and ETA review. Hajar is following up the manifest-generation process with Banu. Neither a final manifest contract nor the readiness of every dependency is established.

**Sources:** [November 18 Slack: AGA4 ingestion targets](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1794996327604319>); [November 18 Slack: GoBig credential configuration updated](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795026925959879>); [November 18 Slack: NVSwitch runbook retest verified](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795028899721639>); [November 18 Slack: three escalation stories created](<https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1795053522101979>); [November 18 escalation-flow review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpaAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 Slack: Predev blocked-state bypass differs from Production](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795051480522039>); [November 18 Slack: physical access, status detail and close-run defects](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795049770752389>); [November 18 earlier Repair reporting meeting request](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQR0y0AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 email: reporting design changed and meeting canceled](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQR0y7AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpXAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 project-tracker discussion: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpbAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 Slack: deployment pending and scope clarification](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795041254734169>); [November 19 Slack: service-team Jira follow-up tracked](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795084627238199>).

### November 18, 2026: incremental update

New source evidence from November 17–18. Reported tests and recovery are attributed to source authors; no project-system actions were performed in this review.

**Latest ingestion plan:** Hajar’s November 18 update moves AGA4 GPU ingestion two days to a November 20 target. E6/Ring-1 is not ready because of outstanding dependencies and has no confirmed date. This supersedes November 18 ingestion expectations. It is not an actual-start report or a revision of every site’s energization plan.

**NVSwitch readiness:** authoring refresh recovered after a service restart, but a missing NVOS configuration section still blocks live testing under TANGO-963; TANGO-962 tracks resilience. The NVSwitch AI summary identifies Pratikshya’s team as leading the work, with Darsh having transferred stories; it is not a complete RACI or acceptance definition.

**Data and operations:** E6 dashboard scope now includes compute and gateways, with a reported successful local test. Interim service investigation routes to AI2CO/Jira SD; automatic Jira monitoring and successful-Otter-to-Tango continuation remain gaps. Executive metrics are being designed API-first, with event streaming a later phase.

**Sources:** [November 18: AGA4 ingestion update](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1794996327604319>); [November 18: release-refresh recovery and TANGO-962](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794982702001639>); [November 18: NVOS credential-loading block / TANGO-963](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794988061436129>); [November 17 NVSwitch ownership discussion: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpSAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 17: E6 compute/gateway validation](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794958424757819>); [November 18: interim service-team routing instruction](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794996719190229>); [November 17 executive-metrics meeting: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpUAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 17, 2026: incremental update

New evidence from November 14–17. Slack statements and emailed portfolio content are distinguished from Zoom AI meeting summaries. Source-reported tests were not independently rerun.

**Latest reported portfolio plan:** a Confluence notification received November 16 defines GoBig readiness as Tango L2 automation, NVSwitch operations, Repair V2 integration and operator tooling for detection, diagnostics, recovery and escalation. It names Ritesh Kohad and Oleksii Korshenko in the project row.

| Site | Racks | Planned energization |
| --- | --- | --- |
| AGA4 | 28 | November 18, 2026 |
| Shackleford | 56 | November 20, 2026 |
| Fargo | 56 | November 23, 2026 |

This is a dated plan, not an actual-start report. It is the latest retrieved schedule and supersedes earlier plans for planning purposes. The November 16 AI standup summary also mentions November 18 ingestion/Ring 1, but energization, ingestion and release are distinct milestones.

**Coverage:** portfolio reports 15/20 bootstrap runbooks successfully tested (75%); NVSwitch testing remains ongoing and its readiness milestone is In Progress with a November 17 due date. Other milestones are labeled Done. Those labels are source-reported program status, not closure of every open integration defect.

**Remaining risks:** kill switch needs releases/testing; E6 tools and credential-loader separation remain open; service-team escalation lacks a confirmed GoBig continuation path; routing updates require appropriate procedures and team metadata. GDY data display is reported improved, while complete Production acceptance is not verified.

The leadership AI summary assigns Ritesh project/standup and CP-status coordination with Hajar’s support. This is meeting-summary evidence, not a complete approved RACI.

**Sources:** [November 16 portfolio update received through Confluence email](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQRxXIAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 16 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpLAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 16 leadership discussion: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpNAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 16: kill switch not ready](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794866290641709>); [November 16: NVSwitch credential-loader dependency](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794848020227349>); [November 16: service-team escalation gap](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794864232398759>); [November 16: NVSwitch routing instructions](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794887182772839>).

#### Overview context retained from the prior review

**Current plan, reviewed November 17:** the November 16 portfolio update lists Ritesh Kohad / Oleksii Korshenko and planned energization of AGA4 November 18, Shackleford November 20, and Fargo November 23. It reports 15/20 bootstrap runbooks tested and NVSwitch readiness In Progress. Hajar supports operational tracking; formal full-program RACI remains unverified. [November 16 portfolio update received through Confluence email](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQRxXIAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 14, 2026: incremental update

Hajar published a [Go Big Operational Readiness tracker](<https://confluence.oraclecorp.com/confluence/display/AI2/Go+Big+Operational+Readiness>) on November 13 covering runbooks, channels/escalation, staffing, roles, access, and training. The November 13 summary discusses readiness for the following Monday/Tuesday, consistent with a November 16-era target, but actual ingestion start and completion remain unverified. Preserve the earlier November 11/16 schedule discrepancy until an accountable owner closes it.

**Architecture progress:** GDY now uses three hall/platform export sources and isolated backend caches/UI metrics. Missing E6 compute Inventory links remain a data dependency. A deployment notice is not completed end-to-end acceptance.

**Repair dependencies:** TANGO-921 remains a schema/client alignment gap. CHSSW-165 has a reported predev fix and one successful new cancellation; older repairs still need reconciliation. Next Action cannot engage NMC, and automatic post-success Tango engagement remains unimplemented in the reviewed thread.

**Operator readiness:** the ingestion team is described as operating 24 hours across India, Morocco, USA and Mexico. Otter training and a GoBig/Ticket Wizard demo were shared. Training availability does not establish completed training or access.

**Operational model from a Zoom AI summary:** L1 rules attempt bounded remediation; L2 Tango assesses cases requiring runbooks; L3 Ticket Wizard supports manual investigation. Keep this model distinct from manufacturing L10/L11 test levels.

**Sources:** [November 13: operational readiness tracker](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1794581546682409>); [November 13: three export jobs and infrastructure](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794599776533829>); [November 12–13: missing E6 Inventory links](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794543738343739>); [November 13: FRMS reproduction and contract diagnosis](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794599676735399>); [November 13–14: CHSSW-165 cancellation thread](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794559020295089>); [November 13: Next Action cannot engage NMC](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794633155357959>); [November 13: Otter training and overview guide](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1794597524626569>); [Forwarded Zoom AI summary: GoBig readiness discussion, November 10](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAK6VuMAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 12, 2026: initial research snapshot

Initial findings, risks, open questions and source links. Newer entries supersede older status where they differ; stable project explanations have moved to the overview above.

#### Schedule evidence and discrepancy

The November 9 announcement planned AGA4 ingestion on November 11 with 28 Vera Rubin racks, Shackleford energization November 12 with 56 racks, and Fargo November 23 with 56 racks. A November 12 Tango thread instead states ingestion starts November 16. These may describe different scopes or a revised schedule, but neither explanation is verified. Record the discrepancy and obtain one owner-confirmed schedule before using a single date in leadership reporting.

#### Readiness risks

- E6 connectivity and environment prerequisites remained unresolved in the reviewed November 12 discussion.
- A November 12 preproduction Tango/C&C/Otter handoff failed after successful Tango execution.
- Successful Otter completion cannot automatically return to Tango using the unimplemented Engage Tango option.
- GDY export and dashboard integration had newly assigned work on November 12; completion was not verified.
- Ticket Wizard migration progressed, but earlier missing test coverage requires explicit closure.
- Timeline publication and API readback can diverge due to consumer failures.

#### Recommended delivery control

Use a readiness matrix per site, hardware type, environment, and delivery phase. Require links to actual end-to-end evidence and an accountable owner for each open dependency. Track deployment, test completion, and production validation separately. Oleksii Korshenko authored the delivery-team launch plan; technical contacts are listed in the individual project articles.

#### Evidence

- [November 9: GoBig delivery launch plan](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1794257299729909>)
- [November 12: E6 connectivity and delivery dependencies](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794477679930229>)
- [November 12: failed Tango → C&C → Otter handoff](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794509255789039>)
- [November 6–10: procedure continuation and Tango reassessment](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1793988204034739>)
- [November 12: GDY dashboard work and ownership](<https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1794473033469599>)
- [November 10: GoBig UI migration and missing test coverage](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794332105514739>)
- [October 23: timeline consumer incident and partial recovery](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1792741459367289>)

---

Facts are attributed to source discussions and labeled meeting-summary evidence. Inferences and recommendations are labeled. Reported tests are tests described by source authors; no project systems or deployments were tested in this review. Follow the checkpoint in the index for updates.
