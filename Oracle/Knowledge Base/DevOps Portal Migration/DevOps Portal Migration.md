---
title: "DevOps Portal Migration"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-12-03"
source_review_date: "2026-12-03"
research_checkpoint: "KB-2026-12-03-01"
source_html: "06-devops-portal-migration.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# DevOps Portal migration: access, parity, and cutover

> [!info] Source coverage
> Working knowledge base | Source review: December 3, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

## Project overview

Purpose, features and people, followed by architecture and delivery context. Based on evidence reviewed through December 3, 2026. Feature descriptions do not imply Production readiness.

### Project specification

This project moves Operations Hub applications and Ticket Wizard experiences from the Abilene entry points into the DevOps Portal. The reviewed evidence covers navigation, redirects, authentication/signing integration, UI/backend changes, and operational parity.

### Features and scope

- Move Operations Hub and Ticket Wizard access into the DevOps Portal.
- Preserve redirects, authentication, operator agents and workflow parity.
- Coordinate application, backend and infrastructure cutover.
- Related repository migration moves future changes to AI2-Compute-Ops on GitHub; it is separate from the portal UI cutover.

### People and responsibilities

These are people identified in the reviewed sources. Contributor or contact status does not establish formal ownership. Unconfirmed owners remain marked.

| Person or team | Role supported by the evidence |
| --- | --- |
| Nikhil Mollay; Yasser Lahrach | Portal integration and migration work. |
| Roman Goncharuk | Rollout and test-coverage coordination. |
| Roopa Sri Singam | Portal parity review. |
| Himanshu Anil Joshi | GoBig application and agent integration discussions. |

### Architecture and integrations

The cutover spans the old application entry point, new portal UI, backend/Hub, and operator agent workflows. The Commercial HPC redirect covers the default landing page and links containing `?team=hpc`. A later migration reply supplies the Production operations calendar and says the team moved directly to Production.

Signing changes and UI/backend pull requests were discussed for GoBig access. The exact auth protocol and backend trust model were not reviewed. Do not infer them from the existence of a signing change.

### ROMA and GoBig role

The portal is the common operator entry point for delivery and repair tools. ROMA depends on continuity of queue/history access. GoBig depends on tested dashboard, Ticket Wizard, and agent workflows during an active ingestion ramp.

