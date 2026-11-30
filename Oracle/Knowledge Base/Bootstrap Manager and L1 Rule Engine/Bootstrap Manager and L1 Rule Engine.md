---
title: "Bootstrap Manager and L1 Rule Engine"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-11-30"
source_review_date: "2026-11-30"
research_checkpoint: "KB-2026-11-30-01"
source_html: "12-bootstrap-l1.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Bootstrap Manager and L1 rule engine

> [!info] Source coverage
> Working knowledge base | Source review: November 30, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

## Project overview

Purpose, features and people, followed by architecture and delivery context. Based on evidence reviewed through November 30, 2026. Feature descriptions do not imply Production readiness.

### Purpose

A November 10 GoBig onboarding Zoom AI summary describes the Bootstrap Manager failure-handling flow and L1 rule engine. This article is a summary-based integration overview, not a verified current service design.

### Features and scope

- Per-test rule-based first-line remediation.
- Reported actions include reboot, power cycle, repair script and test rerun; this description does not authorize those actions.
- Escalation from L1 rules to L2 Tango and L3 Ticket Wizard.
- Exact trigger contracts, retry limits, authorization and current V2 implementation remain unverified.

### People and responsibilities

These are people identified in the reviewed sources. Contributor or contact status does not establish formal ownership. Unconfirmed owners remain marked.

| Person or team | Role supported by the evidence |
| --- | --- |
| Darsh Parikh | Explained the operational model during onboarding; this does not establish service ownership. |
| Bootstrap Manager / L1 service owner | Not established by the reviewed evidence. |

### Operational flow

The summary describes per-test enabled actions: reboot, power cycle, repair script, and test rerun. When L1 resolves an issue, a ticket may be avoided. Unresolved cases progress to L2 Tango runbooks, then L3 Ticket Wizard for operator investigation. Historical manual handling created repair orders and OTS tickets. Do not assume the historical OTS sequence is the exact GoBig V2 implementation.

### Test evidence and action selection

The November 18 walkthrough places rules and log bundles at test level, before OTS ticket creation. Configuration and eligibility/time checks select whether to rerun, reboot, deep power cycle or create a ticket. Example thresholds are not verified global limits. Evidence passed to the next stage should retain the failed test, diagnostics and attempted actions; the exact transport contract is not available.

### Architecture and boundaries

Test identity and failure context select configured rules/actions. Automation outcomes determine whether additional repair handling is needed. Exact trigger formats, retry budgets, idempotency, authorization, and ownership were not available. The meeting summary mentions graph-based models/LangChain in the Tango discussion; this does not verify the current framework or runtime version.

### ROMA and GoBig role

L1 handles bounded recurring failures before more costly triage. Tango adds runbook-based assessment. Ticket Wizard supports cases needing an operator. Actual allowable actions vary by context; this page is not authorization to power cycle equipment.

