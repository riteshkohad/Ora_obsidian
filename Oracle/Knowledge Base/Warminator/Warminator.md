---
title: "Warminator"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-12-03"
source_review_date: "2026-12-03"
research_checkpoint: "KB-2026-12-03-01"
source_html: "08-warminator.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Warminator: post-handover diagnostics integration

> [!info] Source coverage
> Working knowledge base | Source review: December 3, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

## Project overview

Purpose, features and people, followed by architecture and delivery context. Based on evidence reviewed through December 3, 2026. Feature descriptions do not imply Production readiness.

### Purpose and scope

The reviewed sources place Warminator in a post-handover HOST_LINK_REPAIR path. It runs `PRE_REPAIR_DIAGNOSTICS` before FRMS requests Tango assessment. Broader service scope and internal implementation were not available.

### Features and scope

- Pre-repair diagnostics in the cited post-handover HOST_LINK_REPAIR flow.
- Runs after Inventory validation and before Tango assessment.
- Routing depends on handover data; Inventory and FRMS test fixtures must agree.
- Broader diagnostic scope and service internals remain unverified.

### People and responsibilities

These are people identified in the reviewed sources. Contributor or contact status does not establish formal ownership. Unconfirmed owners remain marked.

| Person or team | Role supported by the evidence |
| --- | --- |
| Darsh Parikh | Coordinates the cited integration test. |
| Varun Hegde; Himanish Pathak; Osamah Anwar | FRMS contacts for the diagnostics-to-assessment flow. |
| Warminator service owner | Not established by the reviewed evidence. |

### Integration sequence

1. Create repair and enter ACCEPTED.
2. Complete Inventory validation and preparation.
3. Invoke Warminator pre-repair diagnostics.
4. On successful diagnostics, FRMS requests Tango REPAIR_ASSESSMENT.
5. Tango assesses the issue and returns its result/recommendation.

This is the expected sequence stated in the November 2 testing thread. The same thread reports a repair stuck awaiting Inventory validation, so it is not evidence of a completed end-to-end test.

### Routing prerequisite

Another November 2 thread reports that a null handover timestamp selects the pre-handover runbook; testing post-handover requires a non-null timestamp. Inventory clarified that handover time is maintained at rack level. This is important for test planning: devices in the same rack cannot be assumed to have independently editable handover state.

### ROMA and GoBig role

For post-handover repairs, diagnostics provide evidence before Tango triage. The reviewed GoBig/V2 test discussions establish an integration dependency but do not establish universal applicability to all ROMA or GoBig repair categories.

