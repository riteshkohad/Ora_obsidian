---
title: "Repair V2 C&C - FRMS"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-11-19"
source_review_date: "2026-11-19"
research_checkpoint: "KB-2026-11-19-01"
source_html: "03-repair-v2-cnc.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Repair V2 C&C / FRMS: repair lifecycle orchestration

> [!info] Source coverage
> Working knowledge base | Source review: November 19, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

## Project overview

Purpose, features and people, followed by architecture and delivery context. Based on evidence reviewed through November 19, 2026. Feature descriptions do not imply Production readiness.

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

The November 18 requirement covers escalations from any team that would create an AI2CO work order. C&C must coordinate Engage Tango next actions and a second-engagement contract with Tango, then Otter maps the escalation accordingly. BESA-31329, TANGO-981 and CHSSW-884 track the work. Initial assessment, human procedure completion and second assessment are distinct transitions. Payload fields, idempotency, loop limits and failure handling are not yet verified.

### Contracts and observability

Integration references identify protobuf schemas, CloudEvents `Any proto_data`, and correlation guidance using `inreplyto`. A source example queries `/20261012/internal/events`. Repair intake examples use `/20261012/internal/repairs`. These are dated internal examples, not a verified current API contract.

Timeline updates travel through Kafka to FRMS event storage and then event-history consumers. A 200 response from event history does not prove that every published update was ingested.

### ROMA and GoBig role

ROMA migration requires preserving diagnostic evidence and operational history from OTS. GoBig depends on coordinated automation, human escalation, and validation across new hardware and workflows. Integration correctness determines whether a completed Tango job actually advances repair delivery.

[[#Changes, newest first|See dated changes and their source links below.]]

### Current project context

**Reviewed November 19, 2026:** Engage Tango second-assessment work now has cross-team stories. FRMS fallback mitigation is reported in SJC preproduction, with a merged Tango default-timeout change still awaiting confirmed deployment. New status-history and work-order completion defects are tracked. GoBig reporting design is under review.

[[#November 19, 2026: incremental update|Read the latest changes and source links below.]]

## Changes, newest first

Dates below are knowledge-base review dates. Event dates remain in the text and source links. Future updates belong above the prior entry.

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
