---
title: "Tango"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-11-18"
source_review_date: "2026-11-18"
research_checkpoint: "KB-2026-11-18-01"
source_html: "01-tango.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Tango: automated assessment and runbooks

> [!info] Source coverage
> Working knowledge base | Source review: November 18, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

## Project overview

Purpose, features and people, followed by architecture and delivery context. Based on evidence reviewed through November 18, 2026. Feature descriptions do not imply Production readiness.

### Purpose and scope

Tango performs automated repair assessment and executes runbook operations. In the existing ROMA workflow it records operations, including component changes, as OTS comments. GoBig integrates Tango with Repair V2 through asynchronous job requests, results, and timeline events. These are reported integration behaviors, not an independently verified specification.

### Features and scope

- Automated repair assessment and runbook execution.
- Repair V2 job requests, results and operator timeline events.
- Inventory-backed routing; coordinated Tango/C&C/Otter contracts.
- SCU error-code runbook coverage is planned; deployment and coverage remain unverified.

### People and responsibilities

These are people identified in the reviewed sources. Contributor or contact status does not establish formal ownership. Unconfirmed owners remain marked.

| Person or team | Role supported by the evidence |
| --- | --- |
| Mayank Jikadara | Tango integration and runbook coordination. |
| Niklas Zwingenberger | Queue-consumption incident investigation. |
| Darsh Parikh; Hajar Belmehdi | AI2CO runbook coordination and tracking. |
| Hesam Fathi Moghadam | Tango readiness and kill-switch release clarification. |
| Taranjeet Singh; Arush Jaiswal | NVSwitch runbook and procedure integration contributors in November 16 discussions. |

### Architecture and integration

1. FRMS requests a Tango assessment over `repair.job.to.tango`. A November 3 example used `ExecuteRequested` with job type `REPAIR_ASSESSMENT`.
2. Tango consumes the request and runs the selected assessment/runbook. The incident discussion identifies Oracle AQ as part of Tango event consumption.
3. Tango returns a result/recommendation over `repair.job.from.tango`. C&C evaluates the recommendation and may engage Otter.
4. Runbooks publish operation updates to `repair.timeline`. FRMS consumes these into event history for operator visibility.

The shared contract repository uses protobuf and a CloudEvents envelope. Exact message fields, authentication, retry guarantees, ordering, and deployed versions require specification review. Do not infer that successful Kafka publication proves successful downstream processing.

### ROMA and GoBig delivery

ROMA runbooks provide an existing automation base. Porting to GoBig requires new hardware tools, complete diagnostic context, Repair V2 contracts, and tested routing. The November 4 DCGM migration request explains that a test name alone is insufficient: description, error output, diagnostics, prior recovery attempts, and rerun history influence scenario selection.

