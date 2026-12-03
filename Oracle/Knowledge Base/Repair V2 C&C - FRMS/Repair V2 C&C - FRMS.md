---
title: "Repair V2 C&C - FRMS"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-12-03"
source_review_date: "2026-12-03"
research_checkpoint: "KB-2026-12-03-01"
source_html: "03-repair-v2-cnc.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Repair V2 C&C / FRMS: repair lifecycle orchestration

> [!info] Source coverage
> Working knowledge base | Source review: December 3, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

## Project overview

Purpose, features and people, followed by architecture and delivery context. Based on evidence reviewed through December 3, 2026. Feature descriptions do not imply Production readiness.

### Identity and responsibility

The user confirmed that “RepeaterV2 C&C” means Repair V2 C&C / FRMS. The reviewed sources identify FRMS as Fleet Repair Management Service. This article treats C&C as the repair orchestration component; the precise expansion of C&C was not verified.

C&C coordinates repair state, prerequisites, automated assessment, human work, and validation. It connects Tango, Otter, Inventory, and diagnostics services. It is a distinct responsibility from executing an individual runbook or physical procedure.

### Features and scope

- Repair intake, lifecycle state and prerequisite coordination.
- Integration with Inventory, Warminator, Tango and Otter.
- Kafka/protobuf contracts, repair timeline and event-history APIs.
- Otter follow-up procedures under the same repair order; automatic Tango engagement after successful Otter completion remains unimplemented in reviewed evidence.

### People and responsibilities

These are people identified in the reviewed sources. Contributor or contact status does not establish formal ownership. Unconfirmed owners remain marked.

| Person or team | Role supported by the evidence |
| --- | --- |
| Himanish Pathak; Varun Hegde | FRMS/C&C integration discussions and test coordination. |
| Abdullah Mourad; Ziyao Qiao | Integration contracts and event-history investigations. |
| Osamah Anwar | Repair UI and reproduction of the eligibility handoff failure. |
| Sindhu Prabhakaran | Continuation behavior and post-handover test findings. |

### Architecture and evidenced flow

1. Repair intake includes fields such as `positionId`, `errorSignature`, priority, creator, and repair specification.
2. An expected post-handover HOST_LINK_REPAIR flow starts in ACCEPTED, waits for Inventory validation, invokes Warminator PRE_REPAIR_DIAGNOSTICS, then requests Tango REPAIR_ASSESSMENT.
3. Tango produces a result and recommendation. C&C validates the recommendation before dispatching human work to Otter.
4. Otter requests use `repair.job.to.otter`; responses use `repair.job.from.otter`.
5. With a valid follow-up procedure, C&C issues another Otter work order under the same repair order. With no follow-up procedure, it proceeds to validation. Successful Otter completion does not automatically trigger Tango.

This is a flow assembled from specific source scenarios. It is not a complete state machine for all repair types.

### Planned second-assessment integration

The second Tango assessment remains tracked in BESA-31329, TANGO-981 and CHSSW-884. It is distinct from the November 20 Jira review's pre-work-order service-ticket wait/resume pattern. That review describes Tango retaining the assessment while a service-team Jira is open; exact Repair V2 state/payload contracts and timeout/fallback behavior remain unverified. Do not merge the two integration points into one implemented transition.

### Contracts and observability

Integration references identify protobuf schemas, CloudEvents `Any proto_data`, and correlation guidance using `inreplyto`. A source example queries `/20261012/internal/events`. Repair intake examples use `/20261012/internal/repairs`. These are dated internal examples, not a verified current API contract.

Timeline updates travel through Kafka to FRMS event storage and then event-history consumers. A 200 response from event history does not prove that every published update was ingested.

### ROMA and GoBig role

ROMA migration requires preserving diagnostic evidence and operational history from OTS. GoBig depends on coordinated automation, human escalation, and validation across new hardware and workflows. Integration correctness determines whether a completed Tango job actually advances repair delivery.

