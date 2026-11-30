---
title: "Tango"
type: "project"
tags: ["knowledge-base", "project"]
created: "2026-11-18"
modified: "2026-11-30"
source_review_date: "2026-11-30"
research_checkpoint: "KB-2026-11-30-01"
source_html: "01-tango.html"
---

[[Knowledge Base/Knowledge Base|Knowledge Base index]]

# Tango: automated assessment and runbooks

> [!info] Source coverage
> Working knowledge base | Source review: November 30, 2026 | Layout updated: November 15, 2026 | Direct recordings/transcripts and complete historical coverage remain unreviewed.

## Project overview

Purpose, features and people, followed by architecture and delivery context. Based on evidence reviewed through November 30, 2026. Feature descriptions do not imply Production readiness.

### Purpose and scope

Tango performs automated repair assessment and executes runbook operations. In the existing ROMA workflow it records operations, including component changes, as OTS comments. GoBig integrates Tango with Repair V2 through asynchronous job requests, results, and timeline events. These are reported integration behaviors, not an independently verified specification.

### Features and scope

- Automated repair assessment and runbook execution.
- Repair V2 job requests, results and operator timeline events.
- Inventory-backed routing; coordinated Tango/C&C/Otter contracts.
- SCU error-code runbook coverage is planned; deployment and coverage remain unverified.

### People and responsibilities

These are people identified in the reviewed sources. Contributor or contact status does not establish formal ownership. Unconfirmed owners remain marked.

| Person or team | Role supported by the evidence |
| --- | --- |
| Mayank Jikadara | Tango integration and runbook coordination. |
| Niklas Zwingenberger | Queue-consumption incident investigation. |
| Darsh Parikh; Hajar Belmehdi | AI2CO runbook coordination and tracking. |
| Hesam Fathi Moghadam | Tango readiness, release-status and kill-switch clarification. |
| Hridya Ramesh; Tomas Rodriguez | Contacts for TANGO-688 operator experimentation in Abilene Production. |
| Saif Elislam Bettaoui; Hossam Chalabi | ROMA runbook investigation and implementation contributors. |
| Taranjeet Singh; Arush Jaiswal | NVSwitch runbook and procedure integration contributors in November 16 discussions. |

