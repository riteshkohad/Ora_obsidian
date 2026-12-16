---
title: Confirm OpsHub backend separation and transition plan with Nikhil and Pratima
status: open
priority: by-chatgpt
scheduled: 2026-11-20
dateCreated: 2026-11-20T09:03:38-06:00
dateModified: 2026-11-20T09:03:38-06:00
tags:
  - task
  - chatgpt
contexts:
  - DevOps
projects:
  - "[[Knowledge Base/Operations Hub and Dashboards/Operations Hub and Dashboards]]"
id: 11a79f24-179a-4c2a-bb87-62a74a4af71c
createdBy: ChatGPT
sourceMeetingDate: 2026-11-19
sourceDailyNote: "[[2026-11-19]]"
---

- Ritesh requested a review of the high-level OpsHub backend separation and transition plan with Nikhil and Pratima.
- Nikhil owned arranging a November 19 1:00-1:30 PM meeting. Confirm whether it occurred and capture decisions; do not arrange a duplicate meeting if already held. The summary does not provide a timezone.
- Clarify workstream/data boundaries, architecture, migration phases, owners, risks, fallback, and the transition path. The meeting's stated data-separation requirement has not been independently verified as Oracle policy.
- This is a personal review follow-up inferred from Ritesh's explicit request. Nikhil/Pratima own implementation and scheduling dependencies.
- Suggested review November 20. No source delivery deadline was specified; no due date invented.
- No meeting, permissions, application, or operational change has been performed by this workflow.
- Source: [November 19 Roma stand-up](https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpdAAA%3D&exvsurl=1&viewmodel=ReadMessageItem).
- [[2026-11-19]]

<!-- chatgpt-review-2026-11-22 -->
- November 20: Nikhil and Pratima own dev/pre-prod setup, database migration planning and a milestone tracker. Ingestion was unconfirmed. Himanshu separately described tenancy/code separation in Asgard; reconcile the designs and architecture-review outcome rather than assume approval.
- Source: [November 20 Zoom summary](https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwOAAA%3D&exvsurl=1&viewmodel=ReadMessageItem)

<!-- chatgpt-review-2026-11-24 -->
- November 23: Nikhil reported dev ready and pre-prod work in progress; deployment completion unverified. Pratima owns the milestone tracker and adding ETA values. Reuse this existing architecture/transition review; no new production approval inferred.
- Source: [November 23 Zoom summary](https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwhwAAA%3D&exvsurl=1&viewmodel=ReadMessageItem)

<!-- chatgpt-review-2026-11-25 -->
- November 24: schedule architecture/stabilization sessions with Nikhil; he owns sharing updated diagrams and roadmap. Dev/pre-prod setup reported ready, integration/testing and production planning remain. Reuse this review; no production readiness inferred.
- Source: [November 24 Zoom summary](https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh5AAA%3D&exvsurl=1&viewmodel=ReadMessageItem)

<!-- chatgpt-context-2026-12-10 -->
- Source follow-up, December 9: December 9 Asgard: Himanshu owns sending the high-level environment-segregation architecture; Darsh owns sharing related design/metric details. Review these as inputs to the existing architecture/transition discussion. Neither source delivery nor architecture approval is verified.
- Source: [Meeting summary email](https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAgpGDfAAA%3D&exvsurl=1&viewmodel=ReadMessageItem)
- [[Daily Notes/2026/12-December/2026-12-09]]

<!-- chatgpt-context-2026-12-11 -->
- Source follow-up, December10: December 10 migration follow-up involves Nikhil because of existing system knowledge, with Sai operational coverage and Himanshu/Darsh handoff. The summary conflicts on Nikhil's primary-versus-backup role; confirm scope explicitly. Darsh owns repository-sync guidance; code/infra display fixes and UI approval remain source-reported dependencies, not verified release readiness.
- Source: [Meeting summary email](https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAgpGDnAAA%3D&exvsurl=1&viewmodel=ReadMessageItem)
- [[Daily Notes/2026/12-December/2026-12-10]]

<!-- chatgpt-context-2026-12-16 -->
- Source follow-up: December 15 Asgard reports code awaiting pre-production deployment/verification with Kiran and stale or random GoBig completion/handover/L4 dates. Confirm data sources, joins, date definitions and owners before claiming readiness or migration completion. Dashboard settings and runbook updates are separate team dependencies.
- Source: [Meeting summary email](https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAjaJtKAAA%3D&exvsurl=1&viewmodel=ReadMessageItem)
- [[Daily Notes/2026/12-December/2026-12-15]]
