---
title: "Manufacturing Automation and Reporting"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-12-03"
source_review_date: "2026-12-03"
research_checkpoint: "KB-2026-12-03-01"
source_html: "11-manufacturing.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Manufacturing automation and reporting

> [!info] Source coverage
> Working knowledge base | Source review: December 3, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

## Project overview

Purpose, features and people, followed by architecture and delivery context. Based on evidence reviewed through December 3, 2026. Feature descriptions do not imply Production readiness.

### Purpose and scope

Recovered November 12–13 Zoom AI summaries identify manufacturing automation/reporting as a separate workstream led by Himanshu with Yamini and Sai. It combines vendor test visibility, Tango runbooks, ticket creation, and dashboard metrics. These are meeting-summary statements, not a complete approved specification.

### Features and scope

- Vendor manufacturing test visibility and exception handling.
- L10 tray and L11 rack testing before shipment, as described in a meeting summary.
- Tango remediation and Jira creation for supported runbooks.
- Yield metrics, TDMS reconciliation and QUANTA reporting; formulas, data completeness and releases need validation.

### People and responsibilities

These are people identified in the reviewed sources. Contributor or contact status does not establish formal ownership. Unconfirmed owners remain marked.

| Person or team | Role supported by the evidence |
| --- | --- |
| Himanshu Anil Joshi | Coordinates manufacturing automation/reporting in the meeting summaries. |
| Yamini Bommineni | Runbook stabilization, backfill and planned handoff documentation; QUANTA/Daily Pareto/CDU reporting contributor. |
| Sai Krishna Kuncha | Manufacturing runbook contributor with Jira-routing dependency; final assignment still to be confirmed. |
| Jialin Wang / receiving team | Proposed handover recipient; engineer list and acceptance remain pending. |
| Sreeram Kollu | Vendor chassis-ID work and deployment verification reported in the November 20 standup. |
| Pawan | Infrastructure contact named in a meeting summary; full name and formal ownership are unconfirmed. |

