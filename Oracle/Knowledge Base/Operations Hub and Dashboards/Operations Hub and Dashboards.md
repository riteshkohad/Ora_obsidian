---
title: "Operations Hub and Dashboards"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-12-03"
source_review_date: "2026-12-03"
research_checkpoint: "KB-2026-12-03-01"
source_html: "05-operations-dashboard.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Operations Hub and dashboards: delivery visibility

> [!info] Source coverage
> Working knowledge base | Source review: December 3, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

## Project overview

Purpose, features and people, followed by architecture and delivery context. Based on evidence reviewed through December 3, 2026. Feature descriptions do not imply Production readiness.

### Purpose and boundaries

The Operations Hub and dashboards provide delivery visibility, repair/health views, and navigation to operator tools. They are consumers of delivery data and service integrations. They should not be treated as proof that underlying ingestion or repair operations succeeded.

### Features and scope

- Delivery progress, repair/health views and operator navigation.
- GDY hall/platform exports with Vera / E6 selection; current E6 scope includes both compute and gateway racks.
- Reported 15-minute exports to Object Storage, backend validation and separate Redis caches.
- UI selection by hall/platform with isolated metrics; a local Object Storage test reports two E6 compute and one gateway rack, with full Production validation still unverified.

### People and responsibilities

These are people identified in the reviewed sources. Contributor or contact status does not establish formal ownership. Unconfirmed owners remain marked.

| Person or team | Role supported by the evidence |
| --- | --- |
| Darsh Parikh | GDY export, storage and IAM work, AI2CO-1620. |
| Sreeram Kollu | GDY backend ingestion and dashboard/UI integration, AI2CO-1621. |
| MuthuKutti Raja Selvakumar; Himanshu Anil Joshi | Dashboard architecture and integration contacts. |
| Pratima Yadav | Bounce-report analysis and timeout/cron remediation follow-up in the November 16–17 AI summaries. |

### Backend and reporting dependencies

The November 20 design-review invitation proposes ROMA, GoBig and HPC backend/data tenancies behind a shared DevOps Portal frontend. Himanshu, Roman, Nikhil and Pratima are involved in migration coordination; exact network, data and operational ownership boundaries require design review. CP reporting separately needs sourced Tango/Ticket Wizard counts and reconciled populations; raw record counts do not prove correct metrics.

### ROMA and GoBig delivery

ROMA delivery, post-handover, and network queues were present in dashboard comparisons. GoBig adds site/hall visibility and repair health to support capacity delivery. The November 6 thread challenged a readiness statement because GDY was absent from the ingestion dashboard. The November 12 work split documents planned integration, not completed onboarding.

