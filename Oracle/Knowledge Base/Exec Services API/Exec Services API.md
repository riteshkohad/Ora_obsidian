---
title: "Exec Services API"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-24"
modified: "2026-11-24"
source_review_date: "2026-11-24"
research_checkpoint: "KB-2026-11-24-01"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Exec Services API

> [!info] Evidence limits
> Based on a source-authored deployment announcement. Code, interface specifications and deployment systems were not independently inspected.

## Project overview

### Purpose and scope

Exec Services API is named as a separately released Hub service in the November 23 deployment announcement. Its endpoint catalog, business operations, consumers and exact relationship to executive reporting were not provided. Do not infer that this is the GoBig metrics API solely from its name.

### Features

- Independent image/Helm-chart CI selection and publishing.
- Dedicated Shepherd target with versions independent of the monolith.
- Shared source codebase with Beacon and the Hub monolith.

### People and responsibilities

| Person/team | Evidence-supported role |
| --- | --- |
| Gowtham Behara | Implemented/announced the build and deployment separation. This does not establish formal service ownership. |
| Service owner and on-call | Not established by the reviewed evidence. |

### Architecture and integrations

Shared Hub codebase → changed-service build → API image and Helm chart → dedicated Shepherd target → environment rollout. Selecting only this target compares its referenced artifact versions, not every visible catalog entry. Beacon and API targets can be selected together if a coordinated release is needed. Endpoint/authentication/data contracts and tenant routing remain unreviewed.

### ROMA and GoBig role

This service belongs to the Hub release architecture used in the ROMA/GoBig tooling context. **Inference:** independent release can reduce coordination delay for API fixes. The reported deployment is Production Abilene; no universal tenant rollout or accepted executive-reporting pipeline is established.

Related: [[Knowledge Base/Operations Hub and Dashboards/Operations Hub and Dashboards|Operations Hub and Dashboards]], [[Knowledge Base/DevOps Portal Migration/DevOps Portal Migration|DevOps Portal Migration]].

## Changes, newest first

### November 24, 2026: initial research snapshot

Gowtham reports successful dedicated Production Abilene phases with 12/12 replicas ready for the two split services. The API sample was about 11 minutes for PR validation build and six minutes for Production rollout. The monolith remains in the same codebase with a separate build/deploy lifecycle. These observations do not define an SLA or validate API functionality.

**Source:** [November 23: Beacon and Exec Services API independent releases](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795478073679019>).
