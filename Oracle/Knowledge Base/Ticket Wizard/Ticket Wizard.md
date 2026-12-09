---
title: "Ticket Wizard"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-12-03"
source_review_date: "2026-12-03"
research_checkpoint: "KB-2026-12-03-01"
source_html: "02-ticket-wizard.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Ticket Wizard: operator workflow and cloud integration

> [!info] Source coverage
> Working knowledge base | Source review: December 3, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

## Project overview

Purpose, features and people, followed by architecture and delivery context. Based on evidence reviewed through December 3, 2026. Feature descriptions do not imply Production readiness.

### Purpose and scope

Ticket Wizard is an operator-facing application used to inspect repairs, comments, and investigations. The sources identify Commercial HPC, BMP, RPR, manufacturing, and GoBig experiences. Their deployment and validation status must be tracked separately.

### Features and scope

- Operator investigations, repair comments and history.
- Reported bulk prechecks/actions and draft runbook creation, followed by administrator review/publication.
- Commercial HPC, BMP, RPR, manufacturing and GoBig experiences.
- Cloud UI/backend with a local agent for applicable workflows.
- Tango model integration and model switching are proposed work, not confirmed deployed features.

### People and responsibilities

These are people identified in the reviewed sources. Contributor or contact status does not establish formal ownership. Unconfirmed owners remain marked.

| Person or team | Role supported by the evidence |
| --- | --- |
| Himanshu Anil Joshi; MuthuKutti Raja Selvakumar | Source-identified Ticket Wizard contacts. |
| Nikhil Mollay; Yasser Lahrach | UI/backend integration and migration discussions. |
| Roman Goncharuk | Rollout and validation coordination in the cited discussions. |

### Architecture and integration

The evidenced architecture has a cloud UI, backend/Operations Hub integration, and a local operator agent for applicable workflows. Agent output references workspace setup, HoPS CLI, allproxy, cloud connectivity, and reconnect behavior. This establishes a hybrid cloud/local boundary, but does not establish the full network protocol or security model.

Repair comments and event history are downstream dependencies. Tango operations that are not persisted by FRMS cannot reliably appear in Ticket Wizard. GoBig portal access also required UI/backend signing changes according to a November 6 review request. The source does not establish that those changes were deployed in every environment.

### ROMA and GoBig delivery

For ROMA, Ticket Wizard supports operator investigations and repair visibility. For GoBig, it provides the operator interface and operational calendar as the team delivers capacity and stabilizes automation. Its value depends on correct repair history, current data, working local agents, and usable authentication.

