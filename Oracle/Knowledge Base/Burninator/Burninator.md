---
title: "Burninator"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-12-03"
source_review_date: "2026-12-03"
research_checkpoint: "KB-2026-12-03-01"
source_html: "07-burninator.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Burninator: delivery testing and validation integration

> [!info] Source coverage
> Working knowledge base | Source review: December 3, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

## Project overview

Purpose, features and people, followed by architecture and delivery context. Based on evidence reviewed through December 3, 2026. Feature descriptions do not imply Production readiness.

### Evidence-limited integration overview

Burninator appears in GoBig testing and validation discussions. The reviewed sources identify a test-bundle repository and orchestration-service repository. They also identify a Burninator post-validation request in FRMS event history. Full specifications, internal architecture, and ownership were not accessible.

### Features and scope

- Delivery test and post-repair validation integration identified in operational discussions.
- Separate test-bundle and orchestration-service repository references.
- E6 device/connectivity coordination with Tango and infrastructure teams.
- Complete service architecture and supported phase coverage remain unverified.

### People and responsibilities

These are people identified in the reviewed sources. Contributor or contact status does not establish formal ownership. Unconfirmed owners remain marked.

| Person or team | Role supported by the evidence |
| --- | --- |
| Burninator service team | Referenced for E6 device details and complex test issues; accountable service owner is not established. |
| Darsh Parikh; Hajar Belmehdi; Mohamed El Fadili | AI2CO runbook coordination, tracking and testing contacts in the source discussions; not established as Burninator service owners. |

### Known interfaces

