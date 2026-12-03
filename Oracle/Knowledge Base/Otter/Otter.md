---
title: "Otter"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-12-03"
source_review_date: "2026-12-03"
research_checkpoint: "KB-2026-12-03-01"
source_html: "04-otter.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Otter: procedures, work orders, and human repair

> [!info] Source coverage
> Working knowledge base | Source review: December 3, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

## Project overview

Purpose, features and people, followed by architecture and delivery context. Based on evidence reviewed through December 3, 2026. Feature descriptions do not imply Production readiness.

### Purpose

Otter manages repair procedures and work orders for human execution. The integration discussions cover CHS, GPU repair, network repair, team routing, compatible replacement parts, and coordination with C&C. This is Oracle’s repair project, not the unrelated Otter.ai transcription product.

### Features and scope

- Human repair procedures and work orders.
- Procedure IDs/versions, team routing and eligibility requirements.
- Inventory lookup for compatible replacement parts.
- Follow-up procedures and C&C-controlled blocked state.
- Next Action cannot engage NMC in the earlier reviewed routing model; the service-team route remains under discussion.
- Ocean paging integration is reported tested, with operations-team routing setup still required.

### People and responsibilities

These are people identified in the reviewed sources. Contributor or contact status does not establish formal ownership. Unconfirmed owners remain marked.

| Person or team | Role supported by the evidence |
| --- | --- |
| Nikunj Desai | Otter integration, procedure guidance and fix updates. |
| Brian Shook | Training and repair-process clarification. |
| Javier de Paula; William Yoon | Otter integration contacts in the cited threads. |
| Manvitha Reddy Chada | ORCA GetWorkOrder access request/validation contact for CHSSW-929. |
| NRE/NHI runbook owner | Owner and procedure-registration responsibility still need confirmation. |
| Taranjeet Singh | Authored the missing-BMC-IP procedure draft; review remains open. |

### Architecture and contracts

Tango recommends a procedure and associated eligibility requirements. C&C evaluates the recommendation and creates Otter work through Kafka. Otter returns work-order results. Procedure IDs and versions must be coordinated among runbook owners, Tango, and Otter registration.

Otter calls an Inventory API using the serial number of the failed part; Inventory returns compatible spare inventory. The exact endpoint and compatibility algorithm were not reviewed. C&C blocked state overrides the operator’s Otter state, and C&C notifies Otter when the block is released.

### Continuation behavior

A procedure can specify a next-action follow-up procedure. C&C then creates another Otter work order under the same repair order. If none is supplied, C&C advances to validation. As of the November 10 clarification, the contract’s “Engage Tango” option was not implemented in Otter or C&C. Do not design a successful-procedure loop that assumes automatic Tango reassessment.

### Planned escalation behavior

The CT inconclusive-assessment PR specifies Generic Manual Triage and separate pre/post-handover receiving teams, but is not verified deployed. CHSSW-929 separately tracks ORCA read access to GetWorkOrder across Otter environments. The planned second Tango assessment in CHSSW-884/BESA-31329/TANGO-981 is separate from Jira investigation before work-order creation and still lacks a verified deployed contract.

### ROMA and GoBig delivery

Existing ROMA GPU/switch repair teams asked how to migrate SOPs and OTS-linked automation to Otter for V2. GoBig relies on those registered procedures for repair actions that automation cannot complete. Relevant acceptance cases include optic cleaning/replacement, CT replacement, and network-device workflows, but the reviewed sources do not prove that all are production-ready.