[[#Changes, newest first|See dated changes and their source links below.]]

### Current project context

**Reviewed November 30, 2026:** The investigated Vera acquisition error depends on host power state; signature verification remains a separate Bootstrap blocker. Work-order Ready status is not Bootstrap readiness. E6 compute-interface validation remains unresolved despite physical work.

[[#November 30, 2026: incremental update|Read the latest changes and sources below.]]

## Changes, newest first

Dates below are knowledge-base review dates. Event dates remain in the text and source links. Future updates belong above the prior entry.

### November 30, 2026: incremental update

Review date: November 30. New operational discussions: November 28–30; the failed completion event is dated November 27. Older thread evidence is labeled as a reread. Source-reported checks were not independently repeated.

**Vera SPDM now has a more specific diagnosis.** Muze reports that the 15 Redfish HTTP 404 component responses occur while the host is powered off and disappear when it is powered on. This updates the earlier unresolved missing-identity observation for the investigated case; it is separate from the already reported Inventory backfills. The test-bundle fix is PR 918. The November 29 handoff reports its build passing, but approvals, merge and deployment remain pending in the reviewed evidence. [November 28: Burninator separates host-power 404s from signature failure](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795897753153969); [November 29: PR 918 build passes, approval/deployment pending](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796001300306439).

**Signature verification is still blocking.** ERoT_BMC_0 signature verification remains a separate failure. Burninator uses the HoPS-developed redfish-cli tool to attest component identity; Touchstone collects factory identities and uses the same tool. Muze is seeking HoPS/Touchstone help. BMP-1095555 is the HoPS support request, and its automatic closure is not evidence of a fix. The reread HoPS thread has requests to Vidul Verma, Luxing Shen and Ilham Obili, without an accepted investigation owner, fix or ETA. Do not attribute the fault to a confirmed firmware defect. [November 28: redfish-cli and factory-attestation dependencies](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795925809754419); [HoPS investigation request, reread November 30](https://oracle.enterprise.slack.com/archives/C7GH95CGN/p1795913354721539); [November 30: BMP auto-closure did not resolve signature failure](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796032187629829).

**Tracking and units.** RMCS-40415 now tracks both SPDM categories; Darsh asked that RMCS-40397 be closed as a duplicate, but closure was not independently verified. A November 28 snapshot reports 252 repair orders across 14 racks: 250 IN_PROGRESS with SPDM failures, one NEEDS_ATTENTION after Tango assessment handling, and one IN_PROGRESS with OLOM connectivity failure before SPDM ran. These are repair-order counts, not a reconciliation of the earlier 179+ tray count or successful Bootstrap completions. [November 28: consolidate SPDM tracking under RMCS-40415](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795910427505709); [November 28: 252-repair snapshot across 14 Vera racks](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795894397816139).

**Integration interpretation (inference).** Expected identities in Inventory, host power state, Redfish acquisition and cryptographic validation are separate checks. Fixing test preparation or acquisition does not prove attestation success. Otter Ready is a task state, not an input proving Bootstrap can complete. No new global L1 rule or threshold is established. [November 29: Ready is Otter task status](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795984829009689).

**E6 physical work progressed, readiness did not close.** CHS reports that the 19 missing optics were provided to LVV. All four previously missing runs on 2627 now show LLDP neighbors, and a November 29 handoff reports switch checks passing. Later CHS checks still show some MTOR12 links down, and one faulty DAC remains on rack 2521, FTOR1 Ethernet20/1 to compute9 enp33s0f0, with no onsite spare reported. Do not interpret the earlier missing-run correction as every physical link passing. [E6 coordination thread, reread November 30](https://oracle.enterprise.slack.com/archives/C0C5H94G725/p1795547788659529).

**Compute validation and ownership remain open.** CHS reports ubuntu hostnames on computes, with ens340np1 instead of expected enp33s0f0 on 2521/2621. CHS suspects image/firmware provisioning; this is not an established root cause. Rohith says Burninator does not modify hostnames or NIC names and does not identify the correct owning team. NMC's Prakhar reports rack 2627 Network_Readiness IN_PROGRESS with 3/12 devices validated and asks NHI to identify exact host-interface rule failures. This narrows the remaining issue beyond cabling while leaving the provisioning/model/validation split unresolved. NETWORK_READY and BURNINATOR start for all three racks are still unconfirmed. [E6 coordination thread, reread November 30](https://oracle.enterprise.slack.com/archives/C0C5H94G725/p1795547788659529); [November 30, 1:35 a.m. PST handoff](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796031342823929).

### November 28, 2026: incremental update

Review date: November 28. Operational events: November 26–28. Reporting guide: November 25, version 5. Source-reported checks were not independently repeated.

**Vera moved past the firmware hold into failing Bootstrap tests.** Deepak reports 1.0.0 RC firmware validation complete late November 26 and tells the team to clear the Bootstrap block. Arindam reports clearing failed workflow attestations on November 27. This supersedes the earlier waiting-for-signal status, but does not prove the firmware installed on every tray or Bootstrap passed. [November 26: firmware validation signal](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795764351674209); [November 27: failed Bootstrap attestations cleared](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795775698786899).

**Two data/test boundaries must stay separate.** Four additional racks, outside the earlier ten-rack backfill, failed job preparation because Inventory had no SPDM identities. Dhiraj reports all 72 trays now have 26 identities each, verified through Production Inventory API and database, under RMCS-40357. Iris later reports clearing four-rack attestations. Source verification of Inventory is not a successful Burninator rerun. [November 27: four-rack Inventory backfill](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795808463826549).

**Current SPDM failure.** The latest handoff reports 179+ affected trays across 14 racks under RMCS-40397; an earlier handoff says 179 across ten. Treat the latest figure as source-reported scope requiring reconciliation. Rohith's sampled investigation, drafted with Codex assistance, reports 26 expected Inventory identities versus 11 advertised by OLOM, with 15 CPU/GPU/BlueField/CX identities missing and sampled HTTP 404 responses. A separate ERoT measurement signature failed despite matching nonce, identity and certificate-chain checks. Firmware versus verifier compatibility is not isolated. The source's possible known firmware defect is a hypothesis, not an accepted root cause. Muze/Jaya are asked to engage firmware/SPDM owners; accountable owner, correction and ETA remain unconfirmed. [November 27: source-reported SPDM investigation](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795851519701719); [November 28, 9:30 a.m. PST handoff](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795887054657209).

**Architecture implication (inference).** Check Inventory identity availability before job preparation, firmware-exposed identities during acquisition, then nonce/identity/chain/signature validation. The observed failures belong to different boundaries. This is a diagnostic model for these cases, not a newly approved global state machine or L1 rule. E6 still awaits network readiness after its earlier completed bootstrap.

### November 26, 2026: incremental update

Review date: November 26. Events are from November 24–26. Source-reported tests, releases and meeting plans were not independently repeated. The reporting-document version is identified separately.

**Inventory rollout must include old records.** RMCS-40275 reports Vera racks ingested before SPDM persistence support; adding the support did not backfill existing records. The source team reports completing the identity backfill with API/database checks. This documents a prerequisite-data migration gap, not a new L1 remediation rule.

**Firmware is a separate gate.** Burninator explicitly holds bootstrap until a firmware-version signal is agreed. The latest cohort is 10/14 management-ready and zero bootstrap-complete. E6's three bootstrap-complete racks separately await readiness/burn-in. Keep those cohorts and phases distinct; do not infer a universal state machine or authorization to change firmware from the handoff.

**Sources:** [November 25: SPDM inventory backfill verified by source team](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795647184536309>); [November 25: bootstrap held for firmware decision](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795653766514939>); [November 26, 9:27 a.m. PST: E6, PSU and Vera handoff](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795714039278329>).

### November 24, 2026: incremental update

Review date: November 24. Events are from November 21–24. Meeting summaries and source-reported deployments/tests are attributed evidence, not independently repeated validation.

**A concrete stage gate is now documented.** Three GDY1 E6 racks completed bootstrap, but NMC network readiness remains IN_PROGRESS and BURNINATOR start is unconfirmed. Preserve bootstrap, management readiness, network readiness and burn-in as separate facts for these cases; no universal full state machine is inferred.

**Layout/model contract matters.** The Ring1 issue arose because L1 layout indicated SERVER while naming-based DCMS model creation classified the gateway as NETWORK, selecting a different lifecycle path. Changing the model to SERVER restored INSTALLING/MANAGEMENT_READY for that rack. L1/Inventory classification in this discussion is a separate infrastructure integration from the L1 per-test remediation tier. The future-rack contract still needs joint review.

**Launch date context.** Hajar now schedules GPU batch ingestion to begin December 3. That schedule does not verify L1 remediation coverage or a completed post-repair diagnostics/validation chain.

**Sources:** [November 24 shift handoff: bootstrap complete, burn-in start unconfirmed](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795512929783009>); [November 24: three E6 racks still failing network readiness](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795516330123409>); [November 21: DCMS/L1 classification mismatch analysis](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795278840788239>); [November 23: RMCS-40122 rack classification corrected](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795485118411739>); [November 23 GPU ingestion schedule: December 3](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795461468796429>).

### November 21, 2026: incremental update

Review date: November 21. Events are from November 20–21. Meeting summaries are AI-generated; tests, releases and plans are attributed to their sources and were not independently repeated.

**Delivery-stage clarification.** Hajar's November 20 workflow discussion treats energization and validation prerequisites as inputs to beginning bootstrap/burn-in, with customer handover later. Terminology differs across teams and some AI summaries conflate E6/ASIC and GPU milestones. Do not translate those terms into a verified Bootstrap Manager state machine without the actual workflow contract.

**New operational evidence.** Hajar reports E6 ingestion already underway with Burninator bootstrapping. Yan Sun separately gives December 3 for VR batch-1 readiness to bootstrap. These are distinct milestones and hardware cohorts, not evidence that L1 rule execution is complete or all repair paths work. Existing PRE_REPAIR_DIAGNOSTICS/BM mapping remains a separate repair-integration fact.

**Sources:** [November 20 ingestion workflow discussion: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwPAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20, 10:27 a.m. PST: E6 ingestion started; Burninator bootstrapping](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795199250046309>); [November 20: Yan Sun gives December 3 VR batch-1 bootstrap-readiness target](<https://oracle.enterprise.slack.com/archives/C07D3PAMN91/p1795216595115549>).

### November 20, 2026: incremental update

Review date: November 20. Events are from November 19–20; source times are retained where material. Meeting summaries are AI-generated and reported tests were not independently repeated.

**BM integration naming clarified.** Sindhu's November 19 follow-up states that C&C code and the test event use `PRE_REPAIR_DIAGNOSTICS`, which BM maps to `RMA_DIAGNOSTICS`. Himanish confirms the C&C job name. This is evidence for the cited diagnostics test, not a full Bootstrap Manager API specification.

**Keep layers distinct.** That repair diagnostics mapping is separate from L1 per-test rerun/reboot/power-cycle rules. The new evidence does not define global retry limits, authorization or L1 Production coverage. A downstream test using a mocked Otter success should remain labeled as a substituted-input test rather than a complete live repair workflow.

**Sources:** [November 19: PRE_REPAIR_DIAGNOSTICS naming clarified](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795128165980359>); [November 19 Repair V2 stakeholder review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwNAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 19, 2026: incremental update

Events below are from November 18–19. Meeting summaries are AI-generated and source-reported tests were not independently repeated.

**Test-level remediation clarified.** Pratima's November 18 walkthrough describes per-test configuration choosing rerun, reboot, deep power cycle or ticket creation. Eligibility and timing checks can skip an action. A 24-hour example is not adopted as a universal retry or safety limit. The summary places logs and diagnostic bundles at the test level, so downstream repair assessment needs more than a test name.

**Escalation boundaries.** L1 occurs before OTS creation in this described flow. L2 Tango handles runbooks and L3 Ticket Wizard supports operator investigation in the established model. The AI summary sometimes groups L2/L3 under Tango; it is not sufficient evidence of a changed architecture. Exact V2 trigger payloads, attempt limits, idempotency, supported hardware and service ownership remain unverified.

**Handover context.** The walkthrough describes a manifest/transfer artifact marking the move to customer use. The promised example is not present in the reviewed evidence. Do not infer a final manifest schema or map inconsistently transcribed service names to a specific deployed service.

**Sources:** [November 18 delivery and L1 walkthrough: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpYAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 18, 2026: incremental update

New source evidence from November 17–18. Reported tests and recovery are attributed to source authors; no project-system actions were performed in this review.

The November 17 ROMA AI standup summary reinforces the L1 pre-ticket automation, L2 autonomous Tango and L3 assisted Ticket Wizard model. It describes a feedback loop in which human troubleshooting informs runbooks and deployed automation is monitored for effectiveness. This is architecture intent and an operating practice described in a summary, not proof that knowledge capture automatically publishes approved runbooks.

E6 compute and gateway racks both participate in Bootstrap and burn-in according to the newer Burninator scope discussion. No new rule-engine runtime contract, retry policy or implementation test was obtained.

**Sources:** [November 17 ROMA post-handover standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpOAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 17: Burninator gateway-scope confirmation](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794949323529189>).

### November 14, 2026: initial research snapshot

Initial findings, risks, open questions and source links. Newer entries supersede older status where they differ; stable project explanations have moved to the overview above.

#### Recommended specification and acceptance

Obtain the Bootstrap Manager diagram promised in the meeting, current phase transitions, per-test action policy, retry/timeout limits, and the repair handoff contract. Test both successful L1 remediation and escalation with complete failure evidence. Confirm pre/post-handover safety boundaries and an accountable service owner.

**Sources:** [Forwarded Zoom AI summary: GoBig readiness discussion, November 10](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAK6VuMAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [Zoom AI summary received November 13: project overview](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAK6VuPAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

---

Source-reported behavior. No project systems were tested in this review.
