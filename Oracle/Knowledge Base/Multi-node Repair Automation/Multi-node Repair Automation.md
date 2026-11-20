---
title: "Multi-node Repair Automation"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-20"
modified: "2026-11-20"
source_review_date: "2026-11-20"
research_checkpoint: "KB-2026-11-20-01"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Multi-node Repair Automation

> [!info] Evidence limits
> This is a working name for a workstream described in the November 19 Asgard summary. The summary calls the project “RTMS,” but its official identity and relationship to FRMS are unconfirmed. This note does not establish a separate deployed service.

## Project overview

### Purpose and features

Develop agent runbooks for multi-node repair scenarios. The reviewed summary identifies two related stories but supplies no ticket IDs. The immediate task is to obtain the correct SOP and understand the repair-order type and how test error codes or labels are generated.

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

## Changes, newest first

### November 20, 2026: initial research snapshot

The November 19 summary reports Mohamed working on the agent runbook, with Darsh directing him to request the correct SOP, repair-order type and test error-code/label generation details from Krishna's team. Implementation readiness is not established. Confirm the official project identity, story links, approved SOP and accountable owners before expanding this into a specification.

**Source:** [November 19 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpfAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).