**Organization update, November 23:** Mohamed Laharraf leads MADC automation and reports to Oleksii Korshenko. Hajar reports directly to Oleksii. Commercial repair execution moves to Safaa Aithagga's organization. This does not establish every project's service owner. [November 23 MADC repair and automation organization announcement](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWApwfAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### Current reporting contribution

Yamini reports manufacturing handoff coordination and CDU implementation after receiving Pawan's data. Acceptance, output correctness and backfill remain unverified. The summary mixes hourly cron and ten-minute file-freshness statements; exact stage cadence must be confirmed. No new direct-channel resolution of MTM availability is established.

### Process and architecture

The overview distinguishes L10 compute-tray testing from L11 rack testing before shipment. Those manufacturing levels are unrelated to L1/L2/L3 operational escalation tiers. Test results feed reports and operator views; runbook remediation can create Jira tickets where automated work cannot resolve the issue.

Nine Touchstone runbooks reportedly received Jira-creation changes. Oracle Corp Jira routing remained a Tango feature dependency, so it should not be represented as equivalent to existing Jira/OTS integration. The November 13 standup asks for the integration ticket to remain in the tracker.

### ROMA and GoBig role

**Inference:** upstream manufacturing visibility and reliable exception routing can reduce late discovery during delivery. The exact handoff contract from factory data into ROMA or GoBig Inventory/repair workflows remains unverified.

[[#Changes, newest first|See dated changes and their source links below.]]

### Current architecture and integration details

**Existing architecture, based on a directly read design/source review.** Factory API → scheduled VM collector/exporter → completed Object Storage publication → separately scheduled Kubernetes importer → ADB → Manufacturing API → shared attempt-history UI. The document says this current-flow explanation comes from checked-out source/configuration, not live deployment inspection. Collection and import are separate jobs. The checked-out Abilene import schedule is five minutes; an older README says ten, while the VM main collection interval is unverified. Neither is a runtime freshness guarantee. [Manufacturing Data Flow and GoBig L10/L11 History Architecture, v7](https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22824808725).

**Evidence and storage boundaries.** Publications include manifest/checksum/site/source identity and required parent references. The importer validates them and commits atomically, retaining prior reports if required input is missing or corrupt. ADB objects include TOUCHSTONE_IMPORTS (publication metadata), TOUCHSTONE_RUNS (observed run versions), TOUCHSTONE_RESPONSES (source evidence), TOUCHSTONE_REPORTS (normalized reports), and SOURCE_HEADS replay progress where enabled. Distinct run IDs preserve failed and later passed attempts. Retained observations do not prove complete lifetime history. The browser reads the backend and never calls the factory directly. [Manufacturing Data Flow and GoBig L10/L11 History Architecture, v7](https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22824808725).

**Existing APIs have limits.** GET /api/gobig/manufacturing/L10/attempts serves tray/device serials; L11/attempts serves rack serials. Requests include exact serial/site/level context and Manufacturing authorization. date/end are validated and echoed, but the documented reader returns all retained observed runs rather than filtering attempt rows by those dates. Omitting site currently defaults to Texas; it does not discover the factory. Quanta documentation supports L10 only; do not promise Quanta L11. Cache, import, source-observation and run-update timestamps are different clocks. [Manufacturing Data Flow and GoBig L10/L11 History Architecture, v7](https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22824808725).

**Planned GoBig L10/L11 integration.** AI2CO-2165 adds rack L11 history and AI2CO-2156 adds tray L10 history inside the current GoBig context. Extend the existing endpoints with an explicit automatic-site mode, joining TOUCHSTONE_RUNS to TOUCHSTONE_IMPORTS on IMPORT_ID within permitted source/site pairs. One site reuses the scoped reader, several sites return authorized choices, and no observation stays distinct from permission/source failure. Keep explicit-site callers compatible. UI must validate serial/level/resolved site, ignore late responses, preserve rack/phase context and reuse the shared history component. Manufacturing access remains required even for GoBig users. Backend extension precedes UI rollout. [Manufacturing Data Flow and GoBig L10/L11 History Architecture, v7](https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22824808725).

**What has and has not been verified.** The v7 document reports December 3 read-only Production lookup/explicit-site API checks on one rack (19 attempts) and one tray (two), both Ingrasys-TX; Quanta had no observed attempts for those samples. Those source-reported checks validate two examples. The automatic-site API and GoBig entry points remain unimplemented in the document. We ran no database/API checks in this KB update. The document's earlier broad no-live-inspection statement needs to be read with its later, narrowly scoped sample-verification section. [Manufacturing Data Flow and GoBig L10/L11 History Architecture, v7](https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22824808725).

### Current project context

**Reviewed December 3, 2026:** The directly reviewed v7 architecture explains factory collection, Object Storage publication, scheduled ADB import and attempts APIs. GoBig L10/L11 automatic-site history remains proposed, with two sample source-reported lookups verified. Runtime collector cadence and deployment are unverified.

[[#December 3, 2026: incremental update|Read the latest changes and sources below.]]

## Changes, newest first

Dates below are knowledge-base review dates. Event dates remain in the text and source links. Future updates belong above the prior entry.

### December 3, 2026: incremental update

Review date: December 3. New source events: November 30–December 3. Earlier events are labeled. Meeting summaries can misname services or compress state transitions; source-reported tests were not repeated here.

**Existing architecture, based on a directly read design/source review.** Factory API → scheduled VM collector/exporter → completed Object Storage publication → separately scheduled Kubernetes importer → ADB → Manufacturing API → shared attempt-history UI. The document says this current-flow explanation comes from checked-out source/configuration, not live deployment inspection. Collection and import are separate jobs. The checked-out Abilene import schedule is five minutes; an older README says ten, while the VM main collection interval is unverified. Neither is a runtime freshness guarantee. [Manufacturing Data Flow and GoBig L10/L11 History Architecture, v7](https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22824808725).

**Evidence and storage boundaries.** Publications include manifest/checksum/site/source identity and required parent references. The importer validates them and commits atomically, retaining prior reports if required input is missing or corrupt. ADB objects include TOUCHSTONE_IMPORTS (publication metadata), TOUCHSTONE_RUNS (observed run versions), TOUCHSTONE_RESPONSES (source evidence), TOUCHSTONE_REPORTS (normalized reports), and SOURCE_HEADS replay progress where enabled. Distinct run IDs preserve failed and later passed attempts. Retained observations do not prove complete lifetime history. The browser reads the backend and never calls the factory directly. [Manufacturing Data Flow and GoBig L10/L11 History Architecture, v7](https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22824808725).

**Existing APIs have limits.** GET /api/gobig/manufacturing/L10/attempts serves tray/device serials; L11/attempts serves rack serials. Requests include exact serial/site/level context and Manufacturing authorization. date/end are validated and echoed, but the documented reader returns all retained observed runs rather than filtering attempt rows by those dates. Omitting site currently defaults to Texas; it does not discover the factory. Quanta documentation supports L10 only; do not promise Quanta L11. Cache, import, source-observation and run-update timestamps are different clocks. [Manufacturing Data Flow and GoBig L10/L11 History Architecture, v7](https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22824808725).

**Planned GoBig L10/L11 integration.** AI2CO-2165 adds rack L11 history and AI2CO-2156 adds tray L10 history inside the current GoBig context. Extend the existing endpoints with an explicit automatic-site mode, joining TOUCHSTONE_RUNS to TOUCHSTONE_IMPORTS on IMPORT_ID within permitted source/site pairs. One site reuses the scoped reader, several sites return authorized choices, and no observation stays distinct from permission/source failure. Keep explicit-site callers compatible. UI must validate serial/level/resolved site, ignore late responses, preserve rack/phase context and reuse the shared history component. Manufacturing access remains required even for GoBig users. Backend extension precedes UI rollout. [Manufacturing Data Flow and GoBig L10/L11 History Architecture, v7](https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22824808725).

**What has and has not been verified.** The v7 document reports December 3 read-only Production lookup/explicit-site API checks on one rack (19 attempts) and one tray (two), both Ingrasys-TX; Quanta had no observed attempts for those samples. Those source-reported checks validate two examples. The automatic-site API and GoBig entry points remain unimplemented in the document. We ran no database/API checks in this KB update. The document's earlier broad no-live-inspection statement needs to be read with its later, narrowly scoped sample-verification section. [Manufacturing Data Flow and GoBig L10/L11 History Architecture, v7](https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22824808725).

**Other manufacturing work.** Yamini reports the handoff call completed on November 30, but receiving-team acceptance is not recorded. Feedback 1188 covers elapsed time from L10 failure to CDU pickup and requires reworking its PR for new OpsHub data; 1185 remains draft/in progress. Do not treat the completed call as accepted report correctness or all feedback delivered. [November 30 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAaiyCBAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 1 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAaiyCFAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 26, 2026: incremental update

Review date: November 26. Events are from November 24–26. Source-reported tests, releases and meeting plans were not independently repeated. The reporting-document version is identified separately.

**Handoff and CDU progressed in source reports.** The November 24 standup says a manufacturing handoff call is scheduled with IDC contacts and Yamini plans to close stories afterward. It also reports CDU report changes complete after Pawan's input arrived. No handoff outcome, receiving-team acceptance, Production output reconciliation or complete backfill is shown. This updates the input/implementation status without proving report correctness.

**Cron cadence needs a precise contract.** One part of the summary says cadence is changing from daily to hourly; the action list asks whether a related file updates every ten minutes. These may be different stages, but the source does not settle that. Do not publish one as the universal poller/cron schedule until the trigger, generated-file refresh and data-consumer cadence are separated.

**Coverage remains distinct.** The earlier Pareto view recovery and MTM outage have no new direct-channel acceptance update. The GoBig reporting document's exclusions apply to its leadership metric table, not to removal of manufacturing Ticket Wizard functionality.

**Sources:** [November 24 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh3AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [GoBig Delivery Reporting, version 14, read November 26](<https://confluence.oraclecorp.com/confluence/pages/viewpage.action?pageId=22766458861>).

### November 24, 2026: incremental update

Review date: November 24. Events are from November 21–24. Meeting summaries and source-reported deployments/tests are attributed evidence, not independently repeated validation.

**Production processing progressed.** The November 23 standup says Yamini enabled the manufacturing poller in Production on the prior Friday and prepared a handoff document. The summary calls it “Polar”; this is treated as the poller discussed in prior meetings, with exact component identity unverified. Himanshu or Jialin's team still needs to confirm the recipient and meeting. No completed backlog reconciliation or accepted handover is established.

**Pareto regression and recovery.** Factory L10/L11 Ticket Wizard views broke after Pareto V2 introduced site-specific labels/tables while the frontend used the old label filter. Pavan reports OTS tickets showing again. Preserve compatibility with old/new labels and verify both sites/levels; the thread does not demonstrate full coverage. A later MTM backend outage is separate and unclosed.

**Reporting inputs remain incomplete.** QUANTA CDU columns are missing from the current data structure according to the standup; Pawan is following up and Yamini is to supply his full contact identity. Do not mark CDU reporting complete because some earlier input arrived. The 20-step discussion now mentions a Slack-workflow limitation, so no universal Tango runtime cap is established.

**People and assignment.** Jialin's organization announcement names Mohamed Laharraf to lead MADC automation reporting to Oleksii; commercial repair execution moves to Safaa's organization. This is organizational scope, not proof that Jialin's team accepted this project. Sai Krishna is now described as working on GoBig pod-alarm tickets, requiring context from Darsh/Sreeram; exact ticket project prefixes and requirements remain unverified.

**Sources:** [November 23 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwhxAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 23: Pareto V2 label/query mismatch](<https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1795446336374619>); [November 23: OTS tickets showing again in Ticket Wizard](<https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1795448070101869>); [November 23: separate MTM backend still reported unavailable](<https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1795453086290889>); [November 23 MADC repair and automation organization announcement](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWApwfAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 21, 2026: incremental update

Review date: November 21. Events are from November 20–21. Meeting summaries are AI-generated; tests, releases and plans are attributed to their sources and were not independently repeated.

**Runbook step cap and backfill.** Yamini says the manufacturing runbooks hit a step cap and were condensed to 20 or fewer steps for the discussed workflow. She reports testing several tickets, with PR merge, poller re-enable, roughly two days of backlog and Production monitoring still next steps. This is not proof of a universal Tango limit, complete backfill or stable Production operation.

**Planned handover.** Himanshu is to coordinate with Jialin and identify receiving engineers. Yamini is to produce a handoff document with UI links and job-monitoring procedures, process weekend tickets and test on Monday before a proposed Tuesday discussion. Based on the meeting date, those targets refer to November 23/24; the handover is not confirmed complete. Ritesh supports the coordination.

**Remaining dependencies.** Sai Krishna's Jira OCI routing work remains blocked, and Himanshu plans another manufacturing assignment. QUANTA CDU input remains a dependency needing Pawan's follow-up, despite the earlier report that some missing input had arrived. Sreeram reports vendor chassis-ID work complete but deployment verification ongoing. No final API/data contract or validated yield/downtime metric is established.

**Sources:** [November 20 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwQAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 19, 2026: incremental update

Events below are from November 18–19. Meeting summaries are AI-generated and source-reported tests were not independently repeated.

**Reporting input progressed.** The November 18 Asgard summary identifies Yamini Bommineni working on QUANTA data for Daily Pareto pages and transitioning to CDU reporting after receiving missing input from Pavan. It does not establish completed CDU implementation or validated metric output.

**Backfill is still open.** Yamini is asked to follow up the Jira story for a Tango OTS-ticket backfill option. This does not establish that older tickets have been ingested or normalized. Prior vendor-API and yield-definition gaps remain unclosed.

**Requirements tracking.** The project-tracker discussion calls for Manufacturing Tango requirements to join ROMA and GoBig in one Tango tracker, with Darsh coordinating status and owner updates. This organizes dependency follow-up; it does not establish a factory-to-delivery integration contract.

**Sources:** [November 18 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpXAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 project-tracker discussion: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpbAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 18, 2026: incremental update

New source evidence from November 17–18. Reported tests and recovery are attributed to source authors; no project-system actions were performed in this review.

The November 17 AI standup summary reports the poller processing only newly created tickets, with older-ticket backfill missing. It also reports new vendor APIs for shop-floor, bone-pile, repair-timestamp and shipping data, with Yamini to coordinate integration with Chingiz’s team. The exact vendor name is transcribed inconsistently; API contracts and ownership need confirmation.

Sai’s OSD-related ticket remains on hold pending response. Tying new data into downtime/reporting metrics is planned work, not established correctness. Prior yield-definition and Jira-integration gaps are not closed by these summaries.

**Sources:** [November 17 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpPAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 17, 2026: incremental update

New evidence from November 14–17. Slack statements and emailed portfolio content are distinguished from Zoom AI meeting summaries. Source-reported tests were not independently rerun.

The November 16 AI summary reports Quanta UI-to-backend work and plans to enable Tango manufacturing in Production. Yamini and Sai are to divide the scope, write handoff notes and arrange transfer to Jialin’s team. It does not establish completed enablement or handoff.

Himanshu asked Sai to estimate call volume/frequency from prior OTS descriptions for the Tango feature request. The team also discussed runbook publication/approval automation; investigation and pending-runbook cleanup are planned work, not a delivered approval bypass or established policy.

Earlier open yield-formula reconciliation and Oracle Corp Jira integration items are not closed by the retrieved evidence.

**Sources:** [November 16 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpLAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

#### Overview context retained from the prior review

**Current handoff scope, reviewed November 17:** the AI standup summary identifies Yamini/Sai enablement and handoff work for Jialin’s team, with Quanta UI/backend work still discussed. This does not establish completed Production enablement. [November 16 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpLAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 14, 2026: initial research snapshot

Initial findings, risks, open questions and source links. Newer entries supersede older status where they differ; stable project explanations have moved to the overview above.

#### Metrics and release risks

- First Pass Yield and All Pass Yield calculations need exact agreed definitions and reconciliation with TDMS. A summary reports discrepancies, not corrected formulas.
- QUANTA data is incomplete and requires API/reporting work and infrastructure scheduling with Pawan. Do not report the dashboard ready based on initial setup.
- Manufacturing Jira changes were reported dependent on a forthcoming Tango Production deployment. Merge or review completion is not safe activation evidence.

#### Ownership and open questions

Himanshu coordinates the work; Yamini and Sai work on runbooks and reporting; Pawan is an infrastructure contact in the summary. Confirm the accountable owner for each metric, vendor integration, queue, runbook and handoff. Obtain source schemas, formula definitions, scheduling/freshness targets, and deployment evidence.

**Sources:** [Zoom AI summary received November 13: project overview](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAK6VuPAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [Zoom AI summary received November 12: Asgard standup](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAK6VuOAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [Zoom AI summary received November 13: Asgard standup](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAK6VuQAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 13: Jira changes require coordinated Tango release](<https://oracle.enterprise.slack.com/archives/C0CB36C2YG6/p1794608554482209>).

---

Source-reported behavior. No project systems were tested in this review.