[[#Changes, newest first|See dated changes and their source links below.]]

### Current project context

**Reviewed December 3, 2026:** ROMA post-handover PHX migration is source-reported complete and has an explicit repository split. This does not establish completion of the separate Hub backend/tenancy migration. Preproduction artifacts and backend work progressed; production acceptance remains unconfirmed.

[[#December 3, 2026: incremental update|Read the latest changes and sources below.]]

## Changes, newest first

Dates below are knowledge-base review dates. Event dates remain in the text and source links. Future updates belong above the prior entry.

### December 3, 2026: incremental update

Review date: December 3. New source events: November 30–December 3. Earlier events are labeled. Meeting summaries can misname services or compress state transitions; source-reported tests were not repeated here.

**PHX migration is now reported complete, with monitoring ongoing.** Ritesh's November 30 weekly email reports ROMA Repair migrated to Tango Platform in PHX and context-aware routing configured. It lists enhancements for backend_hca_opcode_transceiver_error_strike_1, ofr_requested_via_mechanic, gpu_count_mismatch and backend_hca_full_nic_error_strike_1; frontend_hca_opcode_port_error_strike_1 analysis found no further improvement. Treat this as the project status report, while the December 3 Slack follow-up still requests formal TANGO-508 completion and tracker closure. Backend portal migration is a separate effort. [November 30 ROMA weekly project email](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEJAACZCp%2B%2F6PoRSrFAokgvnKi1AAAaivJBAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 3: formal migration closure still requested](https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1796305953157949).

**People and repository boundary.** The December 2 daily sync assigns Nikhil end-to-end ROMA Repair feature/architecture leadership, with Mohamed Laharraf's team implementing. Hossam investigates unclassified failures; Meryem handles network-boot coverage; Saif works repeated-link-flap/tool issues. The explicit repository instruction is post-handover CPVTier1 → roma-platform, pre-handover AI2CO → roma. These are project working responsibilities, not a broader organizational change. [December 2 ROMA daily sync: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHesAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 2: pre/post-handover repository split](https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1796242503810409).

**Coverage work is broader than adding runbooks.** Investigate signatures absent on arrival versus added/removed in processing, runbook applicability, tool execution, routing policy and OTS handoff explanations. The Telos summary's possible correlation between a power event and NVSwitch failures is a hypothesis requiring ticket-time/hall checks, not an accepted RCA. Network-boot changes are reported merged/tested and under monitoring, while other tools and release work remain open. [December 2 Telos standup: forwarded Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHevAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 3 ROMA daily sync: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcnzABAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Keep migrations separate.** The November 30 standup reports GoBig infrastructure/artifacts working in preproduction, while the December 2 standup still prioritizes OpsHub backend work. Repository routing and independent releases are clearer, but no full Production portal cutover, data/cache parity or approved December decommissioning is established. [November 30 ROMA standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAaiyCAAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [December 2 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAcGHeuAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

**Documentation synchronization.** Backend PR 111 updates export documentation/source snapshots only. The requested practice is to update repository SQL/configuration and the linked Confluence page when export jobs change. This is not a job/schedule rollout. [December 1 documentation-only change](https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1796164366655709).

### November 26, 2026: incremental update

Review date: November 26. Events are from November 24–26. Source-reported tests, releases and meeting plans were not independently repeated. The reporting-document version is identified separately.

**Infrastructure progress is narrower than cutover.** Nikhil reports dev/preproduction setup complete, with architectural changes still to integrate and test, stories to close and Production preparation remaining. The new GoBig backend repository/PR is referenced in the CI thread; its contents were not reviewed. Do not count environment setup as validated data migration or operator parity.

**Service/cache design remains proposed.** The November 24 summary discusses separate Ticket Wizard backend, dashboard backend, Redis and common services for logging/authentication, plus near-term cache preservation. It also mentions a December 18/19 dashboard handover/removal horizon, but exact component scope and approval are unclear. This does not establish a committed portal shutdown, retention policy or deployed four-pod topology.

**CI trigger issue.** Nikhil says commits to GoBig backend PR 3 are not starting builds. Pavan saw a similar case where another commit triggered a build. No confirmed underlying cause or durable correction is shown. Independent Beacon/Exec API targets from the prior update remain a different delivered release-lifecycle change.

**Sources:** [November 24 ROMA standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh1AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 24 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh3AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 24: GoBig backend commits not triggering CI](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795539719113709>); [November 24: new commit triggered a build in another case](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795540405571119>).

### November 24, 2026: incremental update

Review date: November 24. Events are from November 21–24. Meeting summaries and source-reported deployments/tests are attributed evidence, not independently repeated validation.

**Build/release separation is reported delivered.** Gowtham says Beacon and Exec Services API use their own CI image/chart builds and Shepherd targets while remaining in the monolith's codebase. A monolith-only change skips those artifacts; service-only releases update only the selected service. He reports both dedicated phases succeeded in Production Abilene with 12/12 replicas ready. The full catalog remaining visible in Shepherd is not evidence every artifact redeploys: target references determine the Terraform diff.

**Do not confuse two migrations.** Independent release targets are distinct from the still-proposed ROMA/GoBig/HPC tenancy/data split. The ROMA standup reports dev ready, preproduction build underway and artifact deployment planned, with no completed final cutover. Pratima still needs to signal Platform-repository contribution start.

**Parity remains workload-specific.** ROMA backend deployment resets local Redis and can temporarily distort dashboard data. Manufacturing Pareto V2 required a frontend label/query fix and is reported showing tickets again, while MTM remains separately unavailable. Preserve these acceptance distinctions rather than treating common portal navigation as complete functional migration.

**Sources:** [November 23: Beacon and Exec Services API independent releases](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795478073679019>); [November 23 ROMA standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwhwAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 23: ROMA backend deployment resets local Redis cache](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795478764163039>); [November 23: Pareto V2 label/query mismatch](<https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1795446336374619>); [November 23: OTS tickets showing again in Ticket Wizard](<https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1795448070101869>); [November 23: separate MTM backend still reported unavailable](<https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1795453086290889>).

### November 21, 2026: incremental update

Review date: November 21. Events are from November 20–21. Meeting summaries are AI-generated; tests, releases and plans are attributed to their sources and were not independently repeated.

**Common frontend, separated backend proposal.** Roman's design-review invitation explicitly keeps DevOps Portal as the common frontend while Hub backend services/supporting data move into ROMA, GoBig and HPC tenancies. It calls for agreement on target placement, network/access needs and operational ownership. This is a proposal for review, not a completed deployment or approved security policy.

**Source conflict requires the actual design.** The Asgard AI summary alternates between HPC, observability and RMC arrangements and describes a sanitized database without a precise boundary. Do not treat these as settled placement or data-residency rules. Pratima/Nikhil are working on repository separation, dev/preproduction infrastructure, DB connectivity and a DB migration plan. Production timing remains conditional.

**Independent acceptance dimensions.** E6 bootstrapping being reported started does not establish that new backend data is visible, all privileges work or the migration passed. The latest release-start notices also do not close those checks. The linked design page and final review outcome remain unreviewed.

**Sources:** [November 20 Hub infrastructure design-review invitation](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hQtAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwQAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20 ROMA post-handover standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwOAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20, 10:27 a.m. PST: E6 ingestion started; Burninator bootstrapping](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795199250046309>); [November 20: dashboard channel release-start notice](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795222943455199>).

### November 20, 2026: incremental update

Review date: November 20. Events are from November 19–20; source times are retained where material. Meeting summaries are AI-generated and reported tests were not independently repeated.

**Access and data readiness are separate.** The November 20 operator report says Production opens but has no data. Himanshu attributes that to GoBig ingestion not yet starting. Preproduction instead displays Hub-unavailable/access-denied messages; Himanshu requests the use case before selecting privileges. No general entitlement or approval path was established. Do not copy the Production result into a claim that all environments are ready.

**Backend transition still needs design review.** Nikhil and Pratima are described as working on separation across GoBig, ROMA and Commercial and planning an architecture/transition discussion with Ritesh. The summary's data-separation rationale is not independently verified policy. No completed tenancy move, cutover or rollback test is shown.

**Release and usability limits.** A November 19 backend PR 27 roll-forward notice is a release-start signal, not a completed deployment. The ROMA 22.3 dashboard is separately reported stale. Portal reachability therefore does not establish fresh data or functional parity.

**Sources:** [November 20, 5:59 a.m. PST: Production ingestion had not started](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795183165118529>); [November 20: preproduction access depends on use case](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1795184107674809>); [November 19 ROMA post-handover standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpdAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 19: backend PR 27 roll-forward notice](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795098600751559>); [November 19: ROMA 22.3 dashboard stale](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795098525247049>).

### November 19, 2026: incremental update

Events below are from November 18–19. Meeting summaries are AI-generated and source-reported tests were not independently repeated.

**Portal rollout and backend migration are separate.** The November 18 standup proposes moving Commercial backend workloads into an HPC tenancy and GoBig workloads into a GoBig tenancy. Himanshu is coordinating prioritization with Muthu and Oleksii. This is a plan, not proof that portal or backend migration is complete.

**Production deployment blocked.** The dashboard channel reported ConfigMaps at capacity and a manually mounted configuration preventing new backend deployment. Cleanup and cluster-management ideas were discussed without a verified outcome. Roman was added as a default master-branch Shepherd reviewer, with approval capability still to be checked.

**Calendar release notice.** A November 19 roll-forward bot notice names a fix for time-off creation and editing in the operations calendar. The notice asks the releaser to mark completion. It is not proof the release finished or that the feature passed validation. The reread Ticket Wizard migration thread adds no new completion evidence for the previously open agent or pairing issues.

**Sources:** [November 18 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpXAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 Slack: Production ConfigMap capacity and deployment blockage](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795028245278019>); [November 18 Slack: Roman added as default Shepherd reviewer](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795043975576709>); [November 19 Slack: operations-calendar time-off release notice](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1795077950402149>).

### November 18, 2026: incremental update

New source evidence from November 17–18. Reported tests and recovery are attributed to source authors; no project-system actions were performed in this review.

The Sydney preproduction rollout exposed a package-import mismatch in the Commercial GPU collector integration, causing repeated backend startup failures and holding the dashboard Helm deployment. The source discussion asks for Dev, then PreProduction, then Production validation. This is a team instruction in that thread, not a claim about formal Oracle policy.

Darsh reports recovery after a fix, and Himanshu explains the app.ots_data_collector versus backend.app mismatch. Changes were said to be in master. This establishes reported recovery, not independent functional testing of every portal feature. Database migration application remains unconfirmed.

Separate Ticket Wizard agent disconnects and pairing UX review remain open despite infrastructure rollout progress.

**Sources:** [November 17–18: backend startup failure and reported recovery](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794965703672909>); [November 17: Ticket Wizard keepalive disconnect / HUB-10208](<https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1794948580737929>); [November 17 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpPAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 17, 2026: incremental update

New evidence from November 14–17. Slack statements and emailed portfolio content are distinguished from Zoom AI meeting summaries. Source-reported tests were not independently rerun.

Nikhil reports his GitHub authentication issue resolved on November 16. Separate same-day reports from Kiran and Roopa show their repository access still needed attention. These are individual outcomes, not evidence of uniform access or a platform outage.

Recent release notices reference backend main-branch deployment, new Shepherd configuration and the calendar submission fix. Notices document rollout activity, not completed validation or the contents of every release.

The November 16 AI summary reports OpsHub-side integration deployed while Tango infrastructure remains outstanding. The separate kill-switch thread explicitly says the end-to-end control still needs infrastructure, Production release and testing. Preserve that cross-team boundary when reporting readiness.

**Sources:** [November 16: Nikhil reports his authentication issue resolved](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794844276297649>); [November 16: Kiran and Roopa GitHub access reports](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794851359142809>); [November 16: backend main-branch release notice](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794850966131189>); [November 16: Add Coverage release notice](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794882907149149>); [November 16 Asgard standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpLAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 16: kill switch not ready](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794866290641709>).

#### Overview context retained from the prior review

**Access and integration status, reviewed November 17:** Nikhil reports his authentication issue solved; Kiran and Roopa have separate access reports. Hub-side deployment does not establish Tango-side infrastructure or kill-switch readiness. [November 16: Nikhil reports his authentication issue resolved](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794844276297649>); [November 16: Kiran and Roopa GitHub access reports](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794851359142809>); [November 16: kill switch not ready](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794866290641709>).

### November 14, 2026: incremental update

Oleksii’s November 13 notice deprecates SCM Git repositories for future changes and directs the team to [AI2-Compute-Ops on GitHub](<https://github.oci.oraclecorp.com/AI2-Compute-Ops>). This is source-repository migration, separate from the DevOps Portal UI cutover.

Recent GDY work references ai2-ops-hub-backend and ai2-ops-hub-ui GitHub PRs. The November 13 standup summary says approval lists and artifacts were prepared, while deployment verification was pending. Later Slack reports an unresolved developer GitHub HTTPS authentication problem. Do not infer organization-wide access failure from that individual report.

Data Layer Production releases also have a Shepherd state dependency, and LSEC-to-Hub calls need Tango allowlisting as well as application deployment. Portal availability alone does not establish those integrations.

**Sources:** [November 13: GitHub migration notice](<https://oracle.enterprise.slack.com/archives/C0CFSD8Q4BZ/p1794593873693269>); [November 13: three export jobs and infrastructure](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794599776533829>); [November 13: Data Layer deployment dependency](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794623511578329>); [Zoom AI summary received November 13: Asgard standup](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAK6VuQAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 12, 2026: initial research snapshot

Initial findings, risks, open questions and source links. Newer entries supersede older status where they differ; stable project explanations have moved to the overview above.

#### Migration evidence and unresolved parity

The November 5 review observed service portfolio loading errors, different investigation history, local agent health returning login HTML, absent manufacturing navigation, and stale queue data in both portals. These are separate observations; the source did not establish one shared root cause. A changed 360 Observability launch mode opened a separate tab successfully.

The November 10 GoBig discussion confirmed missing Ticket Wizard test coverage. The November 11–12 migration thread later reported Production progress, superseding its initial Gamma wording. This closes neither every parity observation nor every functional test.

#### Owners and acceptance criteria

Source contacts include Nikhil Mollay, Yasser Lahrach, Roman Goncharuk, Roopa Sri Singam, and Himanshu Anil Joshi. Confirm cutover ownership and separate it from service-specific feature ownership.

**Recommended closure:** record per-application Production URL, redirect tests, permission tests, saved-history reconciliation, agent connection results, unresolved defects, and a supported rollback decision. Report deployment and validation as separate statuses.

#### Evidence

- [November 11–12: Ticket Wizard migration, including Production correction](<https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1794424904239169>)
- [November 5: portal parity review](<https://oracle.enterprise.slack.com/archives/C0CE5HRKCMD/p1793889296609279>)
- [November 10: GoBig UI migration and missing test coverage](<https://oracle.enterprise.slack.com/archives/C0BED5H6WL8/p1794332105514739>)

---

Facts are attributed to source discussions and labeled meeting-summary evidence. Inferences and recommendations are labeled. Reported tests are tests described by source authors; no project systems or deployments were tested in this review. Follow the checkpoint in the index for updates.
