---
title: "Beacon Telemetry Collection Engine"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-24"
modified: "2026-11-24"
source_review_date: "2026-11-24"
research_checkpoint: "KB-2026-11-24-01"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Beacon Telemetry Collection Engine

> [!info] Evidence limits
> Based on a source-authored deployment announcement. Code, interface specifications and deployment systems were not independently inspected.

## Project overview

### Purpose and scope

Beacon is identified as the Telemetry Collection Engine in the November 23 Hub deployment announcement. This article documents the evidenced release architecture. Its collection protocols, data model, retention, consumers and runtime topology were not reviewed.

### Features

- Separate image and Helm-chart build/publish when Beacon changes.
- Dedicated Shepherd deployment target and independent artifact versions.
- Same codebase as the Hub monolith and Exec Services API.

### People and responsibilities

| Person/team | Evidence-supported role |
| --- | --- |
| Gowtham Behara | Implemented/announced the build and deployment separation. This does not establish formal service ownership. |
| Service owner and on-call | Not established by the reviewed evidence. |

### Architecture and integrations

Shared Hub codebase → affected-service CI selection → Beacon image and Helm chart → Beacon Shepherd target → environment deployment. The announcement says Terraform compares versions referenced by the selected target; the full artifact catalog may still be visible without causing other service diffs. A monolith-only release retains existing Beacon versions. Exact target names, manifests, trust/network boundaries and telemetry interfaces are unreviewed.

### ROMA and GoBig role

Beacon is part of the Operations Hub service set. **Inference:** independent rollout can shorten telemetry-fix delivery and avoid waiting for monolith releases. The source reports Production Abilene, but does not establish deployment in every GoBig tenancy or prove downstream dashboard correctness.

Related: [[Knowledge Base/Operations Hub and Dashboards/Operations Hub and Dashboards|Operations Hub and Dashboards]], [[Knowledge Base/DevOps Portal Migration/DevOps Portal Migration|DevOps Portal Migration]].

## Changes, newest first

### November 24, 2026: initial research snapshot

Gowtham reports the release-lifecycle split complete and both Beacon/Exec Services API dedicated phases successful in Production Abilene, with 12/12 replicas ready. Beacon's cited PR build and rollout were about 11 minutes each. These are reported samples, not service guarantees or independently repeated tests.

**Source:** [November 23: Beacon and Exec Services API independent releases](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795478073679019>).
