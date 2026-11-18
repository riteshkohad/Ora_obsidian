---
title: "Warminator"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-11-18"
source_review_date: "2026-11-18"
research_checkpoint: "KB-2026-11-18-01"
source_html: "08-warminator.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Warminator: post-handover diagnostics integration

> [!info] Source coverage
> Working knowledge base | Source review: November 18, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

## Project overview

Purpose, features and people, followed by architecture and delivery context. Based on evidence reviewed through November 18, 2026. Feature descriptions do not imply Production readiness.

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

### Current project context

**Reviewed November 18, 2026:** A post-handover validation test is still waiting on an Otter work order. No new Warminator defect or completed downstream test is established. [November 17: blocked validation-test follow-up](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794948882976499>).

## Changes, newest first

Dates below are knowledge-base review dates. Event dates remain in the text and source links. Future updates belong above the prior entry.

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