[[#Changes, newest first|See dated changes and their source links below.]]

### Clarified diagnostics and acceptance boundary

The November 19 C&C clarification confirms `PRE_REPAIR_DIAGNOSTICS` in the reviewed pre-repair flow; the BM test maps it to `RMA_DIAGNOSTICS`. It is separate from `POST_REPAIR_VALIDATION`. A mocked Otter success message can test downstream behavior but cannot prove the live Tango/C&C/Otter chain. Procedure selection, team assignment, part availability and terminal-event handling must all be correct for an end-to-end result.

### Current architecture and integration details

**Engage Tango: agreed approach, implementation still pending.** The December 2 notes say existing contracts stay unchanged: Otter passes a summary and optional Object Storage location to C&C for reassessment. Tango/Penguin hydration should use current context and job history. CHS selects AI2CO in the procedure, while the internal engagement returns to Tango. Direct AI2CO work orders suggested by Tango must stay distinct from an engagement initiated from a non-AI2CO order, so the route does not loop indefinitely. Abdullah must rebase/merge/deploy the C&C PR and verify Object Storage propagation; Nikunj owns Otter trigger/loop handling tracked as ticket 884 in the notes, and Vitaliy owns hydration work. The ticket prefix is not explicit in these notes. No coordinated deployed acceptance is shown. [December 2 Engage Tango meeting notes, emailed by a participant](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHeyAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Validation is still the proof of repair.** The walkthrough uses a link fault with a GNMI dependency: Tango/CHS actions may fix the dependency while the original test still fails. C&C then repeats triage using the same repair ID with a new version and may create another work order. Burninator must rerun the original test and report through lifecycle APIs before a passing outcome is established. The AI notes use state names loosely; they do not define a new authoritative transition table or Kafka schema. Free-text CHS summaries also remain an input-quality limit. [December 2 Engage Tango meeting notes, emailed by a participant](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHeyAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 2 GoBig functionality walkthrough: project portions of Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHewAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### Current project context

**Reviewed December 3, 2026:** The original RMCS-40417 repair passed reassessment and reached AI2CO triage, but prevention and a new compute5 timeout remain open. December 3 GA is a target with unresolved validation/data dependencies. Engage Tango keeps the existing summary/object-location contract and requires loop control.

[[#December 3, 2026: incremental update|Read the latest changes and sources below.]]

## Changes, newest first

Dates below are knowledge-base review dates. Event dates remain in the text and source links. Future updates belong above the prior entry.

### December 3, 2026: incremental update

Review date: December 3. New source events: November 30–December 3. Earlier events are labeled. Meeting summaries can misname services or compress state transitions; source-reported tests were not repeated here.

**One failed assessment recovered, prevention is not accepted yet.** The original RMCS-40417 repair was failed/restarted by Repair after Tango coordination. Ziyao confirms it passed the Tango stage on November 30; it then produced an AI2CO Generic Manual Triage work order. This updates the prior no-recovery status. Himanish's preventive failed-completion PR was still under review in the thread. The December 1 stakeholder summary names TANGO-1094 and expects a later release. Keep TANGO-1002/RMCS-40417 and the summary's TANGO-1094 references separate until ticket scope is reconciled. The December 3 compute5 timeout is another report, not proof of the same root cause. [November 30: reassessment passes Tango](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796083876263619); [November 30: AI2CO triage work order](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796090980374929); [December 1 Repair V2 stakeholder review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAaiyCGAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 3: later assessment timeout](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796308414440939).

**Readiness gaps remain on the December 3 target date.** The stakeholder review retains December 3 as the current POR/GA target while explicitly questioning handover readiness. Device/link flows are described as nearly complete, host/server integration remains in progress, and rack-frame/cable-cartridge tests still need Inventory fixtures from Max/Eric and validation-team support/ETA. Generic Link Repair used a hardcoded procedure as a test workaround because Tango suggested the wrong procedure; a tracking ticket and new runbook mappings were requested. A workaround and near-complete statement do not establish GA or successful end-to-end acceptance. [December 1 Repair V2 stakeholder review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAaiyCGAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**The no-remediation question now has an answer.** Nikunj says that when no manual remediation is required, AI2CO should finish the Generic Manual Triage procedure run. This finishes its work order and sends the terminal message to C&C. It does not authorize skipping an identified repair or establish cancellation as an equivalent validation route. [November 30: confirmed no-remediation procedure guidance](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796091851324739).

**Completed work orders are not reopened.** In the OLOM case, an order was accidentally completed during escalation. Nikunj says Otter has no reopen option and asks whether C&C can create another order for the same repair. After validation failed, a new AI2CO order was created; a completed team-handoff procedure then produced a CHS order while the repair stayed IN_PROGRESS. That CHS Generic Manual Triage order was itself blocked on parts and Nikunj moved it Ready through the API. The earlier 251 AI2CO-order unblock therefore did not prove every later CHS order would avoid the parts check. CHS subsequently reported connectivity resolved, but Bootstrap/revalidation success remained unconfirmed in the handoff. [November 30: no reopen option](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796076102785679); [November 30: AI2CO-to-CHS chain](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796088207596069); [November 30: new CHS order manually unblocked](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796101555536279); [December 1: connectivity resolution report with validation pending](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796117567076659).

**ORCA access extension is reported deployed.** Weigang says control-plane-config PR 281 was reviewed, merged and deployed to Predev and Production under CHSSW-1004. It admits ORCA calls from new environments. This adds rollout evidence beyond the older PR 266/CHSSW-929 GetWorkOrder change; no requester end-to-end validation is shown. [December 2: PR 281 deployment confirmation](https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1796280664881869).

**Engage Tango: agreed approach, implementation still pending.** The December 2 notes say existing contracts stay unchanged: Otter passes a summary and optional Object Storage location to C&C for reassessment. Tango/Penguin hydration should use current context and job history. CHS selects AI2CO in the procedure, while the internal engagement returns to Tango. Direct AI2CO work orders suggested by Tango must stay distinct from an engagement initiated from a non-AI2CO order, so the route does not loop indefinitely. Abdullah must rebase/merge/deploy the C&C PR and verify Object Storage propagation; Nikunj owns Otter trigger/loop handling tracked as ticket 884 in the notes, and Vitaliy owns hydration work. The ticket prefix is not explicit in these notes. No coordinated deployed acceptance is shown. [December 2 Engage Tango meeting notes, emailed by a participant](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHeyAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Validation is still the proof of repair.** The walkthrough uses a link fault with a GNMI dependency: Tango/CHS actions may fix the dependency while the original test still fails. C&C then repeats triage using the same repair ID with a new version and may create another work order. Burninator must rerun the original test and report through lifecycle APIs before a passing outcome is established. The AI notes use state names loosely; they do not define a new authoritative transition table or Kafka schema. Free-text CHS summaries also remain an input-quality limit. [December 2 Engage Tango meeting notes, emailed by a participant](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHeyAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 2 GoBig functionality walkthrough: project portions of Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHewAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 30, 2026: incremental update

Review date: November 30. New operational discussions: November 28–30; the failed completion event is dated November 27. Older thread evidence is labeled as a reread. Source-reported checks were not independently repeated.

**RMCS-40417 is a two-service failure, not an absent Tango response.** Later engineering evidence corrects the initial handoff description that no completion was visible. Pavel shares a Codex-assisted investigation reporting ambiguous manual_triage_completion artifact selection during completion-payload generation. Tango did emit JobCompleted: FAILED at November 27, 10:22:04 UTC. Neha identifies the exact Repair DLQ rejection on repair.job.from.tango as `IllegalArgumentException: recommendation is required`. Repair's validator required a recommendation even for FAILED. Missing externalExecutionId was not the rejection reason; Neha says the current consumer allows it to be absent. These are engineering-reported findings, not a repository review or independently reproduced test here. [November 28: Tango investigation shared with Codex assistance](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795917867861009); [November 28: Repair engineer identifies failed-completion validation error](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795924484946689).

**Contract and recovery remain open work.** Tango needs unambiguous completion-artifact selection; Repair needs an agreed failed-assessment contract and status-aware recommendation validation. A fabricated recommendation is not a valid repair for the contract. The last verified repair state in the thread is NEEDS_ATTENTION v3, with the previous Tango child timed out and the DLQ message still open. The engineers report no retry or mutation. They require a current-state recheck, coordinated DLQ handling and a fresh attempt after addressing the issue; replaying the old response alone will not revive the closed child. No deployed fix or recovered repair is shown. [November 28: Repair engineer identifies failed-completion validation error](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795924484946689).

**251 work orders are source-confirmed Ready.** CHSSW-225 tracks Generic Manual Triage orders unexpectedly Blocked / Pending Part(s), while RMC execution eligibility was READY and no replacement requirement had been identified. Javier describes changing the parts-check behavior so AI2CO orders are not blocked on parts. On November 29 he reports the orders Ready, and Darsh independently confirms all 251 from the operator side. This is evidence that the affected cohort was unblocked, not verification of a universal rule for every team or confirmation that physical spares exist. [November 29: AI2CO parts-block change described](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795972907062229); [November 29: 251 work orders confirmed Ready](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795984617899849).

**Ready means executable work, not repaired hardware.** Darsh explicitly clarifies that Ready is an Otter task status. AI2CO can execute the assigned procedure, take required action or complete with the appropriate team-handoff outcome. It does not mean trays/GPUs are bootstrapped or ready to bootstrap. Nikunj says Generic Manual Triage can engage CHS after the work order reaches Ready; actual completion of the OLOM connectivity handoff is not shown. [November 29: Ready is Otter task status](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795984829009689); [November 28: Generic Manual Triage can engage CHS](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795904127757859).

**Unanswered workflow questions remain questions.** Darsh asks whether an order with no required manual action should be Finished, and whether cancellation triggers the same Burninator validation path as normal completion. The reviewed thread does not settle either question. Do not turn the question into an instruction to finish without remediation or to cancel as a substitute for validation. [November 28: no-action completion and cancellation questions remain open](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795905185850929).

**Observed Otter message metadata.** One reviewed RMC_CNC work-order payload names completionTopic repair.job.from.otter, repairTimelineTopic repair.timeline, executionEligibility READY and Kafka source routing. These fields are a single-case observation, not a newly versioned universal schema. Repair eligibility and Otter partsAvailability had diverged in the affected cohort. [November 28: sample RMC_CNC work-order metadata](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795906000431099).

### November 28, 2026: incremental update

Review date: November 28. Operational events: November 26–28. Reporting guide: November 25, version 5. Source-reported checks were not independently repeated.

**Rack 2621 PSU recovery has a narrower scope than Otter closure.** The November 27 handoff reports power-cable reseating cleared the PSU fault and ILOM checks showed the host healthy. This supersedes the prior hardware-fault status. It does not establish a CHSSW-214 code fix, operator-access restoration, accepted Otter procedure completion, or completed C&C repair validation. [November 27: PSU recovery and outstanding cabling](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795800468821559).

**Failure-to-repair boundary.** Four Vera racks initially failed Bootstrap job preparation before the SPDM test, so the source reports no test result or test-generated repair at that stage. Inventory backfill is reported complete. Later test_spdm_identities failures have repair comments under RMCS-40397. Do not count missing prerequisites and actual failed diagnostic repairs as the same event, or infer a completed validation chain. [November 27: job preparation failed before test/repair](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795786047886489); [November 27: four-rack Inventory backfill](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795808463826549); [November 27: test failures and repair comments](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795783914421109).

### November 26, 2026: incremental update

Review date: November 26. Events are from November 24–26. Source-reported tests, releases and meeting plans were not independently repeated. The reporting-document version is identified separately.

**Order creation progressed, full testing did not close.** On November 25 Shivam reports an NGLR repair order created, with Jacob attributing progress to an Inventory workaround. The stakeholder summary still requires successful validation devices, Kafka consumer-group access and remaining C&C tests. A proposed fabricated-success validation is not recorded as acceptance; neither it nor creation alone proves a live closed repair chain.

**Inventory and scope gaps.** Rack-frame and cable-cartridge order creation in preproduction is blocked by missing Inventory fixtures/data; Himanish is coordinating with Inventory. The group is also investigating a rack-level construct for progression across tray, switch and cable-cartridge repairs, currently tracked with parent/sub OTS work manually. No final replacement data model is agreed. CLI creation APIs are described as available, but NCS/Ai2ND permissions still need validation.

**New UI/API collection issue.** Arush reports the Testlab-ZHE preproduction portal shows six repair orders when serial-filtered, but the unfiltered list fails with an unexpected collection-response error. Root cause and fix are unconfirmed. This is a list-path defect, not proof repairs are absent.

**Otter and diagnostics dependencies.** The latest E6 PSU handoff names a confirmed Otter bug and expired operator access; Repair says it needs no further action from its side for that blocker. Repair comments in Otter UI are planned for early next week. Warminator NVSwitch end-to-end support and rack-frame/cable-cartridge validation remain under development. First GDY work-order type labels also need review: the summary says Generic Link Repair was tagged Network Device Repair.

**Planning and release evidence.** The November 24 summary retains a December 3 GA target, with follow-up requested from Priya; this is not an accepted launch outcome. CHANGE-5296705 requests FRMS 0.0.271 in SJC/ORD excluding SJC interim. The email proves a peer-review request only. CHSSW-947 separately asks for reporting date filters/finish timestamps, not a completed C&C event contract.

**Sources:** [November 25: Generic Link Repair order creation succeeds](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795652969985089>); [November 24 Repair V2 stakeholder review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh4AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 25: unfiltered Testlab-ZHE repair list fails](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795673076888889>); [November 26, 9:27 a.m. PST: E6, PSU and Vera handoff](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795714039278329>); [November 25 FRMS 0.0.271 peer-approval request](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAQRv5SAACZCp%2B%2F6PoRSrFAokgvnKi1AAAXuyCAAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 24: GoBig reporting page and CHSSW-947 created](<https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1795592420694679>); [GoBig Delivery Reporting, version 14, read November 26](<https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22766458861>).

### November 24, 2026: incremental update

Review date: November 24. Events are from November 21–24. Meeting summaries and source-reported deployments/tests are attributed evidence, not independently repeated validation.

**ORCA access advanced.** Weigang reports PR 266 deployed to Otter Production on November 23, following the PreDev/Production rollout discussion in CHSSW-929. Manvitha planned validation after rollout; no resulting Production acceptance is shown. A later PR 268 approval request is separate and its purpose/deployment are unreviewed. Do not count an approval reaction as proof the onsite workflow completed.

**Inventory network dependency.** Charlotte reports two GDY repairs blocked because FRMS SJC lacked an outbound path to Chicago Inventory. She later reports connection recovery and repairs waiting for Tango. This is progress for those two cases, not all regions. Emails separately request CHANGE-5288010 Inventory HTTPS egress and CHANGE-5289550 scoped Kafka health-identity DESCRIBE ACLs for backlog monitoring. They are peer-approval requests, not independent proof of rollout.

**Classification and readiness gates.** RMCS-40122's Ring1 rack progressed after its model classification changed from NETWORK to SERVER, restoring INSTALLING/MANAGEMENT_READY. NMC-6770 still tracks three other rack readiness paths with compute-to-frontend/cabling/record issues. These should not be collapsed into a C&C failure or a completed repair-validation chain.

**Coverage and access.** SCU's Otter procedure/Tango runbook onboarding is still being queried; Mayank points to Tony Sampige's email, but no completed onboarding is shown. IDC participants report incomplete Repair V2 onboarding and access, with another team requested to help create/inspect repairs. The portfolio email's Done milestones coexist with specific unresolved integration tests and should be kept as reported project tracking status.

**Sources:** [November 23: Otter PR 266 reported deployed to Production](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795452410498849>); [November 21: FRMS SJC outbound Inventory path missing](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795305302250279>); [November 21: FRMS-Inventory connectivity recovered for two repairs](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795325800403399>); [November 23 Inventory HTTPS egress peer-approval request](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAQRv5SAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAux9AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 23 Kafka health-identity ACL peer-approval request](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAQRv5SAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAux%2FAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 23: RMCS-40122 rack classification corrected](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795485118411739>); [November 24: three E6 racks still failing network readiness](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795516330123409>); [November 23: SCU Tango/Otter onboarding still being checked](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795476245378249>); [November 22: IDC Repair V2 onboarding incomplete](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795420202454509>); [November 23 portfolio status excerpt received through email](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWApwyAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 21, 2026: incremental update

Review date: November 21. Events are from November 20–21. Meeting summaries are AI-generated; tests, releases and plans are attributed to their sources and were not independently repeated.

**Service-team flow is now described more specifically.** The November 20 Jira review says Tango can create/monitor NMC or Burninator service tickets before creating an Otter work order and resume after ticket resolution. The GoBig runbook still needs bounded waiting and fallback. Exact Repair V2 waiting states, result payloads and failure/retry semantics are unreviewed. This is distinct from re-engaging Tango after an Otter work order and does not close BESA-31329/TANGO-981/CHSSW-884.

**Wrong procedure was traced to retrieved memory.** Mayank says the pinned `critical_label_ct_replacement` runbook requested a dynamically discovered procedure, while the exact broken CPVTier1 demo title came from memory retrieved from another workflow. Sindhu requested review of GoBigProd PR 78 to specify Generic Manual Triage for inconclusive cases. After Mayank asked about handover scope, she revised receiving-team routing to AI2CO before handover and CPVTier1 after handover. The CHS replacement branch was reported unchanged. Merge, deployment and a passing end-to-end retest are not shown.

**Procedure mutation still blocked in the reported order.** Nikunj's latest explanation is that its procedure had executed and been canceled, so Otter will not change it. This adds context to the tester's earlier report that no procedure had started; it does not prove a successful downstream validation.

**External API infrastructure.** CHSSW-929 tracks ORCA GetWorkOrder access for Otter PreDev and Production with PR 266. Nikunj requires CHSSW tracking and coordinated environment deployments for such Otter infrastructure changes. The ticket reportedly includes SJC validation results, but the results themselves and deployed access were not reviewed.

**Release requests remain requests.** November 21 emails request peer review for FRMS 0.0.258 in SJC/ORD excluding SJC interim, and for rebuilding three SJC interim service gateways for Production classification. These are CHANGE-5283208 and CHANGE-5283254 requests, not proof of approval, deployment or validation. Keep the environment exclusions visible when assessing readiness.

**Sources:** [November 20 NMC/Burninator Jira integration review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwSAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20: wrong procedure title came from retrieved memory](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795208413764919>); [November 20: routing PR revised for pre/post-handover teams](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795210350952049>); [November 20: executed/canceled procedure cannot be changed in this case](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795236866578689>); [November 20: CHSSW-929 tracks ORCA GetWorkOrder access](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795243000032409>); [November 21 FRMS application peer-approval request](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAQRv5SAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2ekxAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 21 SJC interim infrastructure peer-approval request](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAQRv5SAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2ekzAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 20, 2026: incremental update

Review date: November 20. Events are from November 19–20; source times are retained where material. Meeting summaries are AI-generated and reported tests were not independently repeated.

**Correction to earlier probe wording.** Sindhu asked whether the earlier pre-repair validation statement actually meant `PRE_REPAIR_DIAGNOSTICS`, which the BM test maps to `RMA_DIAGNOSTICS`. Himanish confirmed `PRE_REPAIR_DIAGNOSTICS` on November 19. This supersedes treating `PRE_REPAIR_VALIDATION` as a confirmed current V2 job name in that comparison. Keep `POST_REPAIR_VALIDATION` separate. Exact mappings for all repair types still need contract review.

**Validation remains blocked at the human-work boundary.** Nikunj identified a broken old CPVTier1 demo procedure still selected by Tango. He asked for Generic Manual Triage instead. A fresh work-order procedure change was rejected and the order became blocked. Nikunj attributed the block to part availability and an incorrect procedure/team combination; the appropriate VR CT replacement procedure/team must match the intended work. Mayank was asked to investigate Tango mapping. No successful post-repair validation is shown.

**End-to-end evidence must exclude mocks.** The stakeholder summary reports intermittent next-action completion leaving Otter work orders open and a fix target by week end. It also reports a test using a mocked successful Otter Kafka result to reach downstream validation. That demonstrates downstream testing under a substituted input, not a successful live Otter-to-C&C repair trace. Generic Link Repair post-handover testing was deferred to the following week; pre-handover testing was requested separately. GPU-switch changes were reported complete by that team, with NMC 404 errors still affecting post-repair validation. All dates are targets or source reports.

**Cancellation has a concrete recovery result, not universal closure.** One November 19 force-cancel request was accepted but stayed in CANCELING because an older Temporal workflow hit nondeterministic replay after compatibility changes. Pooja performed operational recovery and the tester confirmed cancellation. This proves recovery for that repair only. It does not show that all old workflows or all cancellation paths are fixed.

**Tracking and access dependencies.** Mayank proposed using Otter work orders and C&C next actions instead of Jira for the final service-team handoff. The second Tango engagement remains under development. The stakeholder review also reports RMA/onsite whitelisting and cross-region API access pending, and metering infrastructure PRs needed before deployment. A new CHANGE-5266445 peer-review request is still an approval request, not rollout evidence.

**Design references recovered from email.** The forwarded recurring invitation links `CC_Architecture.docx`, `CC_System_Boundaries.docx` and an execution-plan page. Their contents and current versions were not retrieved. The invitation's historical contact list names Sreerag Sreenivasan for C&C, Priya Walia for infrastructure, Yan Sun for Warminator, Matt Strong for Otter, Hesam Fathi Moghadam for Tango and Ravi Gottumukkala for Inventory. This is an older series contact list, not a verified current ownership roster.

**Unreviewed design references:** [CC_Architecture.docx](<https://oracle-my.sharepoint.com/:w:/p/benjamin_roux/IQDuCp2R_u1IQYh-51YWUzdQAdLt--UgwLG7Gn3CSzoJnTQ>); [CC_System_Boundaries.docx](<https://oracle-my.sharepoint.com/:w:/p/benjamin_roux/IQAjMlci5PTsRrNFkl73I_FQAYE_XCPGvCcQUKRxR9lCqHg>); [execution plan and weekly demo goals](<https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=21566368416>).

**Sources:** [November 19: PRE_REPAIR_DIAGNOSTICS naming clarified](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795128165980359>); [November 19: broken demo procedure mapping identified](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795140429549239>); [November 19: part availability and procedure/team mismatch](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795145243310619>); [November 19 Repair V2 stakeholder review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwNAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 19: old-workflow replay failure and manual cancellation](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795132071120279>); [November 19: tester confirmed repaired cancellation](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795132198436749>); [November 19: Otter/C&C next-action route proposed instead of Jira](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795110062283329>); [November 19 FRMS infrastructure peer-approval request](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAQRv5SAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSRToAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 19 forwarded stakeholder invitation, containing older series details](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQRxY7AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 19, 2026: incremental update

Events below are from November 18–19. Meeting summaries are AI-generated and source-reported tests were not independently repeated.

**Escalation integration now tracked.** Darsh created BESA-31329 for C&C, TANGO-981 for Tango, and CHSSW-884 for Otter. The requested behavior is escalation from any team through Tango before creating an AI2CO work order. The review sequences Engage Tango next-action support before the Otter mapping and requires a second-engagement C&C/Tango contract. Mayank is a contract-coordination contact in the summary. No implementation or final schema is established.

**Fallback latency matters to repair progress.** The SJC preproduction incident created Tango jobs promptly, but no-match routing waited for a 30-minute fallback window. All three affected repairs reportedly received results and Otter work orders; TANGO-779 is reported resolved. TANGO-978 reduces the default wait to one minute in a merged PR, with deployment still unconfirmed. Watchdog/immediate-failure expectations remain disputed in the thread, rather than accepted guarantees.

**Work-order correctness defects.** Brian requested tracked work for physical access, status details missing from status history, and Close Run not finalizing a work order. The thread supplies BESA-31321, CHSSW-860 and CHSSW-891 respectively. No closure is shown. Nikunj also clarified that Predev permits procedure execution despite blocked state for testing; Production should reject it. Predev success therefore does not validate Production eligibility behavior.

**Release evidence has limits.** Peer-review request emails name application change CHANGE-5266065 for FRMS 0.0.215 and nine V1 compatibility APIs, and infrastructure change CHANGE-5266445. These are approval requests, not proof of approval, rollout completion or end-to-end validation. The separately reviewed cancellation thread still supplies a release link without confirming successful completion; older affected repairs still need manual reconciliation.

**Reporting plan needs reconfirmation.** A November 18 Repair-to-GoBig request proposed a November 20 report target and longer-term events. Ritesh later canceled that meeting because the design changed and would return for redesign. Treat the earlier API-first architecture as a prior proposal, not a settled current contract. See [[Knowledge Base/Executive Reporting and GoBig Metrics/Executive Reporting and GoBig Metrics|Executive Reporting and GoBig Metrics]].

**Sources:** [November 18 Slack: three escalation stories created](<https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1795053522101979>); [November 18 escalation-flow review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpaAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 Slack: FRMS fallback delay and mitigation](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795036499517759>); [November 18 Slack: fallback PR scope and additional requests](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795040182129219>); [November 18 Slack: deployment pending and scope clarification](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795041254734169>); [November 18 Slack: physical access, status detail and close-run defects](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795049770752389>); [November 18 Slack: Predev blocked-state bypass differs from Production](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795051480522039>); [November 18 earlier Repair reporting meeting request](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQR0y0AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 email: reporting design changed and meeting canceled](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQR0y7AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>). [November 18 application peer-approval request: FRMS 0.0.215](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAQRv5SAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSRTfAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>). [November 18 infrastructure peer-approval request](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAQRv5SAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSRS1AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 18, 2026: incremental update

New source evidence from November 17–18. Reported tests and recovery are attributed to source authors; no project-system actions were performed in this review.

**Cancellation recovery is still qualified:** on November 17 Pooja said the force-cancel workaround was still under review, later announced a start to SJC preproduction deployment, and shared a Shepherd release link on November 18. She states new repairs can benefit from the changes while older affected repairs need manual reconciliation. A link and deployment-start report do not prove completed rollout or successful retesting.

Missing Otter creation acknowledgement recurred on November 17, blocking reuse of test devices. The report attributes environment instability to deployment but does not establish the same root cause as CHSSW-165. A blocked Otter work order was still awaiting completion so post-repair validation could be tested.

**Reporting interface:** the executive-metrics AI summary proposes time-filtered repair/event APIs first and Kafka repair.events later. Exact endpoint contracts and metric units remain pending. Engage Tango continuation remains unimplemented in the reviewed thread.

**Sources:** [November 17–18: cancellation workaround release and manual reconciliation](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1793654706479429>); [November 17: missing Otter creation acknowledgement recurs](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794941133923959>); [November 17: blocked validation-test follow-up](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794948882976499>); [November 17 executive-metrics meeting: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpUAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18: Engage Tango workaround still requested](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794998073928899>).

### November 17, 2026: incremental update

New evidence from November 14–17. Slack statements and emailed portfolio content are distinguished from Zoom AI meeting summaries. Source-reported tests were not independently rerun.

- **Validation scope:** in the specific V1-to-V2 probe comparison, Himanish says PRE_REPAIR_VALIDATION and POST_REPAIR_VALIDATION are supported; WAIT_FOR_OCI_REPAIR_ACCOUNT and RESET_ILOM_CREDENTIALS were no-ops even in V1, and COMPUTE_TRAY_INDICATOR_LIGHT is out of scope. This does not mean those are the only job types in V2: the same thread reports the Kafka PRE_REPAIR_DIAGNOSTICS flow validated.
- **Post-repair test blocked:** an Otter Start conflict was explained as C&C intentionally blocking the work order. CHSSW-861 tracks improving the message. Test completion is not established.
- **CHSSW-165 follow-up:** Nikunj confirms the new work-order-created event was recorded in C&C, while the work order was manually canceled. Older affected work orders may not emit terminal messages even if marked Finished. Reconciliation remains a separate task; this is not proof of automatic cancellation recovery.
- **Service-team continuation:** a November 16 request asks how GoBig should engage NMC or Burninator, monitor resolution and request reassessment. Manual AI2CO tracking is proposed, not confirmed as the final supported workflow.

The portfolio lists Repair V2 integration as Done, but that milestone label does not close the scenario-specific issues above. TANGO-921 and automatic successful-Otter-to-Tango continuation have no new closure in the reread threads.

**Sources:** [November 16: probe-scope clarification](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794851289066019>); [November 16: C&C-blocked work order and CHSSW-861](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794855559251559>); [November 14–15: created event recorded; old terminal-event caveat](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794673915989589>); [November 16: service-team escalation gap](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794864232398759>); [November 16 portfolio update received through Confluence email](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQRxXIAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

#### Overview context retained from the prior review

**Contract boundaries, reviewed November 17:** distinguish PRE_REPAIR_DIAGNOSTICS from PRE_REPAIR_VALIDATION and POST_REPAIR_VALIDATION. A C&C-blocked Otter work order cannot start; a closed UI state on an old affected work order may lack its terminal event. [November 16: probe-scope clarification](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794851289066019>); [November 16: C&C-blocked work order and CHSSW-861](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794855559251559>); [November 14–15: created event recorded; old terminal-event caveat](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794673915989589>).

### November 14, 2026: incremental update

- **TANGO-921:** FRMS reports intentional enum adoption and identifies Tango’s older string response as the remaining compatibility gap. A matching Tango client upgrade/deployment and end-to-end retest are still needed.
- **CHSSW-165:** FRMS requires position_id in Otter WorkOrderCreated and WorkOrderTerminal responses across the cited integration. Null values prevented recording the work-order ID. Cancellation then waited in CANCELING_WAITING_FOR_WORK_ORDER_ID and could not issue CancelWorkOrder.
- **Partial recovery:** Nikunj reports the fix deployed in Otter predev late November 13. On November 14, Taranjeet reports a new repair recorded an Otter work-order ID and reached CANCELED. Older stuck repairs still need reconciliation; Production recovery is not established.
- **Change notice:** an email received November 14 requests peer approval for CHANGE-5255785, FRMS 0.0.215 and nine V1 compatibility APIs for Production SJC/AGA4. The notice says Under Review. It is not deployment evidence.

Inventory remains authoritative for Tango. Changing only FRMS test-position data can make C&C and Tango take different paths. Reconcile fixture sources before diagnosing a platform routing defect. The previously documented Engage Tango and timeline gaps are not closed by this update.

**Sources:** [November 13: FRMS reproduction and contract diagnosis](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794599676735399>); [November 13–14: CHSSW-165 cancellation thread](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794559020295089>); [November 13: Inventory is Tango’s authoritative source](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794592655381319>).

Change record: [CHANGE-5255785](<https://jira-sd.mc1.oracleiaas.com/browse/CHANGE-5255785>). Source: peer-approval email received November 14, 2026, 09:29:55 UTC.

### November 12, 2026: initial research snapshot

Initial findings, risks, open questions and source links. Newer entries supersede older status where they differ; stable project explanations have moved to the overview above.

#### Material gaps

- November 12 HOST_LINK_REPAIR: no Otter work order after C&C rejected Tango eligibility requirements. Align field types and deployed contract versions before declaring recovery.
- “Engage Tango” appears in the next-action contract but was reported unimplemented in C&C and Otter on November 10.
- Timeline consumer poison messages paused partitions. One repair recovered; others still lacked events. DLQ enablement was discussed as a PR, not confirmed deployment.
- C&C blocked state takes precedence over Otter state. Otter is notified when C&C releases it.

#### Contacts and recommended review

Contacts in the reviewed threads: Himanish Pathak, Varun Hegde, Abdullah Mourad, Ziyao Qiao, Osamah Anwar, and Sindhu Prabhakaran. Confirm the accountable FRMS/C&C owner and service escalation route.

Request the authoritative state machine, cancellation semantics, timeout/retry policy, schema compatibility policy, and one complete end-to-end trace per supported repair type.

#### Evidence

- [November 2: expected post-handover diagnostics flow](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1793665002148159>)
- [November 6–10: procedure continuation and Tango reassessment](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1793988204034739>)
- [October 22: protobuf and CloudEvents contract references](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1792703216979039>)
- [November 12: failed Tango → C&C → Otter handoff](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794509255789039>)
- [October 23: timeline consumer incident and partial recovery](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1792741459367289>)
- [November 10: inventory compatibility and C&C blocked state](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794332266974239>)
- [November 4: OTS evidence needed for Repair V2 migration](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1793833262989349>)

---

Facts are attributed to source discussions and labeled meeting-summary evidence. Inferences and recommendations are labeled. Reported tests are tests described by source authors; no project systems or deployments were tested in this review. Follow the checkpoint in the index for updates.