Onboarding identifies [burninator-test-bundle](<https://bitbucket.oci.oraclecorp.com/projects/RMC/repos/burninator-test-bundle/browse>) and [burninator-orchestration-svc](<https://bitbucket.oci.oraclecorp.com/projects/RMC/repos/burninator-orchestration-svc/browse>); repository contents remain unreviewed. The November 20 operations update reports Burninator performing E6 bootstrap. A separate Tango-runbook review describes Jira-based Burninator investigation before Otter work-order creation, with queue availability, wait limits and fallback still requiring validation.

### ROMA and GoBig role

**Inference:** the split between a test bundle and orchestration service suggests tests executed under an orchestrated delivery workflow. For GoBig, end-to-end readiness depends on connectivity, test results, repair automation, and post-validation. The sources do not establish which ROMA flows use the same implementation.

[[#Changes, newest first|See dated changes and their source links below.]]

### Operator evidence boundary

The November 19 walkthrough associates pre-handover Ticket Wizard grouping with Burninator test-case names. Test identity and diagnostic evidence therefore matter to operator investigation in that described flow. Exact transport and payload contracts were not reviewed.

### Current project context

**Reviewed December 3, 2026:** Yan reports burn-in completed for E6 2521/2621; 2627 needs physical and validation recovery. A later 2621 compute5 timeout still requires investigation. SCU owns Vera ERoT upgrades; Burninator owns sequencing and the separate Redfish fix.

[[#December 3, 2026: incremental update|Read the latest changes and sources below.]]

## Changes, newest first

Dates below are knowledge-base review dates. Event dates remain in the text and source links. Future updates belong above the prior entry.

### December 3, 2026: incremental update

Review date: December 3. New source events: November 30–December 3. Earlier events are labeled. Meeting summaries can misname services or compress state transitions; source-reported tests were not repeated here.

**E6 progressed beyond the earlier network gate for two racks.** NMC's John reports all attestations succeeded for 2521 and 2621. Yan reports Bootstrap and burn-in completed on both on December 2, with compute handover readiness still pending at that point. The December 3 handoff later reports them moved to rack handoff. These dated reports supersede the older claim that all three racks await burn-in, but do not prove final delivery acceptance. [December 2: NMC attestation results](https://oracle.enterprise.slack.com/archives/C0C5H94G725/p1796260609650269); [December 2, 6:40 p.m. PST: Yan confirms burn-in completion](https://oracle.enterprise.slack.com/archives/C0C5H94G725/p1796265633784439); [December 3 handoff](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796290448810349).

**2627 still has separate hardware and validation issues.** Defective LC cables on compute2/compute6 were replaced. CHS then isolated compute6's remaining physical fault to its PCIe3 card and requested the replacement process. CHS says compute2 should be clear, but the latest operator LVV view still reports one cabling and two optics findings on compute2, one cabling finding on compute6, and two optics findings each on compute1/3/4/5; compute7–9 pass. NHI's Ring1 optics-validation investigation means those findings must not all be labeled physical faults. Reconcile the operator view with CHS and NHI before clearing the rack. [December 2: CHS PCIe3 diagnosis](https://oracle.enterprise.slack.com/archives/C0C5H94G725/p1796282732302659); [December 2: latest detailed LVV discrepancy](https://oracle.enterprise.slack.com/archives/C0C5H94G725/p1796284094307149).

**LLDP and pickup boundaries.** Earlier updates identify E5 LLDP configuration on E6 and a proposed image mapping port 1 to np0. NHI says extending compute serial lookup needs Inventory/NMC/NHI validation. The reviewed evidence does not prove that image or lookup change is complete on every rack. The handoff's operating guidance is to allow 20–30 minutes after remediation, then route a missing attestation to NMC and an existing attestation with no workflow pickup to Burninator. This is source-team guidance, not a measured service guarantee. [December 1: LLDP mapping investigation](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796175076927619); [December 2: image and serial-lookup dependencies](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796204121092389); [December 3: pickup guidance](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796290448810349).

**Later exception prevents a blanket green status.** A December 3 report for rack 2621 compute5 in BOOTSTRAP_BURNIN says Tango accepted assessment at 00:12:28 UTC, but C&C moved the repair to NEEDS_ATTENTION at 06:12:27 UTC without visible completion; Otter has no active work order. This is a later device-level exception requiring recovery and a new Burninator job ID. Its relationship to the earlier rack-level burn-in report is not reconciled. [December 3: new compute5 assessment timeout](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796308414440939).

**Vera signature recovery now has named responsibilities.** Muze relays OHD's diagnosis of a known ERoT version 1287 issue and recommendation to upgrade to 1333 or newer. Muze confirms SCU owns firmware upgrades, including ERoT; Burninator is changing firmware/SPDM-attestation sequencing. The December 2 handoff says no further HoPS follow-up is currently needed because OHD is the correct coordination path. The December 3 handoff still reports 14 racks blocked. This is a source-reported diagnosis and work plan, not proof that the fleet was upgraded or passed attestation. [November 30: OHD firmware diagnosis relayed by Muze](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796077803638449); [December 1: SCU ownership and sequencing](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796148126914539); [December 2: coordination route](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796204121092389); [December 3: still blocked](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796290448810349).

**PR 918 remains a separate acquisition fix.** The Redfish 404 issue was linked to powered-off hosts. Burninator plans deployment after signature verification is resolved, followed by Bootstrap rerun. The latest reviewed handoff still says PR 918 is open. Do not use a successful build, firmware recommendation or an automatically closed support ticket as passing Bootstrap evidence. [December 2: separate PR 918 deployment gate](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796262240488359).

**Engage Tango: agreed approach, implementation still pending.** The December 2 notes say existing contracts stay unchanged: Otter passes a summary and optional Object Storage location to C&C for reassessment. Tango/Penguin hydration should use current context and job history. CHS selects AI2CO in the procedure, while the internal engagement returns to Tango. Direct AI2CO work orders suggested by Tango must stay distinct from an engagement initiated from a non-AI2CO order, so the route does not loop indefinitely. Abdullah must rebase/merge/deploy the C&C PR and verify Object Storage propagation; Nikunj owns Otter trigger/loop handling tracked as ticket 884 in the notes, and Vitaliy owns hydration work. The ticket prefix is not explicit in these notes. No coordinated deployed acceptance is shown. [December 2 Engage Tango meeting notes, emailed by a participant](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHeyAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Validation is still the proof of repair.** The walkthrough uses a link fault with a GNMI dependency: Tango/CHS actions may fix the dependency while the original test still fails. C&C then repeats triage using the same repair ID with a new version and may create another work order. Burninator must rerun the original test and report through lifecycle APIs before a passing outcome is established. The AI notes use state names loosely; they do not define a new authoritative transition table or Kafka schema. Free-text CHS summaries also remain an input-quality limit. [December 2 Engage Tango meeting notes, emailed by a participant](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHeyAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 2 GoBig functionality walkthrough: project portions of Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHewAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 30, 2026: incremental update

Review date: November 30. New operational discussions: November 28–30; the failed completion event is dated November 27. Older thread evidence is labeled as a reread. Source-reported checks were not independently repeated.

**Vera SPDM now has a more specific diagnosis.** Muze reports that the 15 Redfish HTTP 404 component responses occur while the host is powered off and disappear when it is powered on. This updates the earlier unresolved missing-identity observation for the investigated case; it is separate from the already reported Inventory backfills. The test-bundle fix is PR 918. The November 29 handoff reports its build passing, but approvals, merge and deployment remain pending in the reviewed evidence. [November 28: Burninator separates host-power 404s from signature failure](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795897753153969); [November 29: PR 918 build passes, approval/deployment pending](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796001300306439).

**Signature verification is still blocking.** ERoT_BMC_0 signature verification remains a separate failure. Burninator uses the HoPS-developed redfish-cli tool to attest component identity; Touchstone collects factory identities and uses the same tool. Muze is seeking HoPS/Touchstone help. BMP-1095555 is the HoPS support request, and its automatic closure is not evidence of a fix. The reread HoPS thread has requests to Vidul Verma, Luxing Shen and Ilham Obili, without an accepted investigation owner, fix or ETA. Do not attribute the fault to a confirmed firmware defect. [November 28: redfish-cli and factory-attestation dependencies](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795925809754419); [HoPS investigation request, reread November 30](https://oracle.enterprise.slack.com/archives/C7GH95CGN/p1795913354721539); [November 30: BMP auto-closure did not resolve signature failure](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796032187629829).

**Tracking and units.** RMCS-40415 now tracks both SPDM categories; Darsh asked that RMCS-40397 be closed as a duplicate, but closure was not independently verified. A November 28 snapshot reports 252 repair orders across 14 racks: 250 IN_PROGRESS with SPDM failures, one NEEDS_ATTENTION after Tango assessment handling, and one IN_PROGRESS with OLOM connectivity failure before SPDM ran. These are repair-order counts, not a reconciliation of the earlier 179+ tray count or successful Bootstrap completions. [November 28: consolidate SPDM tracking under RMCS-40415](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795910427505709); [November 28: 252-repair snapshot across 14 Vera racks](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795894397816139).

**E6 physical work progressed, readiness did not close.** CHS reports that the 19 missing optics were provided to LVV. All four previously missing runs on 2627 now show LLDP neighbors, and a November 29 handoff reports switch checks passing. Later CHS checks still show some MTOR12 links down, and one faulty DAC remains on rack 2521, FTOR1 Ethernet20/1 to compute9 enp33s0f0, with no onsite spare reported. Do not interpret the earlier missing-run correction as every physical link passing. [E6 coordination thread, reread November 30](https://oracle.enterprise.slack.com/archives/C0C5H94G725/p1795547788659529).

**Compute validation and ownership remain open.** CHS reports ubuntu hostnames on computes, with ens340np1 instead of expected enp33s0f0 on 2521/2621. CHS suspects image/firmware provisioning; this is not an established root cause. Rohith says Burninator does not modify hostnames or NIC names and does not identify the correct owning team. NMC's Prakhar reports rack 2627 Network_Readiness IN_PROGRESS with 3/12 devices validated and asks NHI to identify exact host-interface rule failures. This narrows the remaining issue beyond cabling while leaving the provisioning/model/validation split unresolved. NETWORK_READY and BURNINATOR start for all three racks are still unconfirmed. [E6 coordination thread, reread November 30](https://oracle.enterprise.slack.com/archives/C0C5H94G725/p1795547788659529); [November 30, 1:35 a.m. PST handoff](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796031342823929).

### November 28, 2026: incremental update

Review date: November 28. Operational events: November 26–28. Reporting guide: November 25, version 5. Source-reported checks were not independently repeated.

**Vera moved past the firmware hold into failing Bootstrap tests.** Deepak reports 1.0.0 RC firmware validation complete late November 26 and tells the team to clear the Bootstrap block. Arindam reports clearing failed workflow attestations on November 27. This supersedes the earlier waiting-for-signal status, but does not prove the firmware installed on every tray or Bootstrap passed. [November 26: firmware validation signal](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795764351674209); [November 27: failed Bootstrap attestations cleared](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795775698786899).

**Two data/test boundaries must stay separate.** Four additional racks, outside the earlier ten-rack backfill, failed job preparation because Inventory had no SPDM identities. Dhiraj reports all 72 trays now have 26 identities each, verified through Production Inventory API and database, under RMCS-40357. Iris later reports clearing four-rack attestations. Source verification of Inventory is not a successful Burninator rerun. [November 27: four-rack Inventory backfill](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795808463826549).

**Current SPDM failure.** The latest handoff reports 179+ affected trays across 14 racks under RMCS-40397; an earlier handoff says 179 across ten. Treat the latest figure as source-reported scope requiring reconciliation. Rohith's sampled investigation, drafted with Codex assistance, reports 26 expected Inventory identities versus 11 advertised by OLOM, with 15 CPU/GPU/BlueField/CX identities missing and sampled HTTP 404 responses. A separate ERoT measurement signature failed despite matching nonce, identity and certificate-chain checks. Firmware versus verifier compatibility is not isolated. The source's possible known firmware defect is a hypothesis, not an accepted root cause. Muze/Jaya are asked to engage firmware/SPDM owners; accountable owner, correction and ETA remain unconfirmed. [November 27: source-reported SPDM investigation](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795851519701719); [November 28, 9:30 a.m. PST handoff](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795887054657209).

**E6 remains blocked at network readiness.** Racks 2521, 2621 and 2627 still await NETWORK_READY and BURNINATOR. The November 27 handoff reports eight reseated DAC connections with issues persisting and four inter-rack connections still missing. The November 28 handoff says direct Ring1 compute-to-MTOR connections are intentional and match DCMS; updated cutsheets are under IDNA-10312. CHS/LVV must confirm cabling/optics remediation, then NMC must confirm readiness and burn-in start. No passing readiness or burn-in result is shown. [November 27: PSU recovery and outstanding cabling](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795800468821559); [November 28, 9:30 a.m. PST handoff](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795887054657209).

### November 26, 2026: incremental update

Review date: November 26. Events are from November 24–26. Source-reported tests, releases and meeting plans were not independently repeated. The reporting-document version is identified separately.

**E6 still waits at the burn-in boundary.** The November 26 handoff reports the three tracked E6 racks bootstrap-complete and MANAGEMENT_READY, with no burn-in results. Utility-switch corrections are deployed and CHS says RoT links are up, but successful readiness validation and BURNINATOR start remain unconfirmed under NMC-6770. A separate PSU/Otter blocker still affects rack 2621.

**Vera bootstrap has sequential gates.** Missing SPDM identities blocked ten racks because they were ingested before persistence support, and existing records were not automatically backfilled. Dhiraj reports a verified identity backfill and Muze confirms visibility. Burninator then holds bootstrap pending the firmware provisioning decision, 0.8 versus 1.0.0 RC. No new AI2CO action was requested by Muze at that point; Hajar is still asking who supplies the signal and its ETA.

**Latest cohort evidence.** The handoff reports 10 of 14 Vera racks management-ready with zero bootstrap completions. This is not an exception authorizing firmware changes or proof that scheduled GPU ingestion is completed. Exact signal ownership and the accepted firmware decision remain open.

**Sources:** [November 26, 9:27 a.m. PST: E6, PSU and Vera handoff](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795714039278329>); [November 26: RoT links up; burn-in still pending](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795685982603029>); [November 25: SPDM inventory backfill verified by source team](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795647184536309>); [November 25: bootstrap held for firmware decision](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795653766514939>).

### November 24, 2026: incremental update

Review date: November 24. Events are from November 21–24. Meeting summaries and source-reported deployments/tests are attributed evidence, not independently repeated validation.

**Bootstrap is complete for the tracked set; burn-in start is not confirmed.** The latest November 24 handoff reports three GDY1 E6 racks through bootstrap but Network_Readiness still IN_PROGRESS, with compute-to-frontend validation failing. NMC-6770 tracks advancement to NETWORK_READY to trigger BURNINATOR. CHS reports DAC corrections complete, LVV still owns two fiber replacements, and NMC is investigating readiness and a missing device record. No successful burn-in start for the three is shown.

**Separate lifecycle classification defect.** A Ring1 model was incorrectly NETWORK although its L1 layout intended SERVER. Dhiraj reports correcting the stored model to SERVER and seeing INSTALLING/MANAGEMENT_READY. That is a case-specific RMCS-40122 recovery, not proof all future naming/classification contracts are fixed or network readiness passed.

**Resolve source granularity.** The portfolio excerpt says E6 burn-in in progress, while the detailed handoff describes these three waiting. Keep broad program status separate from named rack acceptance. Hajar's current GPU batch ingestion date is December 3. Daily operational handoffs belong in the dedicated Burninator/AI2CO handoff channel; major project updates remain in the original ingestion channel.

**Sources:** [November 24 shift handoff: bootstrap complete, burn-in start unconfirmed](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795512929783009>); [November 24: three E6 racks still failing network readiness](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795516330123409>); [November 21: DCMS/L1 classification mismatch analysis](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795278840788239>); [November 23: RMCS-40122 rack classification corrected](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795485118411739>); [November 23 portfolio status excerpt received through email](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWApwyAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 23 GPU ingestion schedule: December 3](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795461468796429>); [November 23 operational handoff channel guidance](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795460965930219>).

### November 21, 2026: incremental update

Review date: November 21. Events are from November 20–21. Meeting summaries are AI-generated; tests, releases and plans are attributed to their sources and were not independently repeated.

**E6 delivery role is now observed in operations.** Hajar reports E6 racks in ingestion and Burninator handling bootstrapping on November 20 at 10:27 a.m. PST. Assistance from the operations team may be needed. This is source-reported activity, not proof of complete bootstrap, burn-in, customer handover or coverage for VR GPUs.

**Investigation handoff.** The Jira review describes existing Tango ticket-creation/monitoring capability for Burninator service issues, holding the assessment before Otter work-order creation and resuming after service-ticket resolution. Brian reportedly identifies a Manual Triage assignment option, so availability/routing should be verified rather than declaring no Burninator team route exists. Darsh still needs the GoBig runbook, bounded wait and fallback; two days is only an example.

**Milestone boundaries.** Energization is an input to bootstrap/burn-in readiness in the workflow discussion, not automatic completion. Yan Sun's December 3 VR batch-1 bootstrap-readiness target is separate from the E6 activity. Exact Burninator APIs, supported node types and full validation remain unreviewed.

**Sources:** [November 20, 10:27 a.m. PST: E6 ingestion started; Burninator bootstrapping](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795199250046309>); [November 20 NMC/Burninator Jira integration review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwSAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20 ingestion workflow discussion: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwPAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20: Yan Sun gives December 3 VR batch-1 bootstrap-readiness target](<https://oracle.enterprise.slack.com/archives/C07D3PAMN91/p1795216595115549>).

### November 20, 2026: incremental update

Review date: November 20. Events are from November 19–20; source times are retained where material. Meeting summaries are AI-generated and reported tests were not independently repeated.

**Operator-facing integration clarified.** The November 19 Ticket Wizard walkthrough says pre-handover tickets are grouped by test-case name and use Burninator tests. Operators can apply bulk prechecks/actions. This supports preserving test identity and evidence into the operator workflow; the exact API, payload and all supported repair categories remain unverified.

**Readiness boundary.** The walkthrough is an AI summary, not a Burninator specification or a completed GoBig end-to-end test. The November 20 Hub discussion reports GoBig Production ingestion had not started as of 5:59 a.m. PST. Do not infer Production test traffic from portal availability.

**Sources:** [November 19 Tango migration and Ticket Wizard walkthrough: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpgAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20, 5:59 a.m. PST: Production ingestion had not started](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795183165118529>).

### November 18, 2026: incremental update

New source evidence from November 17–18. Reported tests and recovery are attributed to source authors; no project-system actions were performed in this review.

**Confirmed scope from the source discussion:** Darsh reports Burninator confirmed both E6 compute and gateway racks participate in Bootstrap and burn-in. Dashboard/export work now includes both under E6, replacing the earlier gateway exclusion.

**Interim support path:** for service-team investigations, Darsh now directs AI2CO routing with a timeline instruction to create a Jira SD ticket for the relevant service team. Automated Jira monitoring and return-to-Tango are still requested integration work.

**Sources:** [November 17: Burninator gateway-scope confirmation](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794949323529189>); [November 17: E6 compute/gateway validation](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794958424757819>); [November 18: interim service-team routing instruction](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794996719190229>).

### November 17, 2026: incremental update

New evidence from November 14–17. Slack statements and emailed portfolio content are distinguished from Zoom AI meeting summaries. Source-reported tests were not independently rerun.

**New escalation gap:** Taranjeet asks how GoBig should engage service teams such as Burninator or NMC and then resume assessment. The question contrasts ROMA’s Jira-monitoring path with the missing GoBig equivalent. Routing through AI2CO to manually track a Jira and request reassessment is a proposal, not an agreed final design.

Darsh still requests an ETA for E6 connectivity/ILOM tooling under TANGO-527 and points Tango to device-detail contacts. No reviewed source establishes completed connectivity or a new Burninator service owner.

**Sources:** [November 16: service-team escalation gap](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794864232398759>); [November 16: E6 connectivity follow-up](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794865585822479>).

#### Overview context retained from the prior review

**Integration question, reviewed November 17:** GoBig’s service-team investigation and return-to-Tango path remains unconfirmed. A manual AI2CO/Jira path was proposed, not approved as the final workflow. [November 16: service-team escalation gap](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794864232398759>).

### November 14, 2026: incremental update

Recovered meeting summaries add context, but no complete Burninator service specification. The November 10 onboarding summary places test failure handling in a three-tier model: L1 rules, L2 Tango, L3 Ticket Wizard. Complex unresolved cases may involve the Burninator team. Do not assume every old OTS-based flow describes GoBig Repair V2.

The November 11 summary reports ambiguity over completion/validation status of burn-in and pre-handover revalidation runbooks. The November 13 summary says runbook coverage remains the priority, with broader escalation improvements deferred. These statements do not prove all tests or integrations are ready.

E6 connectivity still requires coordination with the Burninator and infrastructure teams. No reviewed update establishes TANGO-527 completion. Request phase-specific test evidence and exact request/result contracts.

**Sources:** [Forwarded Zoom AI summary: GoBig readiness discussion, November 10](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAK6VuMAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [Zoom AI summary received November 13: Asgard standup](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAK6VuQAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 12, 2026: initial research snapshot

Initial findings, risks, open questions and source links. Newer entries supersede older status where they differ; stable project explanations have moved to the overview above.

#### Open specification and management questions

- Which service owns phase progression and consumes test results?
- What test and failure schemas does Tango receive, and where are complete logs retained?
- What are the contracts for repair intake and post-repair validation?
- Who owns E6 access prerequisites and the lab environment?
- Which test cases are implemented, exercised in preproduction, and validated in production?

**Recommendation:** obtain the orchestration design and one trace from failed test through repair creation, Tango/Otter handling, and successful post-validation. Do not use this overview as an implementation specification.

#### Evidence

- [November 9: Burninator repositories shared for onboarding](<https://oracle.enterprise.slack.com/archives/C0CG4MD7Z7G/p1794255097794099>)
- [November 12: E6 connectivity and delivery dependencies](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794477679930229>)
- [October 23: timeline consumer incident and partial recovery](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1792741459367289>)
- [October 12: GoBig tool and runbook tracking](<https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1791795769558239>)

---

Facts are attributed to source discussions and labeled meeting-summary evidence. Inferences and recommendations are labeled. Reported tests are tests described by source authors; no project systems or deployments were tested in this review. Follow the checkpoint in the index for updates.