[[#Changes, newest first|See dated changes and their source links below.]]

### Current project context

**Reviewed November 18, 2026:** Authoring refresh is reported recovered; TANGO-962 tracks resilience. TANGO-963 credential configuration still blocks NVSwitch testing. AI2CO/Jira SD is the directed interim service-escalation path. Kill-switch and TANGO-921 closure remain unverified. [November 18: release-refresh recovery and TANGO-962](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794982702001639>); [November 18: NVOS credential-loading block / TANGO-963](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794988061436129>); [November 18: interim service-team routing instruction](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794996719190229>).

## Changes, newest first

Dates below are knowledge-base review dates. Event dates remain in the text and source links. Future updates belong above the prior entry.

### November 18, 2026: incremental update

New source evidence from November 17–18. Reported tests and recovery are attributed to source authors; no project-system actions were performed in this review.

- **Authoring release refresh recovered:** the Test Labs V4 release page served an old cached revision after a Git timeout, blocking activation and NVSwitch testing. Niklas reported recovery after restarting authoring. Incident TANGO-777 and resilience follow-up TANGO-962 are distinct; a permanent fix is not confirmed.
- **NVOS configuration still blocks testing:** a connectivity check stopped before SSH because the configured credential payload lacked its NVOS section. TANGO-963 tracks configuration and an authorized connectivity retest. No credential values or secret locations are reproduced here.
- **Interim service escalation is now directed:** Darsh instructs routing service-team cases back to AI2CO with a timeline message to create a Jira SD ticket for the relevant team. Jira monitoring integration still needs a tracked requirement with Tango/C&C/Otter.
- **Tool readiness:** TANGO-840 and TANGO-527 were again requested before ingestion. The reread kill-switch and TANGO-921 threads contain no new closure.

**Sources:** [November 18: release-refresh recovery and TANGO-962](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794982702001639>); [November 18: NVOS credential-loading block / TANGO-963](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794988061436129>); [November 18: interim service-team routing instruction](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794996719190229>); [November 18: outstanding tools/connectivity](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794997376491679>).

### November 17, 2026: incremental update

New evidence from November 14–17. Slack statements and emailed portfolio content are distinguished from Zoom AI meeting summaries. Source-reported tests were not independently rerun.

- **Kill switch remains unavailable:** on November 16, Hesam said infrastructure and Production releases plus testing were still required. Labels to defer ingestion or disabling one runbook were suggested alternatives, not verified operating controls.
- **Tracker dates are targets:** TANGO-508 post-handover migration had a November 13 target; context-aware matching had November 16; TANGO-688 hold/release had November 18. TANGO-229 is linked for matching. Hesam reported updating the tracker on November 17, but the retrieved thread does not confirm completion or new dates.
- **TANGO-920:** runbook-discovery bug PR is merged, pending deployment. This is separate from TANGO-921 eligibility compatibility, whose tracked thread has no new closure.
- **Credential loading:** an NVSwitch request failed before SSH because the shared loader required an ILOM object. Discussion supports separating NVSwitch and ILOM loading by platform. Implementation and validation remain unconfirmed; E6 connectivity/ILOM tooling still needs an ETA.
- **NVSwitch fallback:** Darsh requested AI2CO as receiving team and `procedureMetadata.team` when Generic Manual Triage is used, plus one final timeline message. A suitable CHS-specific procedure should later route directly to CHS. SOPs, YAML, mocks and tests must be updated together.

**Sources:** [November 16: kill switch not ready](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794866290641709>); [November 16–17: tracker follow-up](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794851359065139>); [TANGO-920: merged, pending deployment](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794536587301849>); [November 16: NVSwitch credential-loader dependency](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794848020227349>); [November 16: E6 connectivity follow-up](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794865585822479>); [November 16: NVSwitch routing instructions](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794887182772839>).

#### Overview context retained from the prior review

**Current operating limits, reviewed November 17:** the kill switch is not established as ready, TANGO-920 is merged but awaiting deployment, and NVSwitch fallback/credential changes are requested. TANGO-921 closure remains unverified. [November 16: kill switch not ready](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794866290641709>); [November 16: NVSwitch routing instructions](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794887182772839>); [TANGO-920: merged, pending deployment](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794536587301849>).

### November 14, 2026: incremental update

- **Eligibility handoff:** FRMS reproduced the string-versus-enum mismatch on November 13. FRMS and Otter reportedly adopted enums under BESA-28915/CHSSW-721; Tango still sends strings for custody and physical_access. Mayank tracks the matching change as TANGO-921. Deployment and successful handoff remain unverified. This supersedes the earlier tentative root-cause wording.
- **Inventory authority:** Mayank confirms Tango uses Inventory API, not FRMS position details. A test that changed only FRMS handover data produced inconsistent routing. This is a test-data consistency lesson, not proof of a production synchronization defect.
- **SCU coverage:** Hajar reports AI2CO-1667 now contains stories for 198 error codes, with AI2CO-1668 for SCU research. Story creation does not establish implemented runbooks.
- **Release dependency:** Jira-related runbook changes depend on an upcoming Tango Production deployment. A HoPS change was reverted after premature merging. Do not infer release activation from merge status.

**Meeting-summary evidence:** November 12–13 summaries report a batch PowerOn tool to reduce per-device execution-limit pressure; cloud-to-Tango agent pairing remains an architecture/backlog issue; LSEC handling needs both Hub deployment and Tango allowlisting. These are AI summaries, not verified implementation contracts.

**Sources:** [November 13: FRMS reproduction and contract diagnosis](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794599676735399>); [November 13: Inventory is Tango’s authoritative source](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794592655381319>); [November 13: 198 SCU error-code stories](<https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1794573090664449>); [November 13: Jira changes require coordinated Tango release](<https://oracle.enterprise.slack.com/archives/C0CB36C2YG6/p1794608554482209>); [Zoom AI summary received November 12: Asgard standup](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAK6VuOAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [Zoom AI summary received November 13: Asgard standup](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAK6VuQAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 12, 2026: initial research snapshot

Initial findings, risks, open questions and source links. Newer entries supersede older status where they differ; stable project explanations have moved to the overview above.

#### Known issues and limits

- November 3: an AQ lock prevented Kafka consumption and UI job visibility. A backend restart mitigated the backlog. TANGO-792 tracked a fix, but permanent deployment was not established by the reviewed evidence.
- November 12: Tango completed HOST_LINK_REPAIR assessment, but C&C rejected eligibility requirements as unrecognized enum values. A schema/version mismatch is the reporter’s diagnosis, not a confirmed root cause.
- TANGO-527: E6 host/ILOM connectivity remains dependent on environment, timing, and infrastructure coordination. The November 12 thread does not establish completion.
- Timeline delivery recovered for one repair after a consumer incident, while other partitions still lacked events. Do not describe the incident as fully resolved.

#### Ownership and management questions

Source-identified contacts: Mayank Jikadara for Tango integration and runbook coordination; Niklas Zwingenberger for the queue incident; Darsh Parikh and Hajar Belmehdi for AI2CO runbook coordination. These contacts do not establish a formal service RACI.

**Recommended acceptance evidence:** one correlated repair ID across request, Tango execution, result, C&C transition, Otter work order, and event-history readback; separate test cases for Vera Rubin and E6, and for pre/post-handover.

#### Evidence

- [October 22: protobuf and CloudEvents contract references](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1792703216979039>)
- [November 3: Tango queue lock incident](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1793695977343999>)
- [November 12: failed Tango → C&C → Otter handoff](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794509255789039>)
- [November 12: E6 connectivity and delivery dependencies](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794477679930229>)
- [November 4: OTS evidence needed for Repair V2 migration](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1793833262989349>)
- [October 23: timeline consumer incident and partial recovery](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1792741459367289>)

---

Facts are attributed to source discussions and labeled meeting-summary evidence. Inferences and recommendations are labeled. Reported tests are tests described by source authors; no project systems or deployments were tested in this review. Follow the checkpoint in the index for updates.