[[#Changes, newest first|See dated changes and their source links below.]]

### Current data and separation boundaries

Cache preservation outside the backend lifecycle is assigned work, not verified delivered. The discussed four-pod split and December handover/removal timing are proposals with unclear final scope. Interim reporting now uses current Otter WorkOrder APIs; full automation depends on CHSSW-947. The independent Beacon/Exec Services API release split remains separate from tenancy/cache migration.

### Current architecture and integration details

**Existing architecture, based on a directly read design/source review.** Factory API → scheduled VM collector/exporter → completed Object Storage publication → separately scheduled Kubernetes importer → ADB → Manufacturing API → shared attempt-history UI. The document says this current-flow explanation comes from checked-out source/configuration, not live deployment inspection. Collection and import are separate jobs. The checked-out Abilene import schedule is five minutes; an older README says ten, while the VM main collection interval is unverified. Neither is a runtime freshness guarantee. [Manufacturing Data Flow and GoBig L10/L11 History Architecture, v7](https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22824808725).

**Evidence and storage boundaries.** Publications include manifest/checksum/site/source identity and required parent references. The importer validates them and commits atomically, retaining prior reports if required input is missing or corrupt. ADB objects include TOUCHSTONE_IMPORTS (publication metadata), TOUCHSTONE_RUNS (observed run versions), TOUCHSTONE_RESPONSES (source evidence), TOUCHSTONE_REPORTS (normalized reports), and SOURCE_HEADS replay progress where enabled. Distinct run IDs preserve failed and later passed attempts. Retained observations do not prove complete lifetime history. The browser reads the backend and never calls the factory directly. [Manufacturing Data Flow and GoBig L10/L11 History Architecture, v7](https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22824808725).

**Existing APIs have limits.** GET /api/gobig/manufacturing/L10/attempts serves tray/device serials; L11/attempts serves rack serials. Requests include exact serial/site/level context and Manufacturing authorization. date/end are validated and echoed, but the documented reader returns all retained observed runs rather than filtering attempt rows by those dates. Omitting site currently defaults to Texas; it does not discover the factory. Quanta documentation supports L10 only; do not promise Quanta L11. Cache, import, source-observation and run-update timestamps are different clocks. [Manufacturing Data Flow and GoBig L10/L11 History Architecture, v7](https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22824808725).

**Planned GoBig L10/L11 integration.** AI2CO-2165 adds rack L11 history and AI2CO-2156 adds tray L10 history inside the current GoBig context. Extend the existing endpoints with an explicit automatic-site mode, joining TOUCHSTONE_RUNS to TOUCHSTONE_IMPORTS on IMPORT_ID within permitted source/site pairs. One site reuses the scoped reader, several sites return authorized choices, and no observation stays distinct from permission/source failure. Keep explicit-site callers compatible. UI must validate serial/level/resolved site, ignore late responses, preserve rack/phase context and reuse the shared history component. Manufacturing access remains required even for GoBig users. Backend extension precedes UI rollout. [Manufacturing Data Flow and GoBig L10/L11 History Architecture, v7](https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22824808725).

**What has and has not been verified.** The v7 document reports December 3 read-only Production lookup/explicit-site API checks on one rack (19 attempts) and one tray (two), both Ingrasys-TX; Quanta had no observed attempts for those samples. Those source-reported checks validate two examples. The automatic-site API and GoBig entry points remain unimplemented in the document. We ran no database/API checks in this KB update. The document's earlier broad no-live-inspection statement needs to be read with its later, narrowly scoped sample-verification section. [Manufacturing Data Flow and GoBig L10/L11 History Architecture, v7](https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22824808725).

### Current project context

**Reviewed December 3, 2026:** GoBig readiness has a named epic with URL, settings, repair, phase/date and manufacturing-history requirements. Active/open counts and blocked-rack thresholds remain disputed. Export documentation is updated; live job logic did not change. Bouncer freshness and cursor issues remain separate acceptance gaps.

[[#December 3, 2026: incremental update|Read the latest changes and sources below.]]

## Changes, newest first

Dates below are knowledge-base review dates. Event dates remain in the text and source links. Future updates belong above the prior entry.

### December 3, 2026: incremental update

Review date: December 3. New source events: November 30–December 3. Earlier events are labeled. Meeting summaries can misname services or compress state transitions; source-reported tests were not repeated here.

**GoBig dashboard readiness now has explicit scope.** Darsh created AI2CO-2157 and related stories for shareable hall/platform URLs (2158), Settings parity (2159), repair details with retained rack context (2160), phase/rack visual and status consistency (2161), meaningful phase completion dates (2164), L11 rack history (2165) and L10 tray history (2156). Mockups define placement/interaction and should reuse Hub/ROMA controls. These are requirements, not delivered features. The walkthrough targets tested-tool readiness and a possible operations handoff by mid-January; receiving-team/date approval is still to be confirmed. [December 1: readiness epic and stories](https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1796190351451409); [December 2 GoBig functionality walkthrough: project portions of Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHewAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Repair counts and blocked-rack thresholds need clear definitions.** Yassine reports 359 Open Repair Orders versus 739 phase Open repairs: the code descriptions distinguish active states from broader non-terminal repairs, while Pavan also cites data-hall versus phase scope. Relabeling/info help is proposed, but the final common definition is unresolved. Jihane questions a blocked-rack threshold of at least three CT repairs versus the stated requirement of at least two CT repairs and one NVSwitch repair; no changed predicate or accepted retest is shown. This can misdirect operator priorities. [December 2: active/open and scope mismatch](https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1796226375866209); [December 2: scope explanation and label suggestion](https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1796228529724079); [December 3: blocked-rack predicate question](https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1796303217982959).

**Export inventory and UI work have narrow status.** Darsh reports seven enabled exports and one disabled smoke-test job across six database connections, documented in merged backend PR 111. He explicitly says no live job logic/schedule changed. The linked full export page could not be retrieved here, so exact SQL/object paths were not independently read. A dedicated completed-handover card is in backend PR 122/UI PR 95 for review. Planned platform displays are 11 Vera phases and five E6 phases; no deployed view acceptance is shown. [December 1: export inventory report](https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1796164478684779); [December 1: documentation-only PR 111](https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1796164366655709); [December 3: handover-card review request](https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1796309341680129); [December 1 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAaiyCFAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Week-to-date bounce is an event ratio.** The December 2 email reports 161 unique bounced tickets, 173 returns and 412 AI handoffs: 173/412 = 42.0%. Do not divide the unique-ticket count by the handoff count and call it the same metric. Highest-volume examples include ps_run_pwr_fault_other (18 unique, 18/32 returns/handoffs), network_boot_failure (10 unique, 14/35), backend_hca_repeated_link_flap (10 unique, 12/37) and unclassified (8 unique, 10/10). The email asks for owners/corrective actions and a 20% target; the December 3 summary says that timing is unlikely. No achieved improvement is established. [December 2 week-to-date bounce-rate email](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGEQ%2FAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 3 ROMA daily sync: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcnzABAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Coverage cohorts must be reconciled.** The December 1 email reports 860/1,856 unassisted (46.34%): missing runbook coverage contributes 288 misses, missing signatures 176, and remaining categories 396. The first two account for 53.95% of misses. The earlier weekly KPI email reports 1,061 Tango-assisted out of the same 1,856 created, or 57.2%; subtracting 860 from 1,856 instead gives 996 assisted. The 65-ticket difference is unresolved. Cohort/time/assistance definitions need reconciliation before publishing a combined trend. The weekly email also reports 1,774 resolved, mean TTR 20.5h and created/resolved 1.05, as historical source-reported figures, not fresh counts from this update. [December 1 ROMA coverage-gap email](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAaivJXAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 30 ROMA weekly project email](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAaivJBAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Freshness is an active risk.** The December 2 daily sync reports the rolling seven-day Bouncer chart still ending at November 30. A separate Asgard summary describes a duplicate cursor-close fix tested locally with Production ADB, ready for merge. These may affect different paths; do not assume one fixed the other. No deployed refresh/reconciliation proves the chart current. [December 2 ROMA daily sync: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHesAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 2 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHeuAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Reliability remains open on newer agent versions.** Javier reports Ticket Wizard Web disconnects in HUB-10229 on December 2 with agent 1.3.42/cloud 1.0.502, including WebSocket 1011 keepalive timeout/internal-error messages. An earlier HUB-10227 report describes saved-progress reconnect loops and inability to append screenshots after feedback creation. Neither has a source-confirmed fix in the reviewed channel. These reports do not identify a network/server root cause. [December 2: HUB-10229 disconnect log](https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1796234311593349); [November 30: HUB-10227 reconnect report](https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1796064220583229).

**Approval-result ambiguity is a separate defect report.** Javier says version 1.3.40 recorded rejected by user when he did not reject the action, with delayed/missing approval UI also described. Roman asks Roopa to investigate. The returned tool text does not establish that the operator refused, and no Jira command completion is proven by a failed approval result. No resolution was found. [November 30: disputed approval result](https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1796064555794619); [November 30: investigation requested](https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1796076824094819).

**Monitoring implementation.** Sai’s alarm stories 1638/1636 still require local testing in the summaries. Do not mark pod/queue alarms deployed from a task or proposed test. Cache preservation and the earlier December transition scope still lack new acceptance evidence. [December 1 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAaiyCFAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 2 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHeuAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 26, 2026: incremental update

Review date: November 26. Events are from November 24–26. Source-reported tests, releases and meeting plans were not independently repeated. The reporting-document version is identified separately.

**Cache fix is still work in progress.** Sreeram describes 5–10 minute refresh interruptions after deployments and is assigned cache preservation outside the backend lifecycle; Darsh requests the same for GoBig. The standup discusses separate Ticket Wizard backend, dashboard backend, Redis and common logging/authentication pods. No implementation/retest confirms that topology is live. Avoid turning an architecture discussion into a verified deployed layout.

**Transition dates are tentative.** The AI summary mentions removing/replacing a dashboard after a December 18/19 handover while retaining Ticket Wizard, and warns a larger redesign could push completion past Christmas. Exact application scope, approved plan, retention settings and cutover date are unclear. Do not schedule or declare decommissioning from this summary.

**Monitoring requirements now have specifics.** Sai describes a proposed alarm for two consecutive pod restarts within ten minutes, plus a queue/data-source alarm for failed/partial refresh or inaccessibility over thirty minutes. The same discussion uses different descriptions of the queue trigger, so exact evaluation logic and acceptance need review. These are task requirements, not deployed alerts. No destructive alarm testing was performed.

**Reporting and build boundaries.** GoBig Delivery Reporting now has a documented manual Otter method and CHSSW-947 dependency, but no accepted new dashboard values. Nikhil reports commits on GoBig backend PR 3 not triggering CI; Pavan reports another case where a new commit triggered a build. Root cause is unconfirmed, and his OCI explanation is speculation. The repository link shows development work, not a successful release.

**Sources:** [November 24 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh3AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [GoBig Delivery Reporting, version 14, read November 26](<https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22766458861>); [November 24: GoBig reporting page and CHSSW-947 created](<https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1795592420694679>); [November 24: GoBig backend commits not triggering CI](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795539719113709>); [November 24: new commit triggered a build in another case](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795540405571119>).

### November 24, 2026: incremental update

Review date: November 24. Events are from November 21–24. Meeting summaries and source-reported deployments/tests are attributed evidence, not independently repeated validation.

**Cache topology explains a concrete failure mode.** Sreeram says ROMA Redis runs inside the backend pod, so deployments reset its local cache. During rebuild, rack phases/repair data may look incomplete or incorrect. He asks releasers to notify the operations channel before deployments. Pavan proposes removing the Redis artifact from the release list and says another Shepherd change reintroduced it. No completed infrastructure correction is shown. This is a ROMA deployment finding, not proof all GoBig cache instances share the same topology.

**Reported recovery is narrower than data acceptance.** The November 23 meeting reports an incorrect all-management-ready rack distribution, then Pratima sees the view loading correctly. Lifecycle-repair refresh/source ages and a large CP created-ticket jump still need investigation. The summary is uncertain about the exact snapshot mechanism; use the Slack cache explanation rather than inventing a second RADIUS subsystem. Pratima is to confirm data and share the collection method with Roman/Sreeram/Darsh. No accepted KPI reconciliation is supplied.

**Deployment lifecycle split is reported complete.** Gowtham separates Beacon (Telemetry Collection Engine) and Exec Services API from the monolith's build/release lifecycle while keeping all three in one codebase. CI publishes affected service image/chart artifacts; Shepherd uses dedicated targets, with independently selected versions. He reports both dedicated phases succeeded in Production Abilene with 12/12 replicas ready. The build/deploy-time samples are observations, not SLAs. See [[Knowledge Base/Beacon Telemetry Collection Engine/Beacon Telemetry Collection Engine|Beacon]] and [[Knowledge Base/Exec Services API/Exec Services API|Exec Services API]].

**LSE and pipeline scope.** The LSE stop flow is reported live, but `/lse-alarms` returns invalid-hall 409s for post-handover lookups. All 96 sampled jobs reportedly chose continue; Iliass says conditional enrichment is not supported in the current policy. The Asgard summary also calls for platform-dependent pipeline-phase display. Backend-tenancy migration and fresh end-to-end data remain distinct acceptance items.

**Sources:** [November 23: ROMA backend deployment resets local Redis cache](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795478764163039>); [November 23 dashboard and CP data review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh0AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 23: Beacon and Exec Services API independent releases](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795478073679019>); [November 22: LSE stop flow reported live](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795375166920589>); [November 23: LSE API 409s with continue fallback](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795473710495389>); [November 24: enrichment also runs for post-handover tickets](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795516862255159>); [November 23 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwhxAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 21, 2026: incremental update

Review date: November 21. Events are from November 20–21. Meeting summaries are AI-generated; tests, releases and plans are attributed to their sources and were not independently repeated.

**Migration target clarified by the invitation.** The infrastructure design review proposes moving Hub backend services and supporting data into ROMA, GoBig and HPC tenancies while retaining DevOps Portal as the common frontend. Network/access requirements, operational ownership and next steps are review topics, not approved outcomes. The Asgard AI summary gives inconsistent placement descriptions, so the exact tenancy and DB model must come from the reviewed design. Nikhil/Pratima continue dev/preproduction setup, DB planning and a milestone tracker. No cutover is confirmed.

**LSE interface tested initially.** Mahesh reports verified RMC Tango ABL-to-OpsHub ABL access and tool-call response enrichment of the Tango job payload. The initial pause case worked. Iliass must still make final changes and enable the feature in Abilene Production. No full rollout or automatic-unblock acceptance is shown.

**Ingestion does not prove dashboard freshness.** Hajar's November 20 E6 ingestion/bootstrapping update supersedes the earlier not-started snapshot. No source demonstrates new GoBig records in the dashboard or resolution of ROMA 22.3 staleness. CP sync still needs dependable created/resolved counts from Tango and Ticket Wizard, with Darsh coordinating Himanshu and Roman's team. A zero-incident/improved-metrics statement lacks a verified population/window and is not adopted as an accepted result.

**Release notices remain incomplete evidence.** November 20 roll-forward notices name backend PRs 22/53 and a Main release. They request completion acknowledgements; the retrieved channel provides no completed rollout or data reconciliation. The cited Hub design document was linked but not retrieved.

**Sources:** [November 20 Hub infrastructure design-review invitation](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hQtAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwQAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20 ROMA post-handover standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwOAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20: initial LSE pause test works; final enablement pending](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795196402002259>); [November 20, 10:27 a.m. PST: E6 ingestion started; Burninator bootstrapping](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795199250046309>); [November 20 GoBig CP sync: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hQxAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20: dashboard channel release-start notice](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795222943455199>).

### November 20, 2026: incremental update

Review date: November 20. Events are from November 19–20; source times are retained where material. Meeting summaries are AI-generated and reported tests were not independently repeated.

**ROMA dashboard data is stale.** Jihane reported on November 19 that the operations dashboard was not refreshing 22.3 data and was unusable for rack-progress tracking. She requested a context meeting with Pavan, Himanshu and Roman. No resolved state or reconciled data sample is shown. Do not infer current rack progress from that stale view.

**Empty GoBig Production has a stated cause.** An operator reported Production access working but no data. At 5:59 a.m. PST on November 20, Himanshu said GoBig ingestion had not started in Production. This is an as-of statement, not proof of the eventual November 20 start or a canceled delivery target. The preproduction denial is a separate access issue requiring a use case before privileges are selected.

**Backend and normalization progress are source reports.** The ROMA standup describes query/OTS-normalizer optimization and backend separation for GoBig, ROMA and Commercial, with Nikhil and Pratima to review architecture and transition with Ritesh. It cites a data-separation rationale, but no policy text or approved security architecture was reviewed. Do not treat that rationale as a verified Oracle policy. The reported same-day normalization target is not proof the historical backlog completed.

**Release-start evidence remains limited.** A November 19 backend PR 27 roll-forward notice asks for a completion reply; no completion or validation outcome is supplied. Darsh separately reports an operational-dashboard change completed in the Asgard summary, but its transcribed change identifier and relation to the stale 22.3 view are unverified. Earlier ConfigMap and data-quality issues are not closed by these notices.

**Sources:** [November 19: ROMA 22.3 dashboard stale](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795098525247049>); [November 20, 5:59 a.m. PST: Production ingestion had not started](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795183165118529>); [November 20: preproduction access depends on use case](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795184107674809>); [November 19 ROMA post-handover standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpdAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 19: backend PR 27 roll-forward notice](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795098600751559>); [November 19 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpfAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 19, 2026: incremental update

Events below are from November 18–19. Meeting summaries are AI-generated and source-reported tests were not independently repeated.

**Dashboard progress and backend plan.** Darsh reported GDY/E6 gateway integration work completed in the November 18 standup. This strengthens the integration report but does not establish independent Production acceptance. Himanshu described a backend migration plan separating Commercial workloads into an HPC tenancy and GoBig workloads into a GoBig tenancy, with prioritization involving Muthu and Oleksii. The move is not reported complete.

**Deployment reliability.** Gowtham reported Production ConfigMaps at 49/49 capacity and directed the team to avoid testing/validation resources in Production. Pavan reported a manually mounted configuration prevented the backend pods from taking a new deployment. The discussion proposed cleanup and cluster management, but no verified cleanup outcome is shown. Roman was added to the default reviewers for the rmc-shepherd master branch; review/approval ability was still being checked.

**CP reporting is a data-quality dependency.** Pratima is assigned cron-failure repair, normalization optimization, pre/post-handover separation and exact metric calculations, with Ritesh coordinating. The AI summary mixes fetched, normalized and visible record counts. It supplies no validated completion forecast or throughput. Friday implementation and a Monday manual fallback are targets, not completed delivery. Hajar still described manual weekly GoBig CP reporting and reconciliation with Roman's team. Ritesh's CP-sync email separately calls for validating ROMA and GoBig data.

**LSE stop remains partial.** Iliass reported OpsHub integration complete, while the Tango MCP server still needs Production deployment and testing. A completed Hub component does not make the end-to-end kill switch ready. Reporting-source design is also being reconsidered after the canceled Repair-data meeting; see [[Knowledge Base/Executive Reporting and GoBig Metrics/Executive Reporting and GoBig Metrics|Executive Reporting and GoBig Metrics]].

**Sources:** [November 18 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpXAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 Slack: Production ConfigMap capacity and deployment blockage](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795028245278019>); [November 18 Slack: Roman added as default Shepherd reviewer](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795043975576709>); [November 18 ROMA post-handover standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpWAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 email: ROMA and GoBig CP data validation](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQR0y3AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 16 kill-switch thread, reread November 19](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794866290641709>); [November 18 email: reporting design changed and meeting canceled](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQR0y7AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 18, 2026: incremental update

New source evidence from November 17–18. Reported tests and recovery are attributed to source authors; no project-system actions were performed in this review.

**E6 scope changed:** Burninator confirms compute and gateway racks both go through Bootstrap and burn-in. Backend PR #49 and UI PR #45 implement Vera/E6 selection with E6 covering both rack types. Darsh reports a successful manual export, all six datasets validated, and local end-to-end testing against real Object Storage showing two compute and one gateway rack. This supersedes the earlier gateway exclusion; complete Production validation is not established.

**Shared backend failure:** image 1.0.449 crashed on startup because the GPU collector imported app.ots_data_collector while the deployed API starts under backend.app. Himanshu identified the package mismatch; Darsh later reported all environments healthy after the fix. Database-migration completeness was separately queried and not confirmed by the retrieved thread.

**Bounce report:** the November 17 AI summary reports Production publication but severely incomplete counts due to database timeouts/cron failure. This supersedes the earlier not-yet-published status, not the accuracy gap. The summary’s normalization counts are internally inconsistent and are not adopted.

New API-first executive reporting work is documented in [[Knowledge Base/Executive Reporting and GoBig Metrics/Executive Reporting and GoBig Metrics|Executive Reporting and GoBig Metrics]].

**Sources:** [November 17: Burninator gateway-scope confirmation](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794949323529189>); [November 17: E6 compute/gateway validation](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794958424757819>); [November 17–18: backend startup failure and reported recovery](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794965703672909>); [November 17 bounce-report/SOP discussion: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpTAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 17 executive-metrics meeting: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpUAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 17, 2026: incremental update

New evidence from November 14–17. Slack statements and emailed portfolio content are distinguished from Zoom AI meeting summaries. Source-reported tests were not independently rerun.

**GDY progress, with limited verification:** the November 16 Zoom AI summary reports the cron work displaying E6/device data and the three export feeds connected. This is newer reported progress than the earlier missing-data finding, but the dedicated Inventory thread contains no closure, record-level reconciliation or end-to-end Production evidence. Keep the three-source architecture; validate live data before closing the Inventory gap.

**Bounce reporting:** Pratima described a report of CPVTier1-to-Tango/AI handoffs returned without useful automated action, grouped by error signature to find runbook gaps. Its demo failed and Production deployment remained an action item in the summary. It references November 2–8 and November 9–15 data. Prioritization needs more than bounce rate alone. No unverified coverage-gain percentage is adopted.

**Reporting work:** CP reporting structure, coverage metrics, T2 and Grafana were discussed. The AI summary assigns T2/Grafana work to Iris and reporting work to a person transcribed as Ilias; confirm that identity before formal ownership assignment. The exact metric definitions remain open.

**Sources:** [November 16 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpLAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 16 bounce-report discussion: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpMAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 16 leadership discussion: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpNAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

#### Overview context retained from the prior review

**Current reporting scope, reviewed November 17:** includes GDY hall/platform views, bounce-report analysis by error signature, and proposed CP/coverage metrics. E6 display progress is reported through an AI meeting summary; Production reconciliation and bounce-report deployment remain unverified. Pratima is the source-identified bounce-report contributor; Ritesh requested backlog prioritization. [November 16 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpLAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 16 bounce-report discussion: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpMAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 14, 2026: incremental update

**Reported implementation:** three independent database export jobs → separate Object Storage prefixes → backend ingestion/validation → independent Redis caches → UI source selection. Sources are DH1 Vera, DH1 E6 compute, and DH2 Vera. E6 gateways are explicitly excluded. This replaces the earlier two-hall-only architecture inference.

Darsh reports all three manual exports validated and jobs enabled every 15 minutes. Backend PR #3 covers export generators, SQL and source contracts; Backend PR #5 covers ingestion, validation and caches; UI PR #3 isolates metrics to the selected hall/platform. A November 13 deployment notice describes deploying the merged changes, but does not prove completed Production validation.

**Infrastructure:** bucket and scoped database-write/Hub-read IAM were reportedly created manually. Shepherd PR #2945 needs state adoption before future deployment. A later warning says Production flock compiles must include Shepherd PR #2956/latest commit to avoid reverting required Data Layer app state. Do not treat these as interchangeable changes.

**E6 data blocker:** reported Inventory query results show E6 compute model/position records without linked rack-instance/asset serial records. Fourteen Vera racks exported; E6 compute did not. Darsh is coordinating with Inventory. Export validation does not close missing inventory data.

**Open metrics question:** a November 13 review questions whether the dashboard’s Blocked classification threshold matches actual progression gates. This is not an approved rule change.

**Sources:** [November 13: three export jobs and infrastructure](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794599776533829>); [November 13: GDY application deployment notice](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794604296907969>); [November 12–13: missing E6 Inventory links](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794543738343739>); [November 13: Data Layer deployment dependency](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794623511578329>); [Zoom AI summary received November 13: Asgard standup](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAK6VuQAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

Authoritative design pointer, not retrieved: [GDY architecture and rollout](<https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22623950273>).

### November 12, 2026: initial research snapshot

Initial findings, risks, open questions and source links. Newer entries supersede older status where they differ; stable project explanations have moved to the overview above.

#### GoBig data integration

A November 12 ownership split identifies the GDY onboarding work:

- AI2CO-1620, Darsh Parikh: Object Storage, IAM/connectivity, and per-hall database exports for `gdy1.dh1` and `gdy1.dh2`, with validation and monitoring.
- AI2CO-1621, Sreeram Kollu: configure GDY sources, make required poller changes, integrate repairs/health, and display one selected data hall at a time.

**Architecture inference:** these tasks imply a pipeline from per-hall database exports through Object Storage and backend polling to UI views. Exact formats, schemas, schedules, and failure behavior require code or design review.

Valid empty exports were explicitly acceptable for implementation, so lack of rack data was not considered a blocker for setup. Empty data does not prove that live data ingestion works.

#### Known limitations and risks

- November 5: ROMA-related queues showed six-day-old data in both old and new dashboards. Staleness was observed; a failed cron job was not established.
- November 10: GoBig UI migration was available for review, but Ticket Wizard testing lacked coverage.
- A November 11 PR proposed pausing Tango from the Ops Hub. A review request is not evidence that this control is deployed.

#### Contacts and recommended specification

Contacts include MuthuKutti Raja Selvakumar, Himanshu Anil Joshi, Darsh Parikh, and Sreeram Kollu. Confirm source ownership separately from UI/backend ownership.

**Recommendation:** document a data contract with source timestamp, last successful export/import, freshness threshold, empty versus failed state, hall selection, reconciliation totals, and alert ownership. Require a live GDY export-to-UI trace before closing readiness.

#### Evidence

- [November 12: GDY dashboard work and ownership](<https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1794473033469599>)
- [November 5: portal parity review](<https://oracle.enterprise.slack.com/archives/C0CE5HRKCMD/p1793889296609279>)
- [November 10: GoBig UI migration and missing test coverage](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794332105514739>)

---

Facts are attributed to source discussions and labeled meeting-summary evidence. Inferences and recommendations are labeled. Reported tests are tests described by source authors; no project systems or deployments were tested in this review. Follow the checkpoint in the index for updates.