[[#Changes, newest first|See dated changes and their source links below.]]

### Clarified job naming and operator evidence

In the reviewed C&C/BM test, the confirmed pre-repair job is `PRE_REPAIR_DIAGNOSTICS`, mapped by BM to `RMA_DIAGNOSTICS`. The November 19 clarification supersedes the earlier pre-validation wording for this case. Ticket Wizard's described post-handover view groups Warminator evidence by error signature. A full deployed API contract remains unreviewed.

### Current project context

**Reviewed December 3, 2026:** Rack-frame/cable-cartridge support and pre-handover validation runbooks still need an ETA in the December 1 review. Missing Inventory fixtures remain a separate test dependency. New Warminator evidence can affect Tango selection without proving a repair passes validation.

[[#December 3, 2026: incremental update|Read the latest changes and sources below.]]

## Changes, newest first

Dates below are knowledge-base review dates. Event dates remain in the text and source links. Future updates belong above the prior entry.

### December 3, 2026: incremental update

Review date: December 3. New source events: November 30–December 3. Earlier events are labeled. Meeting summaries can misname services or compress state transitions; source-reported tests were not repeated here.

**Validation coverage remains open.** Priya is to share the rack-frame/cable-cartridge proposal with the validation team and obtain Yan’s ETA/runbook for pre-handover support. Max/Eric must supply test-lab Inventory data. The AI summary varies the service name, so it does not establish a new endpoint or changed ownership beyond the known validation dependency. Device/link flows described as nearly complete are not accepted passes. [December 1 Repair V2 stakeholder review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAaiyCGAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Diagnostic evidence is not remediation acceptance.** The December 2 Tango investigation shows newer Warminator PCIe findings taking precedence over the original ticket signature, followed by runbook applicability failure. That is a routing/input-contract problem, not proof Warminator diagnostics or the eventual repair succeeded. [December 2 evidence-driven routing case](https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1796259600412889).

**Lifecycle boundary.** The Engage Tango walkthrough reiterates rerunning the original test and continuing the same repair ID with a new version after failed validation. It is a design discussion, not a newly verified Warminator transport/schema. [December 2 Engage Tango meeting notes, emailed by a participant](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHeyAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 26, 2026: incremental update

Review date: November 26. Events are from November 24–26. Source-reported tests, releases and meeting plans were not independently repeated. The reporting-document version is identified separately.

**NVSwitch validation remains in progress.** Suman's November 24 update describes a dependency and planned changes to enable end-to-end NVSwitch flow testing in preproduction by the following day. The summary transcribes the service name inconsistently, but the Warminator validation context is explicit elsewhere. No completed deployment or passing validation trace is supplied.

**Broader repair support needs separate dates.** Cable-cartridge changes are described as simpler while rack-frame support requires more work and a timeline from Yan. Missing Inventory test data separately blocks repair creation for those types. Those are distinct service/test dependencies and do not imply Warminator itself owns the Inventory blocker.

**Acceptance evidence is still limited.** The meeting asks for a device producing a successful validation result and discusses constructing a successful test case. No fabricated or mock success is counted as a real repaired-device validation. Keep PRE_REPAIR_DIAGNOSTICS separate from post-repair validation, with no new API contract inferred.

**Sources:** [November 24 Repair V2 stakeholder review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh4AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 20, 2026: incremental update

Review date: November 20. Events are from November 19–20; source times are retained where material. Meeting summaries are AI-generated and reported tests were not independently repeated.

**Correction to earlier naming.** The November 19 follow-up explicitly asks whether the prior pre-repair validation wording meant `PRE_REPAIR_DIAGNOSTICS`, noting that the BM test maps it to `RMA_DIAGNOSTICS`. Himanish confirms `PRE_REPAIR_DIAGNOSTICS`. This supersedes treating `PRE_REPAIR_VALIDATION` as a confirmed current V2 job name in that comparison. It does not establish additional Warminator APIs or erase the distinction from `POST_REPAIR_VALIDATION`.

**Operator evidence.** The Ticket Wizard walkthrough groups post-handover tickets by error signature using Warminator tests. Preserve the signature and diagnostic evidence across the handoff; exact input/output schemas and coverage remain unverified.

**Validation remains incomplete.** The Otter test still encounters broken procedure mapping, part availability and a procedure/team mismatch. The stakeholder summary reports a mocked Otter success used to continue a downstream test. Neither constitutes a successful live diagnostics-to-repair-to-post-validation trace. Krishna is named in the stakeholder summary as a Warminator/runbook coordination contact; service ownership is not established by that mention.

**Sources:** [November 19: PRE_REPAIR_DIAGNOSTICS naming clarified](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795128165980359>); [November 19 Tango migration and Ticket Wizard walkthrough: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpgAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 19: broken demo procedure mapping identified](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795140429549239>); [November 19: part availability and procedure/team mismatch](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1795145243310619>); [November 19 Repair V2 stakeholder review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwNAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 18, 2026: incremental update

New source evidence from November 17–18. Reported tests and recovery are attributed to source authors; no project-system actions were performed in this review.

The post-handover validation test remained blocked behind an Otter work order on November 17. The source says completing the work order should allow C&C to create a validation probe; it does not confirm that the probe ran or passed. Do not confuse this downstream validation dependency with a diagnosed Warminator failure.

**Sources:** [November 17: blocked validation-test follow-up](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794948882976499>).

### November 17, 2026: incremental update

New evidence from November 14–17. Slack statements and emailed portfolio content are distinguished from Zoom AI meeting summaries. Source-reported tests were not independently rerun.

The November 16 probe discussion reports Kafka PRE_REPAIR_DIAGNOSTICS validated. In the separate comparison of legacy probes, PRE_REPAIR_VALIDATION and POST_REPAIR_VALIDATION are supported, two credential/account probes were historical no-ops, and COMPUTE_TRAY_INDICATOR_LIGHT is out of scope. Do not conflate diagnostics with validation or infer additional Warminator APIs.

A separate work order could not start because C&C had blocked it, preventing completion of a POST_REPAIR_VALIDATION test. This confirms a downstream test dependency, not a Warminator failure or completed repair trace.

**Sources:** [November 16: probe-scope clarification](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794851289066019>); [November 16: C&C-blocked work order and CHSSW-861](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794855559251559>).

#### Overview context retained from the prior review

**Scope clarification, reviewed November 17:** the source reports Kafka PRE_REPAIR_DIAGNOSTICS validated and separately clarifies legacy validation-probe support. This does not establish a full completed repair/validation trace. [November 16: probe-scope clarification](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794851289066019>); [November 16: C&C-blocked work order and CHSSW-861](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794855559251559>).

### November 14, 2026: incremental update

A November 13 preproduction test illustrates why authoritative data matters. C&C saw a handover timestamp edited in FRMS and ran Warminator diagnostics, while Tango queried Inventory, saw null, and chose AI2CO fallback. Mayank confirms Inventory API is authoritative for Tango.

This test-only modification does not establish a Production replication defect. For post-handover acceptance tests, align Inventory and repair fixtures and capture the same handover context through diagnostics and Tango routing. A successful diagnostics stage does not prove correct downstream ownership.

**Sources:** [November 13: Inventory is Tango’s authoritative source](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794592655381319>).

### November 12, 2026: initial research snapshot

Initial findings, risks, open questions and source links. Newer entries supersede older status where they differ; stable project explanations have moved to the overview above.

#### Contacts, unknowns, and acceptance evidence

Darsh Parikh coordinated the cited test with FRMS contacts Varun Hegde, Himanish Pathak, and Osamah Anwar, plus Inventory contacts. The reviewed evidence does not establish Warminator’s accountable service owner.

Obtain diagnostic request/result schemas, ownership, timeout/retry handling, failed-diagnostics routing, and validation responsibilities. Require a complete post-handover trace with Inventory completion and a subsequent Tango job, rather than a repair accepted response alone.

#### Evidence

- [November 2: expected post-handover diagnostics flow](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1793665002148159>)
- [November 2: handover timestamp and rack-level scope](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1793651414591499>)

---

Facts are attributed to source discussions and labeled meeting-summary evidence. Inferences and recommendations are labeled. Reported tests are tests described by source authors; no project systems or deployments were tested in this review. Follow the checkpoint in the index for updates.