**Organization update, November 23:** Mohamed Laharraf leads MADC automation and reports to Oleksii Korshenko. Hajar reports directly to Oleksii. Commercial repair execution moves to Safaa Aithagga's organization. This does not establish every project's service owner. [November 23 MADC repair and automation organization announcement](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWApwfAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### Platform and escalation boundaries

The current ROMA migration applies to post-handover CPVTier1 traffic. Tomas is coordinating the staged move from RMC ABL to Tango Platform/ROMA v3, retaining temporary RMC fallback and a conditional repository transition. The GoBig/customer team is to own customer tools and runbooks, with Tango providing platform capability and transition support; detailed accountability is still being settled. The separate second-assessment work remains tracked in TANGO-981, BESA-31329 and CHSSW-884 with no verified deployed contract.

### Architecture and integration

1. FRMS requests a Tango assessment over `repair.job.to.tango`. A November 3 example used `ExecuteRequested` with job type `REPAIR_ASSESSMENT`.
2. Tango consumes the request and runs the selected assessment/runbook. The incident discussion identifies Oracle AQ as part of Tango event consumption.
3. Tango returns a result/recommendation over `repair.job.from.tango`. C&C evaluates the recommendation and may engage Otter.
4. Runbooks publish operation updates to `repair.timeline`. FRMS consumes these into event history for operator visibility.

The shared contract repository uses protobuf and a CloudEvents envelope. Exact message fields, authentication, retry guarantees, ordering, and deployed versions require specification review. Do not infer that successful Kafka publication proves successful downstream processing.

### ROMA and GoBig delivery

ROMA runbooks provide an existing automation base. Porting to GoBig requires new hardware tools, complete diagnostic context, Repair V2 contracts, and tested routing. The November 4 DCGM migration request explains that a test name alone is insufficient: description, error output, diagnostics, prior recovery attempts, and rerun history influence scenario selection.

[[#Changes, newest first|See dated changes and their source links below.]]

### Current controls and routing dependencies

Project access has recovered for the reported November 29–30 cases, while TANGO-854 remains active and proactive alerting is requested. The platform verifier fix remains merged with rollout/retest unconfirmed in new evidence. Attachment IPs still do not replace Inventory-derived allowlists. RMCS-40417 exposes separate Tango completion-artifact and Repair failed-response validation work. PHX hold release/context-aware matching and migration acceptance remain unconfirmed.

### Current project context

**Reviewed November 30, 2026:** Project access is operator-confirmed restored for the reported cases, while TANGO-854 remains active and proactive alerts are requested. RMCS-40417 separates ambiguous completion evidence selection from Repair rejecting a FAILED payload. No deployed completion fix or recovered repair is shown.

[[#November 30, 2026: incremental update|Read the latest changes and sources below.]]

## Changes, newest first

Dates below are knowledge-base review dates. Event dates remain in the text and source links. Future updates belong above the prior entry.

### November 30, 2026: incremental update

Review date: November 30. New operational discussions: November 28–30; the failed completion event is dated November 27. Older thread evidence is labeled as a reread. Source-reported checks were not independently repeated.

**RMCS-40417 is a two-service failure, not an absent Tango response.** Later engineering evidence corrects the initial handoff description that no completion was visible. Pavel shares a Codex-assisted investigation reporting ambiguous manual_triage_completion artifact selection during completion-payload generation. Tango did emit JobCompleted: FAILED at November 27, 10:22:04 UTC. Neha identifies the exact Repair DLQ rejection on repair.job.from.tango as `IllegalArgumentException: recommendation is required`. Repair's validator required a recommendation even for FAILED. Missing externalExecutionId was not the rejection reason; Neha says the current consumer allows it to be absent. These are engineering-reported findings, not a repository review or independently reproduced test here. [November 28: Tango investigation shared with Codex assistance](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795917867861009); [November 28: Repair engineer identifies failed-completion validation error](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795924484946689).

**Contract and recovery remain open work.** Tango needs unambiguous completion-artifact selection; Repair needs an agreed failed-assessment contract and status-aware recommendation validation. A fabricated recommendation is not a valid repair for the contract. The last verified repair state in the thread is NEEDS_ATTENTION v3, with the previous Tango child timed out and the DLQ message still open. The engineers report no retry or mutation. They require a current-state recheck, coordinated DLQ handling and a fresh attempt after addressing the issue; replaying the old response alone will not revive the closed child. No deployed fix or recovered repair is shown. [November 28: Repair engineer identifies failed-completion validation error](https://oracle.enterprise.slack.com/archives/C0CKRHSAC0H/p1795924484946689).

**Project access recovered, long-term reliability remains open.** Arush reports the recurring project-access verification failure blocking VR NVSwitch testing on November 29, then confirms access restored later that evening. Krishna identifies TANGO-854 as the active long-term project-admission recovery work. Pratikshya requests proactive alerting; no deployed alert is confirmed. Separately, Apparao confirms the AI2 Manufacturing Ops project access error is gone on November 30. These are operator-confirmed recoveries for the reported cases, not proof that all access paths or the lasting fix are complete. [November 29: operator confirms Tango project access restored](https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1796016963373519); [November 29: TANGO-854 long-term fix remains active](https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1796017030488049); [November 29: proactive alerting requested](https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1796017346138219); [November 30: Manufacturing Ops project access working](https://oracle.enterprise.slack.com/archives/C0C309HSL2W/p1796026908530049).

**Named follow-up contacts, not completed commitments.** Darsh asks for tracker ETAs, latest notes and blockers from Vitaliy for TANGO-815, Pavel for TANGO-813, Mayank for TANGO-527/981, Weihan for TANGO-836, Jitu for TANGO-840 and William for TANGO-676. This establishes requested follow-up contacts; it does not supply committed dates, change their full ownership scope or prove rollout. Prior PHX hold-release/context-aware matching, migration completion, verifier rollout/retest and missing-BMC questions remain unclosed by the new evidence. [November 30: named contacts asked for story ETAs](https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1796027973282139).

### November 26, 2026: incremental update

Review date: November 26. Events are from November 24–26. Source-reported tests, releases and meeting plans were not independently repeated. The reporting-document version is identified separately.

**Verifier fix and workaround have different status.** The human-authored thread tracks the similar-tool-name evidence defect in TANGO-1041 and says both RMC and Platform versions are affected. Arush reports the temporary GoBigProd PR 94 deployed after renaming 11 mock tools across ten runbooks. Milos reports merging the platform fix for the next deployment on November 26. No deployed platform fix or passing targeted timeout simulation is established. A prior bot message references TANGO-855/857, but ticket equivalence is not independently verified; use the human engineering thread for current status.

**BMC contract clarified, cause still disputed.** Vitaliy explains that `nvswitch_inspect` resolves device network information itself and builds an allowed endpoint list. BMC/host IPs appearing in Repair V2 attachments do not by themselves authorize that connection. QS succeeds while PS lacks a returned BMC address. Source data, resolver behavior and endpoint reachability are possible causes; no root cause is confirmed. TANGO-1081 is linked for investigation. No IP values or credential locations are copied here.

**Admission and regional coverage.** Arush reports intermittent project-access verification failures despite earlier access; Retry only temporarily loads jobs. The issue blocks VR NVSwitch testing. An automated reply links TANGO-854 as potentially related without confirming the same cause, and no engineer explanation of recovery is shown. Hajar also requests current TANGO-527 connectivity status for SYD4.5/TP5 before wider energization.

**Migration and controls remain environment-specific.** Hajar requests PHX deployment dates for TANGO-688 and context-aware matching and asks what remains in TANGO-508 after a reported roughly 90% traffic snapshot on November 25. No answer establishes completion. The reread TANGO-688 thread still has the earlier failed Abilene operator test. Conditional enrichment now has TANGO-1042, but it is a request rather than an implemented fix for post-handover LSE lookups.

**Runbooks and access capability.** The stakeholder summary says Jira access changes and a network-device runbook PR are merged while backend work continues. The ROMA summary reports HCA/NVMe updates, ILOM-before-SSHFS checks in implementation and RMCS-40117 investigation into signatures changing after CT replacement. No approved general signature rewrite or accepted new bounce-rate formula is established.

**Sources:** [November 24: TANGO-1041 verifier defect](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795539147881549>); [November 25: PR 94 mock renaming workaround deployed](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795665489286549>); [November 26: platform verifier fix merged, next deployment pending](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795701655205239>); [November 24: Inventory allowlist differs from attachment data](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795540718461109>); [November 25: missing-BMC investigation linked to TANGO-1081](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795609927089919>); [November 25: intermittent Tango project-access failure](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795672830158129>); [November 26: TANGO-527 regional connectivity status requested](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795694943313909>); [November 26: PHX deployment and migration completion status requested](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795699331140969>); [November 24: TANGO-1042 conditional enrichment requested](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795539244562309>); [November 24 Repair V2 stakeholder review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh4AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 24 ROMA standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwh1AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 24, 2026: incremental update

Review date: November 24. Events are from November 21–24. Meeting summaries and source-reported deployments/tests are attributed evidence, not independently repeated validation.

**TANGO-813 progressed to a passing reported case.** Mayank says the release completed Friday evening. Continued test failures were traced to a Kafka configuration overriding automatic routing with ZHE16. Pavel removed the override and Arush reported device access, health checks and successful job completion on November 23. This supersedes the prior deployment/retest gap for that case. Mayank distinguishes shared test-lab Kafka with different site NMC endpoints from Production's per-site Kafka/endpoints; this is a reported environment distinction, not proof every Production path is validated.

**A new inventory block is separate.** On November 24, Arush reports `get_rack_power_inventory` returns NVSwitch BMC addresses for a QS rack but null BMC addresses for the PS rack. `nvswitch_inspect` resolves the endpoint by device serial and rejects the request as outside the allowlist before SSH. Missing upstream data versus response-construction loss is still being investigated. Do not treat the earlier routing fix as resolving this data gap.

**Test validity and manual-job behavior.** The reported verifier uses filename substring matching and confused `mock_nvswitch_inspect` with the real tool. It required a live recheck, which passed and produced RESOLVED instead of exercising the simulated timeout. The requested fix is exact execution-record/tool matching; no fix is confirmed. Separately, TANGO-1040 tracks manually triggered jobs inheriting the original ingestion policy. An OTS ingestion hook posts an SSHFS-start comment even with a development tool profile. The source says that comment was not a live SSHFS tool action. A development profile therefore did not suppress that ingestion side effect in this case.

**Runbook/queue gaps.** TANGO-1028 tracks tickets remaining in AITriage after unsuccessful remediation. NVSwitch reboot jobs also paused after a successful power cycle/health check because the runbook said omit `target` while the tool accepts an empty string. Repeating the power cycle was not permitted in those cases. PR 79 proposes treating an empty target as omitted; merge, deployment and retest remain unconfirmed.

**LSE live, with scope limits.** Iliass reported the stop flow live on November 22. Mahesh later counted 192 HTTP 409 responses across 96 jobs for unregistered data halls; all those jobs reportedly chose continue and started. Iliass explains the API covers active pre-handover halls while enrichment also runs post-handover and lacks a conditional policy in the current setup. The fallback preserves normal processing; the sample is not evidence that every active-LSE stop/unblock path works. The separate TANGO-688 thread still contains the failed hold-release test and no passing retest.

**Current work and ownership.** The ROMA summary reports agent-v13/bulk-ticket changes, an SSD-identity SOP needing Tier 2 review, and SSHFS/ILOM/reader-logic work. Platform contribution start still awaits Pratima's notice; the earlier conditional repository cutover is not marked complete. Jialin's organization email names Mohamed Laharraf as MADC automation lead reporting to Oleksii, with Hajar reporting directly to Oleksii. This is organizational leadership, not a transfer of Tango platform service ownership.

**Sources:** [November 23: ZHE16 routing override removed](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795456010422749>); [November 23: Tango device access/health-check retest succeeded](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795457334808589>); [November 23: shared test-lab Kafka differs from Production](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795468133455759>); [November 24: PS rack null BMC address blocks endpoint resolution](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795522194128349>); [November 24: verifier confuses mock and real tool log names](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795514945806139>); [November 24: TANGO-1040 manual jobs inherit ingestion policy](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795523632344879>); [November 23: ingestion hook posts OTS comment outside tool profile](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795454446333419>); [November 23: TANGO-1028 tracks unsuccessful jobs left in AITriage](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795455835695439>); [November 21: runbook/tool target mismatch causes human pauses](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795299726206859>); [November 24: PR 79 accepts empty NVSwitch reboot target](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795508572196979>); [November 22: LSE stop flow reported live](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795375166920589>); [November 23: LSE API 409s with continue fallback](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795473710495389>); [November 24: enrichment also runs for post-handover tickets](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795516862255159>); [November 23 ROMA standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWAwhwAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 23 MADC repair and automation organization announcement](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAWApwfAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 21, 2026: incremental update

Review date: November 21. Events are from November 20–21. Meeting summaries are AI-generated; tests, releases and plans are attributed to their sources and were not independently repeated.

**Hold/release failed acceptance.** Pratima reports the single-ticket TANGO-688 test left the human-action label in place after a component change and return to CPVTier1. Hridya is investigating logs and working on UI debugging visibility. The meeting summary describes a three-occurrence cap leading to an unsupported label, but the exact counter semantics need confirmation. This supersedes the prior “released, awaiting experiment” status with a failed operator test; release is not acceptance.

**LSE control progressed separately.** Mahesh reports RMC Tango ABL-to-OpsHub ABL access verified, the tool response enriching the Tango job payload, and an initial case pausing jobs as expected. Iliass still needs final runbook changes and Abilene Production enablement. Do not equate this initial test with universal kill-switch readiness or with TANGO-688 hold release.

**Jira discussion outcome.** The November 20 review describes creating and monitoring NMC/Burninator Jira tickets inside Tango before Otter work-order creation, then resuming after resolution. This is more recent than Mayank's earlier objection to Jira and changes the working direction. Darsh is to author the GoBig runbook using existing tools, with a bounded wait and fallback. Two days was an example, not an agreed global timeout; the fallback destination is not reliably available in the retrieved summary. Queue/component availability, monitoring behavior and exact failure handling still need verification. This does not implement Otter-to-Tango second engagement.

**Ownership boundary.** The summary assigns customer tools/runbooks to the GoBig/customer team led by Darsh and Ritesh, with Tango support during launch transition. Detailed responsibility and support boundaries were left for offline follow-up. Mayank forwarded the summary; Ritesh's reply adds thanks, not an additional technical approval or delivery commitment.

**ROMA v3 migration plan.** Tomas reports post-handover CPVTier1 traffic already processed on Tango Platform with temporary automatic fallback of failed/canceled jobs to RMC. Tool/networking gaps remain, including SSHFS and power-cycle testing. The plan is to return traffic to RMC for the weekend, attempt all-traffic Platform processing from Monday if tests pass, monitor Monday/Tuesday, and only then authorize the repository transition around Wednesday. The summary also says later in the week in places, so no fixed cutover date is adopted. Keep old/new repository changes synchronized daily for one week after transition. This is a staged plan, not completed cutover.

**Other readiness changes.** Mayank clarifies that Tango Production serves ZHE test labs and connects to SJC preproduction, so TANGO-813 requires the Tango Production release. No successful rollout/retest is shown. On-call announced TANGO-790 closure because the error is unsupported; AI2CO-2042 remained unassigned and awaited SOP PR 710. Sreeram reports removing a scan-flagged GPU-burn tool and its runbook, merging and releasing the removal. The scanner finding was described as a likely false positive, not a verified credential exposure. Rescan closure and replacement test coverage are unconfirmed.

**Sources:** [November 20: hold-release test failed; Hridya investigating](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795207588771159>); [November 20 hold-release test: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwRAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20: initial LSE pause test works; final enablement pending](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795196402002259>); [November 20 NMC/Burninator Jira integration review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwSAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20 Mayank email forwarding the Jira review summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hQ2AAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20 ROMA platform migration review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwTAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20 migration invitation and plan link](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAAAAEMAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hQzAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 20: Tango Production connects to SJC preproduction test labs](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795214138184419>); [November 20: on-call announces TANGO-790 closure; coverage remains open](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795201295286919>); [November 20: GoBig tool scan finding and mitigation thread](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795214838589709>); [November 20: flagged tool and runbook removed and released](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795218830986899>).

### November 20, 2026: incremental update

Review date: November 20. Events are from November 19–20; source times are retained where material. Meeting summaries are AI-generated and reported tests were not independently repeated.

**Hold/release progressed.** Hesam reported TANGO-688 released to Prod Tango ABL on November 19 and asked engineers to experiment with Hridya Ramesh and Tomas Rodriguez. Ritesh asked Pratima to arrange that discussion on November 20. This supersedes the earlier release-status gap for that environment. No successful operator acceptance test is shown, and this does not establish kill-switch readiness or deployment in every Tango environment.

**New rack-specific blocker.** TANGO-813 concerns failure to resolve switch IPs through Montreal NMC for the ZHE17 PS rack; the QS rack reportedly works. Code changes were said to be entering the next Production release. On November 19 evening, Hesam said deployment would likely occur November 20, while Neha requested SJC preproduction deployment for the actual test environment. Neither rollout nor successful retest is confirmed. This is separate from the earlier NVOS configuration issue.

**Unsupported error coverage.** Eight Phoenix jobs selected `frontend_bios_boot_failure.yaml` but returned `frontend_mpo1_link_down_pxe_no_media` as unsupported. Saif reviewed some jobs and said evidence-based selection chose the BIOS runbook because a dedicated SOP/agent runbook was missing. An SOP PR exists, but approval, an accountable implementer and runbook implementation still need confirmation. AI2CO-2042 now tracks follow-up. TANGO-790 closure was requested after linking that work; closure is not confirmed.

**Escalation design is not settled.** Mayank challenged Jira as the long-term GoBig service-team route because it loses Repair V2 tracking. He proposed Otter work orders, C&C next actions and the planned second Tango engagement. The stakeholder summary also defers Jira access discussion offline. A discussion with Tango/Otter was scheduled for November 20 at 11:30 a.m. PST; no outcome is available. Preserve Darsh's earlier interim AI2CO/Jira SD instruction as historical operational guidance, not an approved final architecture.

**ROMA runbooks and migration.** The standup reports Hossam's transceiver-error runbook published and tested, with SSH/tool limitations and five agent-runbook cases still under investigation. Saif reports a cable-cartridge spelling/matching correction merged to main, not independently verified in Production. Hossam is to list blocking labels manually removed during testing for the rehydration workflow. The migration walkthrough reports substantial progress and an intended reduction in release dependency, but actual cutover, access and validation remain unconfirmed. The current migration direction remains post-handover only.

**Other release gaps remain.** Rereading the kill-switch and TANGO-978 fallback threads found no new deployment or end-to-end acceptance confirmation. The November 19 stakeholder review reports networking runbooks in progress, including an Ankur PR and a Friday first-runbook target for Bobin. These are development reports and targets, not full runbook coverage.

**Sources:** [November 19: TANGO-688 released to Prod Tango ABL](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795125471666109>); [November 20: operator discussion requested for TANGO-688](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795187330785379>); [November 19: TANGO-813 PS-rack switch-IP blocker](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795105038395759>); [November 19 evening: likely next-day Production deployment](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795150780792159>); [November 19: SJC preproduction deployment requested](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795156330826149>); [November 20: unsupported error signature needs SOP and runbook](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795175067528389>); [November 20: AI2CO-2042 created for follow-up](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795177974192759>); [November 19: Otter/C&C next-action route proposed instead of Jira](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795110062283329>); [November 19: cross-team discussion scheduled for November 20](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795120069549519>); [November 19 ROMA post-handover standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpdAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 19 Tango migration and Ticket Wizard walkthrough: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpgAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 19 Repair V2 stakeholder review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAT2hwNAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [Kill-switch thread reread November 20; no new readiness confirmation](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794866290641709>); [Fallback thread reread November 20; deployment still unconfirmed](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795036499517759>).

### November 19, 2026: incremental update

Events below are from November 18–19. Meeting summaries are AI-generated and source-reported tests were not independently repeated.

**NVSwitch testing progressed.** On November 18, Mayank reported adding GoBig BMC/NVOS configuration and verifying `nvswitch_inspect`. Arush then reported verifying his runbook. This supersedes the earlier configuration-blocked status for those checks. It does not prove complete Vera Rubin runbook coverage or formal closure of TANGO-963. A separate authentication failure and access question remained in the discussion. Credential values and locations are omitted.

**Fallback delay: incident mitigated, release pending.** Three SJC preproduction assessments created Tango jobs promptly but waited about 34 minutes for results because no matching runbook led to a 30-minute human-help window. The source reports all three received results and Otter work orders and TANGO-779 was resolved. A test-lab override mitigated the delay. TANGO-978 has a merged PR to set the default fallback wait to 60 seconds, including new integration revisions. Mayank said the next deployment would contain it; deployment success is not confirmed. This differs from the earlier AQ intake-lock incident, where jobs were not created.

**Scope conflict remains visible.** Jingxiao requested immediate no-match fallback, a stalled-assessment watchdog of about five minutes, and immediate non-retryable failure reporting. Mayank later said the agreed scope with Himanish was only the one-minute fallback and that deployment was the sole remaining Tango action. The broader behavior is not treated as implemented or agreed.

**Second assessment before AI2CO work.** Darsh created TANGO-981, BESA-31329 and CHSSW-884 for escalation from any team through Tango before creating an AI2CO work order in Otter. Build Engage Tango next-action handling, then coordinate the Otter mapping and the C&C-to-Tango second-engagement contract. Structured work context, loop prevention, pass-through behavior and latency remain design questions. Story creation is not delivery.

**ROMA platform and controls.** The walkthrough describes AI2CO-owned runbooks/tools on a Tango-managed platform, moving from the earlier RMC deployment to Kubernetes. The directed migration/testing scope is post-handover only, coordinated by Ritesh and Pratima with Thomas. Tool compatibility, access and fallback need validation. Reported percentages in the AI summary are ambiguous and are not adopted. The summary reports `aitriage_pending_human_action` tickets excluded from automation and hold/release still needing follow-up. OpsHub-side LSE-stop integration is reported complete; Tango MCP server Production deployment and testing remain dependencies, so the kill switch is not marked ready.

**Routing and tracking.** TANGO-985 now tracks GoBig service-team Jira handoff/follow-up. It does not replace the interim AI2CO/Jira SD route with proven automation. A separate pre-handover `nvswitch_repair` queue error sent valid tickets to CPVTier1 instead of AI2CO; investigation was promised, with no fix confirmed. The tracker discussion calls for one Tango requirements tracker plus a separate GoBig tracker for non-Tango dependencies, with Darsh coordinating ticket/status/owner updates and ETA review.

**Sources:** [November 18 Slack: GoBig credential configuration updated](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795026925959879>); [November 18 Slack: NVSwitch runbook retest verified](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795028899721639>); [November 18 Slack: FRMS fallback delay and mitigation](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795036499517759>); [November 18 Slack: fallback PR scope and additional requests](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795040182129219>); [November 18 Slack: deployment pending and scope clarification](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795041254734169>); [November 18 Slack: three escalation stories created](<https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1795053522101979>); [November 18 escalation-flow review: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpaAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 Tango platform walkthrough: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpcAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 ROMA post-handover standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpWAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 Asgard/GoBig standup: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpXAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 18 project-tracker discussion: Zoom AI summary](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAQSDpbAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [November 19 Slack: service-team Jira follow-up tracked](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795084627238199>); [November 18 Slack: pre-handover NVSwitch tickets in wrong queue](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1795051802583029>).

### November 18, 2026: incremental update

New source evidence from November 17–18. Reported tests and recovery are attributed to source authors; no project-system actions were performed in this review.

- **Authoring release refresh recovered:** the Test Labs V4 release page served an old cached revision after a Git timeout, blocking activation and NVSwitch testing. Niklas reported recovery after restarting authoring. Incident TANGO-777 and resilience follow-up TANGO-962 are distinct; a permanent fix is not confirmed.
- **NVOS configuration still blocks testing:** a connectivity check stopped before SSH because the configured credential payload lacked its NVOS section. TANGO-963 tracks configuration and an authorized connectivity retest. No credential values or secret locations are reproduced here.
- **Interim service escalation is now directed:** Darsh instructs routing service-team cases back to AI2CO with a timeline message to create a Jira SD ticket for the relevant team. Jira monitoring integration still needs a tracked requirement with Tango/C&C/Otter.
- **Tool readiness:** TANGO-840 and TANGO-527 were again requested before ingestion. The reread kill-switch and TANGO-921 threads contain no new closure.

**Sources:** [November 18: release-refresh recovery and TANGO-962](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794982702001639>); [November 18: NVOS credential-loading block / TANGO-963](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794988061436129>); [November 18: interim service-team routing instruction](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794996719190229>); [November 18: outstanding tools/connectivity](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794997376491679>).

### November 17, 2026: incremental update

New evidence from November 14–17. Slack statements and emailed portfolio content are distinguished from Zoom AI meeting summaries. Source-reported tests were not independently rerun.

- **Kill switch remains unavailable:** on November 16, Hesam said infrastructure and Production releases plus testing were still required. Labels to defer ingestion or disabling one runbook were suggested alternatives, not verified operating controls.
- **Tracker dates are targets:** TANGO-508 post-handover migration had a November 13 target; context-aware matching had November 16; TANGO-688 hold/release had November 18. TANGO-229 is linked for matching. Hesam reported updating the tracker on November 17, but the retrieved thread does not confirm completion or new dates.
- **TANGO-920:** runbook-discovery bug PR is merged, pending deployment. This is separate from TANGO-921 eligibility compatibility, whose tracked thread has no new closure.
- **Credential loading:** an NVSwitch request failed before SSH because the shared loader required an ILOM object. Discussion supports separating NVSwitch and ILOM loading by platform. Implementation and validation remain unconfirmed; E6 connectivity/ILOM tooling still needs an ETA.
- **NVSwitch fallback:** Darsh requested AI2CO as receiving team and `procedureMetadata.team` when Generic Manual Triage is used, plus one final timeline message. A suitable CHS-specific procedure should later route directly to CHS. SOPs, YAML, mocks and tests must be updated together.

**Sources:** [November 16: kill switch not ready](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794866290641709>); [November 16–17: tracker follow-up](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794851359065139>); [TANGO-920: merged, pending deployment](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794536587301849>); [November 16: NVSwitch credential-loader dependency](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794848020227349>); [November 16: E6 connectivity follow-up](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794865585822479>); [November 16: NVSwitch routing instructions](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794887182772839>).

#### Overview context retained from the prior review

**Current operating limits, reviewed November 17:** the kill switch is not established as ready, TANGO-920 is merged but awaiting deployment, and NVSwitch fallback/credential changes are requested. TANGO-921 closure remains unverified. [November 16: kill switch not ready](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794866290641709>); [November 16: NVSwitch routing instructions](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794887182772839>); [TANGO-920: merged, pending deployment](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794536587301849>).

### November 14, 2026: incremental update

- **Eligibility handoff:** FRMS reproduced the string-versus-enum mismatch on November 13. FRMS and Otter reportedly adopted enums under BESA-28915/CHSSW-721; Tango still sends strings for custody and physical_access. Mayank tracks the matching change as TANGO-921. Deployment and successful handoff remain unverified. This supersedes the earlier tentative root-cause wording.
- **Inventory authority:** Mayank confirms Tango uses Inventory API, not FRMS position details. A test that changed only FRMS handover data produced inconsistent routing. This is a test-data consistency lesson, not proof of a production synchronization defect.
- **SCU coverage:** Hajar reports AI2CO-1667 now contains stories for 198 error codes, with AI2CO-1668 for SCU research. Story creation does not establish implemented runbooks.
- **Release dependency:** Jira-related runbook changes depend on an upcoming Tango Production deployment. A HoPS change was reverted after premature merging. Do not infer release activation from merge status.

**Meeting-summary evidence:** November 12–13 summaries report a batch PowerOn tool to reduce per-device execution-limit pressure; cloud-to-Tango agent pairing remains an architecture/backlog issue; LSEC handling needs both Hub deployment and Tango allowlisting. These are AI summaries, not verified implementation contracts.

**Sources:** [November 13: FRMS reproduction and contract diagnosis](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794599676735399>); [November 13: Inventory is Tango’s authoritative source](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794592655381319>); [November 13: 198 SCU error-code stories](<https://oracle.enterprise.slack.com/archives/C0C2LFM81RQ/p1794573090664449>); [November 13: Jira changes require coordinated Tango release](<https://oracle.enterprise.slack.com/archives/C0CB36C2YG6/p1794608554482209>); [Zoom AI summary received November 12: Asgard standup](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAK6VuOAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>); [Zoom AI summary received November 13: Asgard standup](<https://outlook.office365.com/owa/?ItemID=AAMkADRjYjY0YzU2LTUyNjItNDJkMS04NTVjLWQ0M2U5MWNkNmFiMABGAAAAAABzkJc7HpYjQbcUXTNelTWWBwCZCp%2B%2F6PoRSrFAokgvnKi1AAAIyVupAACZCp%2B%2F6PoRSrFAokgvnKi1AAAK6VuQAAA%3D&exvsurl=1&viewmodel=ReadMessageItem>).

### November 12, 2026: initial research snapshot

Initial findings, risks, open questions and source links. Newer entries supersede older status where they differ; stable project explanations have moved to the overview above.

#### Known issues and limits

- November 3: an AQ lock prevented Kafka consumption and UI job visibility. A backend restart mitigated the backlog. TANGO-792 tracked a fix, but permanent deployment was not established by the reviewed evidence.
- November 12: Tango completed HOST_LINK_REPAIR assessment, but C&C rejected eligibility requirements as unrecognized enum values. A schema/version mismatch is the reporter’s diagnosis, not a confirmed root cause.
- TANGO-527: E6 host/ILOM connectivity remains dependent on environment, timing, and infrastructure coordination. The November 12 thread does not establish completion.
- Timeline delivery recovered for one repair after a consumer incident, while other partitions still lacked events. Do not describe the incident as fully resolved.

#### Ownership and management questions

Source-identified contacts: Mayank Jikadara for Tango integration and runbook coordination; Niklas Zwingenberger for the queue incident; Darsh Parikh and Hajar Belmehdi for AI2CO runbook coordination. These contacts do not establish a formal service RACI.

**Recommended acceptance evidence:** one correlated repair ID across request, Tango execution, result, C&C transition, Otter work order, and event-history readback; separate test cases for Vera Rubin and E6, and for pre/post-handover.

#### Evidence

- [October 22: protobuf and CloudEvents contract references](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1792703216979039>)
- [November 3: Tango queue lock incident](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1793695977343999>)
- [November 12: failed Tango → C&C → Otter handoff](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1794509255789039>)
- [November 12: E6 connectivity and delivery dependencies](<https://oracle.enterprise.slack.com/archives/C0B0GAXHHC4/p1794477679930229>)
- [November 4: OTS evidence needed for Repair V2 migration](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1793833262989349>)
- [October 23: timeline consumer incident and partial recovery](<https://oracle.enterprise.slack.com/archives/C0BUQLCB724/p1792741459367289>)

---

Facts are attributed to source discussions and labeled meeting-summary evidence. Inferences and recommendations are labeled. Reported tests are tests described by source authors; no project systems or deployments were tested in this review. Follow the checkpoint in the index for updates.