[[#Changes, newest first|See dated changes and their source links below.]]

### Notification and procedure-selection dependencies

Ocean paging integration is reported tested with Otter, with routing/setup instructions and a demonstration available. Each operations team still needs the appropriate configuration; this review did not validate notification delivery. The reported replacement flow checks part availability by part number. Tango's procedure and team selection must match the intended repair action. A stale demo procedure is not a valid substitute for a registered production procedure.

### Current architecture and integration details

**Engage Tango: agreed approach, implementation still pending.** The December 2 notes say existing contracts stay unchanged: Otter passes a summary and optional Object Storage location to C&C for reassessment. Tango/Penguin hydration should use current context and job history. CHS selects AI2CO in the procedure, while the internal engagement returns to Tango. Direct AI2CO work orders suggested by Tango must stay distinct from an engagement initiated from a non-AI2CO order, so the route does not loop indefinitely. Abdullah must rebase/merge/deploy the C&C PR and verify Object Storage propagation; Nikunj owns Otter trigger/loop handling tracked as ticket 884 in the notes, and Vitaliy owns hydration work. The ticket prefix is not explicit in these notes. No coordinated deployed acceptance is shown. [December 2 Engage Tango meeting notes, emailed by a participant](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHeyAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Validation is still the proof of repair.** The walkthrough uses a link fault with a GNMI dependency: Tango/CHS actions may fix the dependency while the original test still fails. C&C then repeats triage using the same repair ID with a new version and may create another work order. Burninator must rerun the original test and report through lifecycle APIs before a passing outcome is established. The AI notes use state names loosely; they do not define a new authoritative transition table or Kafka schema. Free-text CHS summaries also remain an input-quality limit. [December 2 Engage Tango meeting notes, emailed by a participant](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHeyAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 2 GoBig functionality walkthrough: project portions of Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHewAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### Current project context

**Reviewed December 3, 2026:** No-remediation procedure completion is clarified; completed work orders cannot be reopened. The OLOM chain demonstrates new-order/team handoff and another parts-block exception. ORCA PR 281 is reported deployed to Predev/Production. Engage Tango trigger/loop work remains pending.

[[#December 3, 2026: incremental update|Read the latest changes and sources below.]]

## Changes, newest first

Dates below are knowledge-base review dates. Event dates remain in the text and source links. Future updates belong above the prior entry.

### December 3, 2026: incremental update

Review date: December 3. New source events: November 30–December 3. Earlier events are labeled. Meeting summaries can misname services or compress state transitions; source-reported tests were not repeated here.

**The no-remediation question now has an answer.** Nikunj says that when no manual remediation is required, AI2CO should finish the Generic Manual Triage procedure run. This finishes its work order and sends the terminal message to C&C. It does not authorize skipping an identified repair or establish cancellation as an equivalent validation route. [November 30: confirmed no-remediation procedure guidance](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796091851324739).

**Completed work orders are not reopened.** In the OLOM case, an order was accidentally completed during escalation. Nikunj says Otter has no reopen option and asks whether C&C can create another order for the same repair. After validation failed, a new AI2CO order was created; a completed team-handoff procedure then produced a CHS order while the repair stayed IN_PROGRESS. That CHS Generic Manual Triage order was itself blocked on parts and Nikunj moved it Ready through the API. The earlier 251 AI2CO-order unblock therefore did not prove every later CHS order would avoid the parts check. CHS subsequently reported connectivity resolved, but Bootstrap/revalidation success remained unconfirmed in the handoff. [November 30: no reopen option](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796076102785679); [November 30: AI2CO-to-CHS chain](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796088207596069); [November 30: new CHS order manually unblocked](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796101555536279); [December 1: connectivity resolution report with validation pending](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1796117567076659).

**ORCA access extension is reported deployed.** Weigang says control-plane-config PR 281 was reviewed, merged and deployed to Predev and Production under CHSSW-1004. It admits ORCA calls from new environments. This adds rollout evidence beyond the older PR 266/CHSSW-929 GetWorkOrder change; no requester end-to-end validation is shown. [December 2: PR 281 deployment confirmation](https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1796280664881869).

**Engage Tango: agreed approach, implementation still pending.** The December 2 notes say existing contracts stay unchanged: Otter passes a summary and optional Object Storage location to C&C for reassessment. Tango/Penguin hydration should use current context and job history. CHS selects AI2CO in the procedure, while the internal engagement returns to Tango. Direct AI2CO work orders suggested by Tango must stay distinct from an engagement initiated from a non-AI2CO order, so the route does not loop indefinitely. Abdullah must rebase/merge/deploy the C&C PR and verify Object Storage propagation; Nikunj owns Otter trigger/loop handling tracked as ticket 884 in the notes, and Vitaliy owns hydration work. The ticket prefix is not explicit in these notes. No coordinated deployed acceptance is shown. [December 2 Engage Tango meeting notes, emailed by a participant](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHeyAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Validation is still the proof of repair.** The walkthrough uses a link fault with a GNMI dependency: Tango/CHS actions may fix the dependency while the original test still fails. C&C then repeats triage using the same repair ID with a new version and may create another work order. Burninator must rerun the original test and report through lifecycle APIs before a passing outcome is established. The AI notes use state names loosely; they do not define a new authoritative transition table or Kafka schema. Free-text CHS summaries also remain an input-quality limit. [December 2 Engage Tango meeting notes, emailed by a participant](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHeyAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 2 GoBig functionality walkthrough: project portions of Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHewAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 30, 2026: incremental update

Review date: November 30. New operational discussions: November 28–30; the failed completion event is dated November 27. Older thread evidence is labeled as a reread. Source-reported checks were not independently repeated.

**251 work orders are source-confirmed Ready.** CHSSW-225 tracks Generic Manual Triage orders unexpectedly Blocked / Pending Part(s), while RMC execution eligibility was READY and no replacement requirement had been identified. Javier describes changing the parts-check behavior so AI2CO orders are not blocked on parts. On November 29 he reports the orders Ready, and Darsh independently confirms all 251 from the operator side. This is evidence that the affected cohort was unblocked, not verification of a universal rule for every team or confirmation that physical spares exist. [November 29: AI2CO parts-block change described](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795972907062229); [November 29: 251 work orders confirmed Ready](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795984617899849).

**Ready means executable work, not repaired hardware.** Darsh explicitly clarifies that Ready is an Otter task status. AI2CO can execute the assigned procedure, take required action or complete with the appropriate team-handoff outcome. It does not mean trays/GPUs are bootstrapped or ready to bootstrap. Nikunj says Generic Manual Triage can engage CHS after the work order reaches Ready; actual completion of the OLOM connectivity handoff is not shown. [November 29: Ready is Otter task status](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795984829009689); [November 28: Generic Manual Triage can engage CHS](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795904127757859).

**Unanswered workflow questions remain questions.** Darsh asks whether an order with no required manual action should be Finished, and whether cancellation triggers the same Burninator validation path as normal completion. The reviewed thread does not settle either question. Do not turn the question into an instruction to finish without remediation or to cancel as a substitute for validation. [November 28: no-action completion and cancellation questions remain open](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795905185850929).

**Earlier PSU case clarified by the reread thread.** Scott and David report coordinating the CHSSW-214 work-order unblock; Greg reports reseating the PSU cable, completing the Otter workflow and seeing the ILOM fault clear. This adds source-reported procedure completion to the prior hardware-recovery evidence. It does not confirm a general software fix or downstream C&C validation/closure. [E6 coordination thread, reread November 30](https://oracle.enterprise.slack.com/archives/C0C5H94G725/p1795547788659529).

### November 28, 2026: incremental update

Review date: November 28. Operational events: November 26–28. Reporting guide: November 25, version 5. Source-reported checks were not independently repeated.

**Rack 2621 PSU recovery has a narrower scope than Otter closure.** The November 27 handoff reports power-cable reseating cleared the PSU fault and ILOM checks showed the host healthy. This supersedes the prior hardware-fault status. It does not establish a CHSSW-214 code fix, operator-access restoration, accepted Otter procedure completion, or completed C&C repair validation. [November 27: PSU recovery and outstanding cabling](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795800468821559).

**Documented Predev integration, read November 28.** The November 25 version 5 guide describes read-only GET /20180828/workOrders on the Predev Otter API in us-ashburn-1, using the operator's authorized OCI security-token session. API region is independent of WorkOrder site. Response records are in data.items; follow the opc-next-page header as the next request's page parameter, retaining other filters. The guide uses limit=1000 and sortBy=timeCreated, sortOrder=DESC. No report query or authentication was executed in this update.

**Count rules and safeguards.** Created omits isActiveOnly so finished/canceled orders remain eligible, counts distinct workOrderId, and filters createdAt locally. Finished uses state=Finished, not status, then filters stateUpdatedAt locally. The documented list contract has no server-side date-range or aggregate count. Team/site API filters are substring matches, so consumers enforce exact assignedTeam/siteRef matches. Apply inclusive start and exclusive end in the agreed timezone; America/Chicago in the October example is not an approved universal reporting timezone.

**Limits on interpretation.** Current assignment and current Finished state exclude historical team attribution and later-reopened orders. Pagination is not an atomic snapshot. Missing dates make coverage incomplete; API errors must stop reporting rather than become zero counts. The guide reports November 25 Predev verification at 73 created and nine currently Finished for October across all locations, with zero missing dates. These are historical source-reported results, not fresh counts or tests run here. CHSSW-947 date filters/finishedAt and reporting approval remain unconfirmed. The Production guide retrieval failed, so no Production endpoint or current count is inferred. [Predev Created and Resolved WorkOrder Counts, version 5](https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22765868175).

### November 26, 2026: incremental update

Review date: November 26. Events are from November 24–26. Source-reported tests, releases and meeting plans were not independently repeated. The reporting-document version is identified separately.

**Live PSU blocker.** The November 26 handoff says rack 2621 remains Pending Part(s), with CHSSW-214 named for a confirmed Otter issue. Scott's access renewal is pending and David has the work order open, ready for a coordinated start. Himanshu is coordinating. No stable In Progress transition, completed procedure or successful downstream validation is shown; do not interpret access renewal as a code fix.

**Reporting API request.** Darsh created CHSSW-947 for creation/finish date filters and a dedicated finish timestamp. The current reporting document uses distinct WorkOrders currently assigned to AI2CO, createdAt for Created, and Finished plus stateUpdatedAt for Resolved. It plans finishedAt once available and a review after API delivery. These are interim reporting definitions, not guaranteed historical team attribution or a verified finish-time contract. The document has separate Predev and Production guides, which were linked but not read in this update.

**Comments and workflow modeling.** The stakeholder summary targets repair comments in Otter UI for early next week, without confirmed rollout. The rack-level progression construct spanning trays, switches and cable cartridges is still a design discussion. Ashish is investigating the failed-part RMA/on-site procedure. Existing ORCA deployment progress does not close these separate workflow issues, and no new passing second-Tango-engagement test is supplied.

**Sources:** [November 26, 9:27 a.m. PST: E6, PSU and Vera handoff](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795714039278329>); [November 26: RoT links up; burn-in still pending](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795685982603029>); [November 24: GoBig reporting page and CHSSW-947 created](<https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1795592420694679>); [GoBig Delivery Reporting, version 14, read November 26](<https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22766458861>); [November 24 Repair V2 stakeholder review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh4AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 24, 2026: incremental update

Review date: November 24. Events are from November 21–24. Meeting summaries and source-reported deployments/tests are attributed evidence, not independently repeated validation.

**ORCA rollout now reported.** Weigang confirms PR 266 deployed to Production on November 23. Manvitha's preceding message says she will validate once it is live; no completed validation reply is present. CHSSW-929 therefore has reported deployment progress, not an established successful onsite repair workflow. PR 268 later receives an approval reaction, but its content and deployment are not established and it is not assumed equivalent to PR 266.

**SCU is still a readiness question.** Zhicheng asks whether SCU has an Otter procedure and onboarded Tango runbooks. Mayank references Tony Sampige's email about runbooks and diagnostic-log access. No answer establishes registration, paging or completed SCU execution. Preserve the prior procedure/version, team, part-availability and terminal-event acceptance gaps.

**Operator access remains independent.** The ingestion channel shares the Production Otter work-order entry point alongside Repair V2 and Ticket Wizard. Some IDC participants still lack Repair V2 onboarding/access. Portal availability and an API allowlist release do not substitute for authorized operator access or a passing full repair trace.

**Sources:** [November 23: Otter PR 266 reported deployed to Production](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795452410498849>); [November 23: SCU Tango/Otter onboarding still being checked](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795476245378249>); [November 23 operator entry points](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795426714797539>); [November 22: IDC Repair V2 onboarding incomplete](<https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795420202454509>).

### November 21, 2026: incremental update

Review date: November 21. Events are from November 20–21. Meeting summaries are AI-generated; tests, releases and plans are attributed to their sources and were not independently repeated.

**ORCA integration is tracked.** Manvitha created CHSSW-929 for ORCA GetWorkOrder access in Otter PreDev and Production and linked control-plane-config PR 266. Nikunj asks that external API infrastructure changes be tracked through CHSSW for assignment and coordinated deployment. SJC validation results are mentioned in the ticket, but the test details and successful access in both target environments were not reviewed. Manvitha is a request/validation contact; Nikunj coordinates the Otter change process, not a verified complete ownership roster.

**Procedure selection fix remains a PR.** Mayank traced the broken demo procedure title to retrieved memory from another workflow, rather than the pinned runbook explicitly naming it. Sindhu revised PR 78 to select Generic Manual Triage for inconclusive CT assessment and route pre-handover to AI2CO, post-handover to CPVTier1. This is case/runbook-specific, not a universal Otter assignment policy. Merge and retest are unconfirmed.

**Procedure-change restriction clarified.** Nikunj says the tested procedure executed and was canceled, so Otter disallows changing it. The earlier tester account differed. Neither account establishes a completed post-repair validation. The separate Jira review describes service-team investigation occurring before Otter work-order creation; it does not prove Engage Tango next actions are implemented.

**Sources:** [November 20: CHSSW-929 tracks ORCA GetWorkOrder access](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795243000032409>); [November 20: wrong procedure title came from retrieved memory](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795208413764919>); [November 20: routing PR revised for pre/post-handover teams](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795210350952049>); [November 20: executed/canceled procedure cannot be changed in this case](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795236866578689>); [November 20 NMC/Burninator Jira integration review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwSAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 20, 2026: incremental update

Review date: November 20. Events are from November 19–20; source times are retained where material. Meeting summaries are AI-generated and reported tests were not independently repeated.

**Procedure selection remains a blocker.** Nikunj identified Tango selecting a broken CPVTier1 demo procedure and requested a Generic Manual Triage mapping. A fresh order could not change procedure and became blocked. Nikunj said part availability is checked by part number and identified the procedure/team combination as incorrect. For the intended VR CT replacement case, CHS must be paired with the VR CT replacement procedure. This is case-specific guidance, not a universal assignment rule. No completed post-repair validation is established.

**Ocean paging integration is reported available.** Zhicheng linked the Repair V2/Otter guide. Brian confirmed routing/setup instructions and a video demonstration, said the integration was tested with the Otter team, and noted SCU coordination. Operations teams still need the applicable routing rules and escalation-policy configuration. Successful paging for every team and region was not validated here.

**Completion and environment gaps.** The stakeholder summary reports an intermittent issue where a next action closes but the work order remains open. The team is investigating, with a week-end fix target. Another test mocked Otter success on C&C to continue downstream validation; this is not live end-to-end acceptance. The summary also flags missing pre/post-handover distinction in work orders and procedure-ID differences across environments. Feature-flag ID overrides were described as a plan, not a verified contract.

**Additional dependencies.** RMA and onsite flow still need whitelisting and cross-region API access. Generic Link Repair post-handover testing is deferred to the following week. Mayank proposes retaining service-team escalations inside Otter work orders/C&C next actions rather than adopting Jira as the final flow. Engage Tango remains planned, with no new implementation confirmation.

**Sources:** [November 19: broken demo procedure mapping identified](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795140429549239>); [November 19: part availability and procedure/team mismatch](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795145243310619>); [November 19: Ocean routing setup and reported testing](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795132142285669>); [November 19 Repair V2 stakeholder review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwNAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 19: Otter/C&C next-action route proposed instead of Jira](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795110062283329>).

### November 19, 2026: incremental update

Events below are from November 18–19. Meeting summaries are AI-generated and source-reported tests were not independently repeated.

**Engage Tango requirement has an Otter story.** Darsh created CHSSW-884 alongside C&C BESA-31329 and Tango TANGO-981. The requested mapping sends escalations from any team through Tango before creating an AI2CO work order. The review calls for Engage Tango next-action support first and a second-engagement C&C/Tango contract. This does not prove automatic reassessment is available.

**Contract questions remain.** The review identifies structured work-order context versus free-text comments, repeated escalation loops, latency, pass-through and incomplete CHS evidence as design concerns. A repair can contain several work orders over its lifecycle. The walkthrough is inconsistent about one active work order per repair versus per team, so no concurrency rule is adopted.

**State and completion defects.** CHSSW-860 tracks status details not consumed in status history. CHSSW-891 tracks Next Action with Close Run failing to finalize the work order. BESA-31321 is the related physical-access issue. Nikunj clarified that blocked-state enforcement was disabled in Predev to allow procedure testing; Production will not permit the same execution. These reports do not close the prior creation-acknowledgement or post-repair validation gaps.

**Sources:** [November 18 Slack: three escalation stories created](<https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1795053522101979>); [November 18 email: proposed AI2CO escalation scope](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQRxYsAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 escalation-flow review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpaAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 repair-flow walkthrough: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpZAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 Slack: physical access, status detail and close-run defects](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795049770752389>); [November 18 Slack: Predev blocked-state bypass differs from Production](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795051480522039>).

### November 18, 2026: incremental update

New source evidence from November 17–18. Reported tests and recovery are attributed to source authors; no project-system actions were performed in this review.

Creation-acknowledgement failures recurred in November 17 testing. Do not treat the earlier one-repair success as general recovery. C&C cancellation changes are being rolled out/reviewed, while older affected work needs manual reconciliation and a successful downstream terminal transition must still be verified.

The November 17 follow-up still asks for the C&C-blocked work order to be completed so the validation phase can run. The November 18 continuation discussion still asks how to operate without Engage Tango. These are open workflow gaps, not new implemented features.

**Sources:** [November 17: missing Otter creation acknowledgement recurs](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794941133923959>); [November 17–18: cancellation workaround release and manual reconciliation](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1793654706479429>); [November 17: blocked validation-test follow-up](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794948882976499>); [November 18: Engage Tango workaround still requested](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794998073928899>).

### November 17, 2026: incremental update

New evidence from November 14–17. Slack statements and emailed portfolio content are distinguished from Zoom AI meeting summaries. Source-reported tests were not independently rerun.

- **Procedure owner and execution team differ:** Nikunj’s review says the authoring team should own the missing-BMC-IP procedure while CHS executes it. Authors should specify applicable custody, physical-access and sanitization eligibility, and name an actionable escalation team. Taranjeet submitted a draft; approval is not established.
- **Demo procedure is not a Production procedure:** Nikunj identifies the CPVTier1 NextStep demo procedure as unmaintained and recommends Generic Manual Triage instead. Generic Manual Triage can be assigned to a selected team; the AI2CO NVSwitch fallback instruction is a particular workflow choice.
- **C&C block behavior:** blocked work orders cannot start a guided procedure. CHSSW-861 tracks a clearer message, not evidence that the underlying block should be bypassed.
- **Cancellation caveat:** new creation acknowledgement is confirmed, but an old work order marked Finished may still lack its terminal event. Dev was reported stable for testing on November 15; that statement is not a Production readiness claim.

**Sources:** [November 16: procedure ownership and eligibility review](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794893577313949>); [November 16: replace obsolete demo procedure](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794873946901379>); [November 16: NVSwitch routing instructions](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794887182772839>); [November 16: C&C-blocked work order and CHSSW-861](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794855559251559>); [November 14–15: created event recorded; old terminal-event caveat](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794673915989589>).

#### Overview context retained from the prior review

**Procedure model, reviewed November 17:** procedure ownership and execution team are distinct. The authoring team owns the cited draft; CHS executes it. Name eligibility requirements and escalation teams explicitly. Use maintained Generic Manual Triage rather than the obsolete CPVTier1 demo procedure. [November 16: procedure ownership and eligibility review](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794893577313949>); [November 16: replace obsolete demo procedure](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794873946901379>).

### November 14, 2026: incremental update

- CHSSW-165 addresses missing position_id in work-order created/terminal responses. A fix is reported in predev, with one subsequent successful cancellation. Older repairs remain unresolved.
- Nikunj clarifies that directly changing procedure assignment does not immediately notify C&C; terminal and timeline messages carry details. The thread raises, but does not resolve, whether eligibility is rechecked before that change. Treat this as an open control question.
- Next Action cannot engage NMC. Nikunj identifies NMC as a service team rather than an operations team in this routing model. The proposed CHS-to-NMC missing-BMC-IP workflow needs an explicit supported integration path.
- Otter for RMC training is now available through Oracle Learning, with an overview guide and training recording shared for GoBig operators. Resources are linked below; the recording was not reviewed.

**Training:** [Otter training recording](<https://otube.oracle.com/media/Otter+Training+Overview+for+V2+Go+Big/1_tw94wu2v/422967572>); [Repair V2 and Otter Overview Guide](<https://confluence.oraclecorp.com/confluence/display/CHS/Repair+V2+and+Otter+Overview+Guide>).

**Sources:** [November 13–14: CHSSW-165 cancellation thread](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794559020295089>); [November 13: changing a procedure does not immediately notify C&C](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794598760979839>); [November 13: Next Action cannot engage NMC](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794633155357959>); [November 13: Otter training and overview guide](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1794597524626569>).

### November 12, 2026: initial research snapshot

Initial findings, risks, open questions and source links. Newer entries supersede older status where they differ; stable project explanations have moved to the overview above.

#### Environment and operational risks

- November 10: Otter advised Gamma for preproduction testing because Beta pointed to a development instance. Verify environment mapping again before testing.
- November 12: a conditional work-order assignment with a fresh ETag returned HTTP 400 and left the work order unassigned. The rejected field was still under investigation.
- The Tango-to-C&C eligibility contract failed in a November 12 HOST_LINK_REPAIR test. This prevented Otter work-order creation despite successful assessment.
- New routing-team enums require contract updates and matching client versions; one team’s update alone is insufficient.

#### Ownership and open questions

Source contacts: Nikunj Desai, Brian Shook, Javier de Paula, and William Yoon. NRE/NHI must identify the network runbook owner and registration responsibility. Confirm procedure version lifecycle, validation rules, assignment eligibility, cancellation behavior, and supported follow-up actions.

#### Evidence

- [November 10: inventory compatibility and C&C blocked state](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794332266974239>)
- [November 6–10: procedure continuation and Tango reassessment](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1793988204034739>)
- [November 10: Otter preproduction environment clarification](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794339808625269>)
- [November 12: Otter assignment API rejection](<https://oracle.enterprise.slack.com/archives/C0BK67TT202/p1794504803068249>)
- [November 12: failed Tango → C&C → Otter handoff](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794509255789039>)
- [September 28: proposed network-device repair integration](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1790639226941289>)
- [October 22: protobuf and CloudEvents contract references](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1792703216979039>)

---

Facts are attributed to source discussions and labeled meeting-summary evidence. Inferences and recommendations are labeled. Reported tests are tests described by source authors; no project systems or deployments were tested in this review. Follow the checkpoint in the index for updates.
