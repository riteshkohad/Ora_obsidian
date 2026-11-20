---
title: "Bootstrap Manager and L1 Rule Engine"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-11-20"
source_review_date: "2026-11-20"
research_checkpoint: "KB-2026-11-20-01"
source_html: "12-bootstrap-l1.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Bootstrap Manager and L1 rule engine

> [!info] Source coverage
> Working knowledge base | Source review: November 20, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

## Project overview

Purpose, features and people, followed by architecture and delivery context. Based on evidence reviewed through November 20, 2026. Feature descriptions do not imply Production readiness.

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

**Reviewed November 20, 2026:** A C&C/BM test explicitly maps PRE_REPAIR_DIAGNOSTICS to RMA_DIAGNOSTICS. This is a repair diagnostics mapping, separate from L1 test-remediation rules. No new L1 limits or deployed implementation are established.

[[#November 20, 2026: incremental update|Read the latest changes and source links below.]]

## Changes, newest first

Dates below are knowledge-base review dates. Event dates remain in the text and source links. Future updates belong above the prior entry.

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