[[#Changes, newest first|See dated changes and their source links below.]]

### Ticket grouping and operator learning loop

The November 19 walkthrough describes pre-handover grouping by test name with Burninator evidence, and post-handover grouping by error signature with Warminator evidence. It demonstrates bulk prechecks/actions and draft runbook creation from operator actions, followed by administrator review/publication. Exact generated artifacts and enforcement controls remain unverified. Himanshu led the separately shared GoBig training session.

### Current project context

**Reviewed December 3, 2026:** Web/local-agent disconnect and disputed approval-result reports remain unresolved on newer versions. ROMA onboarding and task work continue, without reliability acceptance or a confirmed migration cutover.

[[#December 3, 2026: incremental update|Read the latest changes and sources below.]]

## Changes, newest first

Dates below are knowledge-base review dates. Event dates remain in the text and source links. Future updates belong above the prior entry.

### December 3, 2026: incremental update

Review date: December 3. New source events: November 30–December 3. Earlier events are labeled. Meeting summaries can misname services or compress state transitions; source-reported tests were not repeated here.

**Reliability remains open on newer agent versions.** Javier reports Ticket Wizard Web disconnects in HUB-10229 on December 2 with agent 1.3.42/cloud 1.0.502, including WebSocket 1011 keepalive timeout/internal-error messages. An earlier HUB-10227 report describes saved-progress reconnect loops and inability to append screenshots after feedback creation. Neither has a source-confirmed fix in the reviewed channel. These reports do not identify a network/server root cause. [December 2: HUB-10229 disconnect log](https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1796234311593349); [November 30: HUB-10227 reconnect report](https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1796064220583229).

**Approval-result ambiguity is a separate defect report.** Javier says version 1.3.40 recorded rejected by user when he did not reject the action, with delayed/missing approval UI also described. Roman asks Roopa to investigate. The returned tool text does not establish that the operator refused, and no Jira command completion is proven by a failed approval result. No resolution was found. [November 30: disputed approval result](https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1796064555794619); [November 30: investigation requested](https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1796076824094819).

**Delivery contribution.** The December 3 ROMA summary reports Roman onboarding Adnan through Ticket Wizard and two of four assigned tickets merged. It does not identify those as fixes for the above incidents or establish deployed acceptance. [December 3 ROMA daily sync: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcnzABAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 30, 2026: incremental update

Review date: November 30. New operational discussions: November 28–30; the failed completion event is dated November 27. Older thread evidence is labeled as a reread. Source-reported checks were not independently repeated.

**Project access recovered, long-term reliability remains open.** Arush reports the recurring project-access verification failure blocking VR NVSwitch testing on November 29, then confirms access restored later that evening. Krishna identifies TANGO-854 as the active long-term project-admission recovery work. Pratikshya requests proactive alerting; no deployed alert is confirmed. Separately, Apparao confirms the AI2 Manufacturing Ops project access error is gone on November 30. These are operator-confirmed recoveries for the reported cases, not proof that all access paths or the lasting fix are complete. [November 29: operator confirms Tango project access restored](https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1796016963373519); [November 29: TANGO-854 long-term fix remains active](https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1796017030488049); [November 29: proactive alerting requested](https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1796017346138219); [November 30: Manufacturing Ops project access working](https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1796026908530049).

**Product boundary.** The report was posted in the Ticket Wizard user channel but names Tango project admission. It does not verify a Ticket Wizard code change, local-agent recovery, factory dashboard acceptance or the proposed December transition.

### November 26, 2026: incremental update

Review date: November 26. Events are from November 24–26. Source-reported tests, releases and meeting plans were not independently repeated. The reporting-document version is identified separately.

**Migration scope needs confirmation.** The November 24 discussion proposes a dedicated Ticket Wizard backend among four service/cache pods and says Ticket Wizard remains after a dashboard handover/removal. The December 18/19 dates, exact application scope and retention policy are meeting-summary statements, not approved cutover instructions or confirmed deployment.

**Do not confuse reporting exclusion with product removal.** GoBig Delivery Reporting v14 marks Ticket Wizard assisted percentage and runbook count as not needed in that current GoBig/ROMA leadership table. This does not remove Ticket Wizard investigations, factory Pareto views, local-agent integration or operator workflows. Other metric definitions and reporting applicability still require approval.

**No new reliability closure.** The targeted Ticket Wizard channel has no new matching messages in the reviewed period. Prior MTM, pairing and keepalive gaps therefore remain unclosed. The new Otter report/date-filter and repair-comment work is separate from a passing Ticket Wizard functional test.

**Sources:** [November 24 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh3AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [GoBig Delivery Reporting, version 14, read November 26](<https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22766458861>); [November 24 Repair V2 stakeholder review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh4AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 24, 2026: incremental update

Review date: November 24. Events are from November 21–24. Meeting summaries and source-reported deployments/tests are attributed evidence, not independently repeated validation.

**Pareto V2 compatibility defect.** Sitangshu reports both L10/L11 factory Pareto views failing despite a paired local agent and connected factory checks. Pavan traces this to V2 tables/query changes and site-specific `IGS-l10-pareto`/`QFM-l10-pareto` labels while the frontend still queried `l10-pareto`. Older tickets retain older labels, and L11 coverage also needs checking. Pavan later reports OTS tickets appearing again. This is source-reported recovery, not validation of every old/new label and site combination.

**MTM is a separate unresolved dependency.** Sitangshu then reports the MTM backend unavailable; Pavan points to the MTM team. The Pareto query fix does not close that issue, HUB-10208 keepalive or Tango pairing acceptance.

**Current entry point and cache boundary.** The ingestion channel shares the GoBig Ticket Wizard link alongside Repair V2 and Otter. ROMA Redis/cache reset during backend deployment can temporarily distort rack-phase/repair data; that source explicitly identifies ROMA, so do not automatically apply it to every GoBig instance. The common DevOps Portal and independent service-release targets do not prove fresh data or full migration parity.

**Sources:** [November 23: Pareto V2 label/query mismatch](<https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1795446336374619>); [November 23: OTS tickets showing again in Ticket Wizard](<https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1795448070101869>); [November 23: separate MTM backend still reported unavailable](<https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1795453086290889>); [November 23 operator entry points](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795426714797539>); [November 23: ROMA backend deployment resets local Redis cache](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795478764163039>); [November 23: Beacon and Exec Services API independent releases](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795478073679019>).

### November 21, 2026: incremental update

Review date: November 21. Events are from November 20–21. Meeting summaries are AI-generated; tests, releases and plans are attributed to their sources and were not independently repeated.

**Reporting integration requested.** The November 20 CP sync asks for sourced created/resolved Ticket Wizard and Tango counts so Roman's team can build leadership reporting. Darsh is to align with Himanshu first. Iris may supply Ticket Wizard data, but the summary's name transcription and exact responsibility need confirmation. No specific API, metric denominator or delivered result is verified.

**Backend boundary.** The Hub design-review invitation retains a shared DevOps Portal frontend over separated ROMA/GoBig/HPC backend/data tenancies. That may affect Ticket Wizard's data and access dependencies, but final placement and cutover are unreviewed. E6 ingestion/bootstrapping is now reported started; this does not prove fresh operator data or close HUB-10208 keepalive/pairing gaps.

**Sources:** [November 20 GoBig CP sync: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hQxAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20 Hub infrastructure design-review invitation](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hQtAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20, 10:27 a.m. PST: E6 ingestion started; Burninator bootstrapping](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795199250046309>).

### November 20, 2026: incremental update

Review date: November 20. Events are from November 19–20; source times are retained where material. Meeting summaries are AI-generated and reported tests were not independently repeated.

**Operator workflow clarified.** The November 19 walkthrough describes pre-handover tickets grouped by Burninator test names and post-handover tickets grouped by Warminator error signatures. Bulk updates and automated prechecks reduce repeated manual investigation. These are AI-summary descriptions, not a verified specification for every deployment.

**Learning loop includes review.** The demonstration describes creating a runbook from operator actions, then administrator review and publication before future reuse. This supports a draft-and-review workflow; it does not establish automatic approval, unrestricted command execution or availability for every error signature. Exact generated format, storage and approval controls remain unverified.

**Training and access.** Hajar shared a Ticket Wizard session and thanked Himanshu for the walkthrough. The attachment itself was not reviewed. On November 20, an operator reported Production access working but no data. Himanshu said GoBig Production ingestion had not started. The separate preproduction denial requires a use-case-based privilege review; no universal group or entitlement was supplied. This does not close HUB-10208 keepalive reliability or Tango-pairing acceptance gaps.

**Sources:** [November 19 Tango migration and Ticket Wizard walkthrough: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpgAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 19: Ticket Wizard training session shared](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795109231719239>); [November 20, 5:59 a.m. PST: Production ingestion had not started](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795183165118529>); [November 20: preproduction access depends on use case](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795184107674809>).

### November 19, 2026: incremental update

Events below are from November 18–19. Meeting summaries are AI-generated and source-reported tests were not independently repeated.

**Operator role remains distinct.** The November 18 walkthrough discusses pre-ticket L1 remediation and Tango runbooks. This knowledge base retains Ticket Wizard as the L3 assisted operator layer from the established evidence. The new summary sometimes groups L2/L3 under Tango and does not establish a replacement architecture.

**Backend and calendar follow-up.** The Asgard summary proposes separate Commercial/HPC and GoBig backend tenancies, with Himanshu coordinating prioritization. This is not a confirmed migration. A November 19 operations-calendar release notice names a time-off creation/editing fix but supplies no completion or validation result. The latest targeted Ticket Wizard channel search returned no new messages; HUB-10208 keepalive reliability and the Tango pairing review remain unverified rather than closed.

**Sources:** [November 18 delivery and L1 walkthrough: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpYAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpXAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 19 Slack: operations-calendar time-off release notice](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795077950402149>).

### November 18, 2026: incremental update

New source evidence from November 17–18. Reported tests and recovery are attributed to source authors; no project-system actions were performed in this review.

**Agent reliability:** HUB-10208 reports local-agent ConnectionClosedError/1011 keepalive ping timeouts on November 17. No fix or successful retest is present in the retrieved thread.

**Pairing release held:** the November 17 AI standup summary says the current Tango pairing UI/UX does not match the agreed design and should not be delivered to Production before review with Himanshu and Oleksii. A setup session and download readiness were discussed as next steps, not completed acceptance. Iris is assigned T2 metric emission for GoBig Ticket Wizard.

Deployment resources for Ticket Wizard and GoBig Ticket Wizard completed in the cited Sydney release while the shared dashboard backend was still failing. Resource completion alone is not user-workflow validation.

**Sources:** [November 17: Ticket Wizard keepalive disconnect / HUB-10208](<https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1794948580737929>); [November 17 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpPAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 17–18: backend startup failure and reported recovery](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794965703672909>).

### November 17, 2026: incremental update

New evidence from November 14–17. Slack statements and emailed portfolio content are distinguished from Zoom AI meeting summaries. Source-reported tests were not independently rerun.

**Integration progress, not Production acceptance:** the November 16 AI summary reports local validation and preproduction deployment for Tango agent pairing, with service-to-service/session issues unresolved. Gustavo and Mohamed are to work through the integration; the summary describes a frontend-to-Tango-backend approach, which still needs an authoritative contract and security review before being treated as final architecture.

Hajar was asked to arrange installation/overview training for US engineers. The operations calendar has a November 16 roll-forward notice for an Add Coverage submission fix; no completed validation appears in that notice.

A UI PR proposes repair-order state in the active-repair table and keeping feedback accessible while a drawer is open. This is a review request, not proof of availability.

**Sources:** [November 16 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpLAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 16: Add Coverage release notice](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794882907149149>); [November 16: active-repair-state UI review](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794826194997469>).

#### Overview context retained from the prior review

**Integration status, reviewed November 17:** Tango pairing is reported in preproduction, with service-to-service/session issues unresolved. Calendar and repair-table UI changes have rollout/review evidence but not completed acceptance. [November 16 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpLAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 16: active-repair-state UI review](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794826194997469>); [November 16: Add Coverage release notice](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794882907149149>).

### November 14, 2026: incremental update

A November 13 announcement shares a GoBig application demo covering Ticket Wizard. The recording itself was not reviewed. The recovered November 12 Zoom AI summary describes Gustavo’s POC for using Tango models in GoBig Ticket Wizard, with Mohamed asked to integrate it and support model switching. This is requested integration work, not a deployed feature.

The November 13 summary distinguishes working local agent pairing from unresolved cloud access to the Tango API. Do not equate portal migration with agent connectivity readiness. No new source closes all earlier test/history parity gaps.

The November 10 onboarding summary describes Ticket Wizard as L3, the operator-assisted fallback after L1 rules and L2 Tango. This is an operational tier model; it is distinct from manufacturing L10/L11 test levels.

**Sources:** [November 13: GoBig/Ticket Wizard demo announcement](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1794597963076329>); [Zoom AI summary received November 12: Asgard standup](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAK6VuOAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [Zoom AI summary received November 13: Asgard standup](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAK6VuQAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [Forwarded Zoom AI summary: GoBig readiness discussion, November 10](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAK6VuMAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 12, 2026: initial research snapshot

Initial findings, risks, open questions and source links. Newer entries supersede older status where they differ; stable project explanations have moved to the overview above.

#### Current deployment evidence

The November 11 announcement first described Commercial HPC on Gamma and a November 12 cutover for the remaining wizards. A later reply reports that migration succeeded directly to DevOps Production and supplies [the Production operations calendar](<https://devops.oci.oraclecorp.com/ai2-operation/ticket-wizard/operation-calendar>). Treat this as a reported migration outcome. It is not proof that all variants and agent operations passed validation.

#### Risks and open specification details

- On November 10, the migration discussion explicitly said Ticket Wizard had not been tested because capacity was unavailable. Later evidence is needed to close that coverage gap.
- The November 5 parity review observed 90 saved Commercial investigations in the old portal and zero in the new portal. Cause and expected migration behavior were unconfirmed.
- Local agent health returned login HTML instead of JSON during that review; pairing was untested. Separate later reports showed agent keepalive timeouts. These are observed symptoms, not a proven common root cause.
- Exact backend APIs, persistence schema, authorization model, data retention, and rollback strategy were not available in the reviewed sources.

#### Contacts and acceptance criteria

Source-identified contacts include Himanshu Anil Joshi, MuthuKutti Raja Selvakumar, Nikhil Mollay, Yasser Lahrach, and Roman Goncharuk. Confirm one accountable owner per wizard and environment.

**Recommendation:** validate sign-in, old-link redirects, agent pairing, repair/history parity, GoBig-specific actions, and operator access before treating migration as operational readiness.

#### Evidence

- [November 11–12: Ticket Wizard migration, including Production correction](<https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1794424904239169>)
- [November 10: GoBig UI migration and missing test coverage](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794332105514739>)
- [November 5: portal parity review](<https://oracle.enterprise.slack.com/archives/C0CE5HRKCMD/p1793889296609279>)

---

Facts are attributed to source discussions and labeled meeting-summary evidence. Inferences and recommendations are labeled. Reported tests are tests described by source authors; no project systems or deployments were tested in this review. Follow the checkpoint in the index for updates.
