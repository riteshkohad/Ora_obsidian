---
title: "Multi-node Repair Automation"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-20"
modified: "2026-11-24"
source_review_date: "2026-11-24"
research_checkpoint: "KB-2026-11-24-01"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Multi-node Repair Automation

> [!info] Evidence limits
> This is a working name for a workstream described in the November 19 Asgard summary. The summary calls the project “RTMS,” but its official identity and relationship to FRMS are unconfirmed. This note does not establish a separate deployed service.

## Project overview

### Purpose and features

Develop agent runbooks for multi-node repair scenarios. The reviewed summary identifies two related stories but supplies no ticket IDs. The initial task was to obtain the correct SOP and understand repair-order and test-code inputs. A later summary reports a multi-node runbook in validation; its identity and relation to this initial workstream remain unconfirmed.

### People and responsibilities

| Person/team | Evidence-supported role |
| --- | --- |
| Mohamed El Fadili | Working on the agent runbook and asked to clarify the required inputs before proceeding. |
| Darsh Parikh | Coordinates follow-up and directs questions to Krishna and the multi-node team. |
| Krishna / multi-node team | Requested source of SOP, repair-order and test error-code details. Exact identity and accountable service owner need confirmation. |

### Architecture and integrations

**Proposed working sequence:** multi-node test failure and its code/label → identified repair-order scenario → approved SOP → agent-runbook implementation and validation. This sequence is an inference from the requested clarifications, not a reviewed deployed contract.

The available runbook was described as insufficient. Message formats, node correlation, failure aggregation, triggering service, execution limits, Tango job contracts, C&C/Otter handoffs and validation criteria were not supplied. Do not assume the existing single-node workflow can be reused unchanged.

### ROMA and GoBig role

The work was discussed in the GoBig standup, so it is a GoBig automation dependency. Exact hardware scope and launch gate are not established. No ROMA implementation or shared contract was confirmed. Related context: [[Knowledge Base/Tango/Tango|Tango]] and [[Knowledge Base/Repair V2 C&C - FRMS/Repair V2 C&C - FRMS|Repair V2 C&C / FRMS]].

### Current project context

**Reviewed November 24, 2026:** The November 23 standup reports a multi-node runbook in validation and awaiting release. Its exact identity, relationship to the earlier RTMS transcription and accountable owner still need confirmation. No deployed multi-node contract or complete end-to-end test is established.

[[#November 24, 2026: incremental update|Read the latest changes and source links below.]]

## Changes, newest first

### November 24, 2026: incremental update

Review date: November 24. Events are from November 21–24. Meeting summaries and source-reported deployments/tests are attributed evidence, not independently repeated validation.

**Progress reported, identity still uncertain.** Sreeram's November 23 update describes a multi-node runbook in validation pending release. The summary transcribes its qualifier as “Nikhil,” but that is insufficient to establish the author, owner or exact story. It may relate to the prior workstream, but that relationship is not proven.

**Specification gaps remain.** No node-correlation payload, aggregation rule, approved SOP, repair-order contract, retry budget or release result was supplied. Keep the earlier Mohamed/Krishna input-clarification dependency visible until ticket links and ownership establish which work is validated. Do not convert “in validation” into Production availability.

**Sources:** [November 23 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwhxAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 20, 2026: initial research snapshot

The November 19 summary reports Mohamed working on the agent runbook, with Darsh directing him to request the correct SOP, repair-order type and test error-code/label generation details from Krishna's team. Implementation readiness is not established. Confirm the official project identity, story links, approved SOP and accountable owners before expanding this into a specification.

**Source:** [November 19 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpfAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).
