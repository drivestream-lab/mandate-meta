# Implementation plan: INIT-MANDATE-001

> Walk-time plan for building Mandate. Product intent: `prd/INIT-MANDATE-001.md`. Design: `prd/INIT-MANDATE-001-engineering.md`. Durable spec for the code: `mandate/docs/specification/`. Exported 21 Nov 2026.

## 1. What this initiative delivers

Mandate built to completion (every capability up to phase 3) as one initiative against the whole engineering-ready PRD, in nine product waves, followed by a sandbox fix stage and a Conduit fix stage. Programme two (phase 4) is a later initiative.

## 2. How it is built

- Built by a Claude Code swarm (engineering-ready PRD PL-16, REQ-120): a stateless lead per round, builder subagents in their own worktrees (at most 4 at a time from W2, KD 28 Nov 2026), and challengers on a different model. From W2, agents run on low-cost models: Sonnet by default, Haiku for mechanical work, and no Opus unless KD approves a specific task (KD, 30 Nov 2026). One pull request per WorkManifest task, about 400 changed lines, into `develop` (ADR-021).
- A task PR merges through the builder App only when `mandate-runner`'s check `mandate/build-verified` passes on its head and one challenger approved that head. From 2 Dec 2026 every task PR needs exactly one challenger, including protected and trust-critical paths and the fix for a red develop (KD; `mandate-verify` #20). The wave PR keeps the challenger App's signoff review.
- Each wave closes with a PR from `develop` into `main`, signed by the challenger App after the verifier checked the deployed evidence (PL-16 BP-10: no person's account in the flow). The merge into `main` waits for KD, and the next wave starts only after `main` moves.
- Wave B0 comes first and builds the swarm itself (runner, Apps, rulesets, agent definitions); its PRs merge through the Apps like every other PR (PL-16 BP-10).
- Tested against the real Paperclip and real GitHub sandbox repos; nothing is faked (ADR-017).
- Branches: `feature/INIT-MANDATE-001-w<n>-<task-slug>` (ADR-025).
- `mandate` repo guide for Claude Code: `mandate/CLAUDE.md`.

## 3. Product waves and manifest waves

The product PRD names nine waves. This manifest follows prayog's `W0, W1, ...` numbering, so product wave 1 is split in two: the part that does not depend on phase 0 platform behaviour, and the part that does.

| Product wave | Manifest wave | Scope | Starts when |
| --- | --- | --- | --- |
| Build mode | **B0** | The swarm itself: `mandate-runner` in `mandate-verify`, the builder and runner Apps, rulesets, agent definitions, the lead's section of `CLAUDE.md`, `make swarm` | Preflight passed |
| W1 Walking skeleton and project layout, part a | **W0** | Layout, checks, kernel, database, ledger, outbox, local stack, Paperclip client, test agents, programme readiness, gate brief and sealed call | B0 merged |
| W1 Walking skeleton and project layout, part b | **W1** | Signoff reading and the required check, revised and stale voiding, signed evidence, check-gated merge, the walking-skeleton end-to-end journey | Preflight (four checks) passes |
| W2 Intake to accepted PRD | **W2** | Mandate moved onto contract v3 (signoff, labels, REVIEWERS), the pinned contract, roles and hiring, the step engine, context at level 0, untrusted content marked, GitHub issue copies (brought forward from W4, KD 28 Nov 2026); from 1 Dec 2026, the PM lane walked by persona agents in Paperclip on contract rc.5 (brief, outline, PRD candidates, PM readiness, promotion, PRD merge), with the builder and challenger loop, versioned personas and the default policy | W1 closed; `prayog-skills` `v3.0.0-rc.1` tagged and mandate-sandbox on v3 (both 30 Nov 2026); mandate-sandbox on `v3.0.0-rc.5` (1 Dec 2026) |
| W3 Spec to released waves | W3 | Planned when W2 closes | |
| W4 Triage, bugs, enhancements and repos | W4 | Planned when W3 closes | prayog contract v3 tagged before W2 |
| W5 Policy and control tower | W5 | Planned when W4 closes | `paperclip-plugin-rules` ready |
| W6 Earning autonomy | W6 | Planned when W5 closes | |
| W7 Breadth | W7 | Planned when W6 closes | |
| W8 Process and context | W8 | Planned when W7 closes | |
| W9 Operational hardening | W9 | Planned when W8 closes | |
| Sandbox fix stage | | Every journey live on `mandate-sandbox`; fixes merged | W9 closed |
| Conduit fix stage | | Conduit onboarded and delivered by Mandate; fixes merged | Sandbox stage passed |

W0, W1 and W2 are in the manifest below. Each later wave is planned, and added to a new revision of this plan, when the wave before it closes.

## 4. Preflight dependency

W1 tasks rest on four platform behaviours proven by preflight (`planning/preflight-report.md` when merged): the required check `mandate/gate-decision` blocks a merge into `develop` until it passes, for an org owner too (ADR-025, ADR-026); a signoff (label, attested Approve, ready) is readable and Mandate's App can write all three (ADR-006); a reusable `mandate-verify` workflow attests runs and an edited caller fails signer verification (ADR-007); Mandate works in Paperclip inside its own run, with reduced permissions (ADR-001). If any check fails, W1 waits for a design decision; W0 is unaffected.

## 5. Upstream changes this initiative needs

| Change | Repo | Needed by |
| --- | --- | --- |
| ~~Add `workflows/` to the standard package table~~ Not needed: workflows live in `engine/workflows/` (KD, 27 Nov 2026) | `python-services-rules` | None |
| Contract v3: gate nodes with a class, nine kinds, deciding roles | `prayog-skills` (parallel initiative) | Done: `v3.0.0-rc.1` at `39ed681`, accepted by KD on 30 Nov 2026 with epic #45 still open; `v3.0.0-rc.5` at `3a49701` (1 Dec 2026: PM readiness, PE `ground-prd` in the spec lane, PRD candidates and promotion, ready PRs, walk-time papers dropped at gates) |
| Adopt contract v3: pin, labels, REVIEWERS, ruleset with `mandate/gate-decision` bound to App 5832609 | `launchpad` | Done: `v0.5.40-rc.1` at `c238676`; mandate-sandbox applied on 30 Nov 2026 (meta #724, svc #108, rulesets 28386784 and 28386787); harness pin moved to rc.5 with `v0.5.40-rc.5` on 1 Dec 2026 (meta #1500, svc #138; rulesets and labels not re-applied, so the `mandate-lab` bypass stays) |
| `paperclip-plugin-rules` repo and `profiles/paperclip-plugin.yaml` | new repo, `prayog-skills` | Before W5 |
| Launchpad authenticates as a GitHub App | `launchpad` | Before the Conduit fix stage |

## 6. Wave B0: the build swarm

B0 builds the swarm that builds Mandate (engineering-ready PRD PL-16). **Done 27 Nov 2026; merged into `main` by KD (`mandate` PR 9).** Evidence for every row: the build log (`mandate` issue 8). How it works now: `mandate/CLAUDE.md` and the `mandate-verify` README.

**Identities** (created 21 Nov 2026; keys, App ids and installation ids in `~/.mandate/secrets/build/<app>/`):

| App | App ID | Role |
| --- | --- | --- |
| `mandate-builder` | 5860819 | Lead and builders: push branches, open task and wave PRs, merge task PRs into `develop` |
| `mandate-challenger` | 5860827 | Challengers: Approve or post findings on the head commit |
| `mandate-runner` | 5860839 | The runner only: post `mandate/build-verified`, open bug issues |

| Task | Repo | Delivers | Status |
| --- | --- | --- | --- |
| B0-01 Runner service | `mandate-verify` | `mandate-runner`: a plain-Python service (no model) in a container joining the existing `lab_local` network, with its own compose file and pinned config (`config/mandate-runner/runner.toml`) in `mandate-verify`, polling open PRs on `mandate` and `mandate-control-tower` every 30 seconds | Done (`mandate-verify` PRs 2 to 6, 8) |
| B0-02 Deploy and freeze | `mandate-verify` | After every merge into `develop`, the runner deploys that head to the lab stack and runs every journey built so far against the sandbox repos | Done (`mandate-verify` PR 7) |
| B0-03 Rulesets | `mandate`, `mandate-control-tower` | On `develop` and `main`: pull request required, 0 approvals, required check `mandate/build-verified` from App 5860839, no bypass actors. Applied by KD (a human action: the swarm never changes the controls on its own work) | Done: develop on `mandate` and `mandate-control-tower`; `main` left for later (KD) |
| B0-04 Swarm definitions | `mandate` | `.claude/agents/` (builder, challenger, second challenger (retired 2 Dec 2026), verifier, integrator), the lead's section of `CLAUDE.md` (how a task moves), a git credential helper and `as_role.sh` that mint the role's App token, `merge_task.sh`, `labels.sh`. No unattended loop: KD decided on 27 Nov 2026 that the lead is a session working this plan with KD (`make swarm` was built in mandate PR 3 and removed) | Done (`mandate` PRs 3, 7); no unattended loop (KD) |
| B0-05 Dry run | `mandate` | The mandate B0 PR itself (with the build-log issue template and labels) run end to end through the flow | Done (`mandate` PR 7, through the full flow) |

## 7. Wave W2: intake to accepted PRD

Planned 30 Nov 2026, when KD lifted the pause; replanned 1 Dec 2026 (KD) after the contract moved to rc.5 and KD set the W2 goal. **Goal:** a fleet of persona agents in Paperclip walks the PM lane of the pinned contract on mandate-sandbox-meta like a human team, and KD judges that the experience matches his own human walk of the same contract: the lead's brief, the outline, PRD candidates, readiness by the PM challenger, promotion, and the PRD merge into develop as the gate. The Delivery Coordinator (Mandate's Paperclip agent) assigns each step; agents decide and record why; the default policy holds only forge actions for a human go. Requirements: REQ-03, 04, 05, 06, 08, 09, 10 to 13, 21 to 27, 29, 30, 32 to 35, 38, 44, 68, 104, 123 (product PRD section 15, as merged on 1 Dec 2026).

**Inputs fixed for W2.** The delivery contract is `prayog-skills` `v3.0.0-rc.6` (`54792fb`), paired with launchpad `v0.5.40-rc.6`, which mandate-sandbox runs from 4 Dec 2026 (meta #1677, svc #143, merged by `mandate-test` on KD's instruction). rc.5 (`3a49701`, 1 Dec 2026) and rc.1 (`39ed681`) are history: W2-01 to W2-13a were built on rc.1, W2-14 to W2-23 on rc.5. rc.6 keeps the attestation, labels and REVIEWERS rules and changes the PM lane: `lanes` and `decision_kinds` (promote, shape and exposure are owned by the product manager and always asked), a shared manifest spine and a `handoff` mapping (readiness `recommend.action` to an outcome), node lanes, readiness `pass` going to write-prd and write-prd's `promoted` edge to the PR action, the outline dropped at promote, the question log as `## Q{n}` blocks with `applies-to`, the promote question asked in readiness, and `walk_check.py` required at the prd sign. Mandate's own repos (mandate, mandate-meta) stay on their v2 harness (`v0.5.6`) until a separate v3 migration after W2 (KD, 4 Dec 2026). mandate-sandbox keeps `sdd-governed` bound to App 5832609, with `mandate-lab` as its only bypass actor.

**How W2 runs.**

- At most 4 builders at a time. Every task has one challenger (KD, 2 Dec 2026). Where the design is open (W2-16, W2-18, W2-20) a design note comes first, discussed with KD and reviewed by the challenger before code. On gate, merge, ledger and test changes the challenger also checks that no test or assertion is weakened. The lead discusses open design questions with KD, with examples and a recommendation, before starting agents on them (KD, 1 Dec 2026).
- Fix rounds run only the journey sets the change touches, plus `make check-ci`, `make test` and `make verify`; the full journey sets run once on the final head.
- Models: builders, verifier and challengers on Sonnet; Haiku for mechanical work. No Opus unless KD approves a task. Sandbox role agents in Paperclip run on a low-cost model (Sonnet 5.5 for the role agents, a smaller model for the Delivery Coordinator).
- Spend: KD said on 1 Dec 2026 not to stop W2 for credits; the low-cost model rule still applies.
- On mandate-sandbox everything is done through agents: role agents' commits and pull requests go through one existing `mandate-test` pool App (never `mandate-lab`, never Mandate's gate App), and only Mandate's App merges (engineering PRD CTR-12, EOQ-10). The swarm keeps its own Apps for building Mandate.

| Task | Delivers | Depends on | Builder | Review | Status |
| --- | --- | --- | --- | --- | --- |
| W2-01 Signoff on contract v3 | v3 attestation, digests and labels in signoff, voiding and the skeleton; W1 journeys green on v3 | | Sonnet | Design review, two challengers | Merged (#36) |
| W2-02 Pinned contract | Load the contract and workflow at the pinned commit; ids, gates, kinds, standards from it; readiness against the v3 pin | | Sonnet | One challenger | Merged (#40); moves to rc.5 in W2-14 |
| W2-03 REVIEWERS | Blocking and advisory paths, thresholds and `hold`, read from develop, enforced in the gate check | W2-01 | Sonnet | Design review, two challengers | Merged (#53) |
| W2-04 Roles and hiring | Versioned role cards; hiring as a recorded Paperclip question; agents only in their role; only people and role agents hold gates | | Sonnet | One challenger | Merged (#38) |
| W2-05a to 05e Step engine | Workflow model and step rules, work item pin and storage, the engine, roles in the running app with the assignment cross-check and stall escalation, outside content marked in production | W2-02 | Sonnet | One challenger | Merged (#41, #42, #44, #49, #43); rebuilt as short per-step workflows in W2-20 (engineering PRD AD-4) |
| W2-05f Resume after a gate | The engine moves past a decided gate | W2-05 | Sonnet | Two challengers | Merged (#56) |
| W2-06 Outline intake | Lead-only outline submission | | | | **Deleted 1 Dec 2026** (KD): replaced by the brief and the PM builder's outline in W2-20 |
| W2-07 Engineering readiness | Principal-engineer readiness before the PRD gate | | | | **Deleted 1 Dec 2026** (KD): readiness is the PM's (W2-20, W2-21); grounding moves to W3 |
| W2-08 Context level 0 | MCP answers citing repo, path, lines and commit; stale answers say so; usage record per answer; never judges | | Sonnet | One challenger | Merged (#37) |
| W2-09 Untrusted content | Outside content marked untrusted in every brief and agent input, shown raw beside any summary, the mark carried to derived content | | Sonnet | One challenger | Merged (#39) |
| W2-10 GitHub issue copies | One issue per work item keyed `{initiative}/{id}`, one way only, through Mandate's App | W2-05 | Sonnet | One challenger | Merged (#51) |
| W2-11a Sandbox cleanup | Remove the W1 leftovers and the v2 folders on mandate-sandbox, through Mandate's v3 check | W2-01 | Haiku | One challenger | Done live (folded into the old W2-11b run) |
| W2-11b Sandbox journeys | The script-driven verify of the old flow | | | | **Deleted 1 Dec 2026** (KD): replaced by W2-22 |
| W2-12 Labels match the gate | No approved label or App Approve on a PR the gate refuses; a void removes the approved label | W2-03 | Sonnet | Two challengers | Merged (#57); its convert-to-draft rollback is removed in W2-14 |
| W2-13a Wiring check | Explicit DI bindings and a start-up wiring check | | Sonnet | One challenger | Closed unmerged (PR #60); its idea is rebuilt in W2-13 |
| W2-13 Greenfield cleanup | Delete what the new model no longer uses, so W2 builds on a clean base (KD, 2 Dec 2026): the walking-skeleton runner (runner service, `WalkingSkeletonWorkflow`, `GatePollingWorkflow`, skeleton models, the `RUNNER_POLL_ISSUE_IDS` setting, the trusted-skeleton record and `SkeletonExemption`, `readiness_rules`, `verify_walking_skeleton.py`, the walking-skeleton-record journeys, `tests/agents/sandbox_coder.py`); the old step engine (`step_workflow`, `step_runner_service`, `step_rules`, `gate_resume_service`, `temporal_step_starter_service`, `step_models`, engine-specific journeys); the old outline intake (`outline_intake_service`, `outline_rules`, `intake_models`, unused `programme_change_rules`); the old readiness (`readiness_service`, `question_rules`, `readiness_models`, its journeys, `tests/agents/pm_answerer.py`); the old verify scripts (`verify_intake_to_prd.py`, `sandbox_cleanup.py`, `programme_pin.py`). Rebuild explicit DI bindings and the start-up wiring check without the skeleton poll setting. Kept: kernel, ledger, outbox, inbound, gates, release, programmes, roles, assignment watch, contract loader, work-item storage, issue copies, context, untrusted marking, and the gate journeys. As-built rows say replaced and by what | | Sonnet | One challenger | To do |
| W2-14 Mandate on rc.5 | Pin `3a49701`; read PRD candidates and promotion, artifact lifecycles (papers dropped at gates), question `options`, the `ground-prd` node, ready PRs. PRD gate rule: only the promoted PRD with no blocking question open passes, read from the ledger. Remove W2-12's convert-to-draft | W2-13 | Sonnet | One challenger | To do |
| W2-15, W2-16, W2-19, W2-21 | Folded on 2 Dec 2026 (KD: keep W2 simple): cleanup into W2-13, the PRD gate rule into W2-14, policy v0 into W2-18, agents running skills into W2-20 | | | | Folded |
| W2-17 Personas v0.1 and deploy | PM builder and PM challenger `AGENTS.md` in `mandate`, thin (stance and never-rules; the skills hold the procedure); Mandate deploys the pinned version into the two Paperclip agents and stamps it on every run; KD reviews the text first | | Sonnet | One challenger, plus KD's review of the persona text | To do |
| W2-18 Forge with a human go | Policy v0 as a versioned file with one rule, every forge action waits for a human go; the forge service reads the skill's `handoff.forge`, waits for the go, then commits the allowlisted files and opens the ready PR through the existing `mandate-test` pool App, attributed to the acting agent and recorded; agents hold no credentials and never merge | W2-14 | Sonnet | Design note with KD, one challenger | To do |
| W2-20 LaneWorkflow running the PM lane | One generic, extensible `LaneWorkflow` that interprets the pinned contract's lane graph by block type (`step`, `review`, `gate`, forge in W2; `parallel` and `loop` in W3), blocks registered as plugins, continue-as-new after every block, position and decisions in Postgres; roles resolved at run time to the hired agent and its persona. On the PM lane: a brief starts an initiative; the Delivery Coordinator assigns `write-outline` and `write-prd` to the builder and `run-readiness` to the challenger; each agent's Paperclip workspace has mandate-sandbox-meta at its pin with the rc.5 skills and returns a structured result with a reason per decision; up to 3 rounds; the initiative id comes when the outline passes the challenger; promotion; forge points through W2-18 | W2-14, W2-17, W2-18 | Sonnet | Design note with KD, one challenger | To do |
| W2-22 Live PM-lane walk | Black-box on mandate-sandbox: a brief in Paperclip becomes a promoted PRD merged into develop, nothing scripted beyond the brief; evidence posted for KD to compare with his own walk; then the wave close | W2-20 | Sonnet | One challenger (wave close) | To do |

| W2-24 Mandate on rc.6 | Load the rc.6 contract and workflow (lanes, decision kinds, manifest spine, handoff mapping, node lanes, the superseded-prd drop); read readiness from its report manifest; read the `## Q{n}` question log; a promote needs the PM's recorded `promote_decision`; write-prd's promote ends on `promoted`; the outline stays until promote | W2-14 | Lead | Unit tests now; journeys and the challenger at W2 close | On PR #74 (`2cd251f`), deployed to the probe |
| W2-T0 A generic engine | Remove the PM lane from the engine: no skill, node, artifact, path, outcome, mode, decision kind or persona named in code. The workflow edge of the handoff outcome routes; artifact templates give paths; the skill picks its own mode; the pin's validators judge manifests. A test fails if any pin value appears as a literal in `src/`; the spec lane of rc.6 runs through the engine in unit tests with no code change | W2-24 | Lead | Design note with KD, unit tests | To do (first) |
| W2-T1 A desk per repo | Onboarding creates one Paperclip project per programme repo, each with a local-path workspace on a shared volume; the node's `profile` picks the desk (meta for the PM lane, the service repo for spec and implement) | W2-T0 | Lead | Unit tests; verified live | To do |
| W2-T2 Workspace activities in the forge | Prepare (clean `develop`, the item's branch, submodule, folder owned by the agents' user), read changes within the node's artifacts, commit through the App; behind one port (shared volume now, a Paperclip workspace job later) | W2-T0 | Lead | Unit tests; verified live | To do |
| W2-T3 Steps as conversations | The step issue lives in the repo's project and stays open across turns; Mandate reads each turn end (comments, cards, run disposition, the handoff in the desk) | W2-T1, T2 | Lead | Unit tests; verified live | To do |
| W2-T4 Turn reader and intent agent | Rules classify a turn (question, handoff, refusal, off-contract), a model only when unclear; the intent agent proposes the next move from the pin and Mandate checks it against the desk and branch; a human-only card is sent back to be re-asked | W2-T3 | Lead | Design note, unit tests | To do |
| W2-T5 The owner answers through a teammate | Question to decision kind to owner persona (`decision_kinds`) to a teammate of that persona other than the asker; Mandate answers the `not_creator` card inside a Delivery Coordinator run after the window; a person may answer any card | W2-T4 | Lead | Unit tests; verified live | To do |
| W2-T6 Staffing rules | Persona from the node's lane and the catalogue; author, judge and answerer of an artifact are different agents; who wrote each artifact and who asked each question is recorded | W2-T0 | Lead | Unit tests | To do |
| W2-T7 The pin's validators as checks | The forge runs the pin's scripts in the desk after a step and at gates (outline, PRD, readiness, `walk_check` at the prd gate); the gate-to-script map is in the forge policy file, not code | W2-T2 | Lead | Unit tests; verified live | To do |
| W2-T8 Step text and personas | Ask the owner with a `not_creator` card through the agent's API tool; personas answer as owners; the never-ask rules go | W2-T5 | Lead | KD reviews persona text | To do |
| W2-T9 Remove what this replaces | The decider writing answers into the question log, inputs attached as documents (the brief stays), the readiness signals code | W2-T0 to T8 | Lead | Unit tests | To do |
| W2-T10 Rewalk | Journeys updated, probe test leftovers cleaned, the full PM walk on the probe for KD to verify | all above | Lead | One challenger (wave close) | To do |

Order: W2-13 first; then W2-14 and W2-17, in parallel; then W2-18; then W2-20; then W2-22 and the wave PR into `main`. From 4 Dec 2026: W2-24, then W2-T0; then T1, T2 and T6; then T3, T4, T5, T7, T8 and T9; then the rewalk (T10) on the probe for KD to verify. A lane is the stretch of the contract graph between two blocking gates; adding steps, agents or skills to a lane is a contract, role-card and persona change, not engine code (KD, 2 Dec 2026).

**Decisions taken during W2 (30 Nov 2026).**

- W2-05 is split into 05a (workflow model and step rules), 05b (work item pin, artifacts and stop storage, with a migration applied by the lab deployer), 05c (the engine), 05d (roles in the running app, the assignment cross-check and stall escalation) and 05e (outside content marked in production).
- Assigning step work (amends EOQ-07, KD): Mandate's Paperclip agent may assign tasks to agents, and nothing more; it still cannot create agents or skills or configure agents. Readiness checks exactly that permission set. Mandate assigns a step only to the agent the ledger shows hired into that role on that programme and records each assignment; the sweep compares Paperclip's assignments with the ledger and escalates any it cannot explain; an assigned step that does not start in time escalates (J-21). The check moves into `paperclip-plugin-rules` in W5.
- Role cards live in the meta repo at `config/roles/{role}.yaml`, read at the programme's pinned meta commit.
- The outline and PRD standards are read from `skills/sign-gate/SKILL.md` at the pinned commit (W2-06), since `delivery-contract.yaml` at rc.1 does not carry them.
- The sweep journey (unguarded merge detected and reverted) merges as App `mandate-lab` (5832212), the only bypass actor KD added to `sdd-governed` on the sandbox repos; a Launchpad re-apply removes it.

**Decisions taken during W2 (1 Dec 2026, KD).**

- The goal of W2 is the PM lane walked by persona agents in Paperclip, comparable to KD's human walk of the same contract; KD judges both. Advisor agents (for example a market analyst) are out of W2 (product OQ-15).
- Each role is a builder and a challenger (like a junior and a senior); in the PM lane the challenger's work is `/run-readiness`. The round limit is 3.
- Skills (prayog-skills) say what a step does; versioned personas (in `mandate`, synced into Paperclip) say how a role thinks; the meta repo holds programme facts. Personas start from a research-backed template and are improved by version.
- Mandate's Paperclip agent is shown as the Delivery Coordinator. It assigns work and judges nothing; the Mandate service is the brain and the referee. Agents may consult each other directly; Mandate records it.
- Default policy v0: automated, every forge action held for a human go, versioned in `mandate`; thresholds and owner policy come in W5.
- Forge actions on the sandbox go through an existing App only; the PRD and engineering PRD were updated to match (mandate-meta #14 and #15).
- W2-06, W2-07 and W2-11b are deleted and their code removed (W2-15); the work they covered is rebuilt from the ground up in W2-14 to W2-22.
- The step engine breaks AD-4 (one long Temporal workflow per item) and is rebuilt in W2-20.
- Incident: on 1 Dec 2026 two sandbox harness PRs (meta #1500, svc #138) were merged under KD's account after an empty App token fell back to a stored login. KD accepted the merges on the throwaway sandbox. The engineering PRD now forbids it (ER-13).

**Decisions taken during W2 (3 and 4 Dec 2026, KD).**

- Scope of the GitHub process: on Mandate's own repos (mandate, mandate-verify, mandate-meta) who committed is not enforced while Mandate is being built, and gh and the configured Apps may be used. The strict process applies only on mandate-sandbox-meta and mandate-sandbox-svc: Apps only (the forge through pool App `mandate-test-2`, gate decisions and merges through `mandate-test`), plus allowed humans who join the team.
- Policy v0: at every manual point Mandate posts a notice on the item and waits a window (10 minutes by default, 6 seconds in the probe runs); if no person comments or holds the item, the intent-decider makes the call. Mandate is not a human following the delivery contract: it may take the calls a human would, and the contract itself does not change. The cheapest model (Claude Haiku 5.5) runs every agent: plumbing first, quality later.
- Fleet: hiring is the enrolment record, with no approval step. Onboarding creates the Delivery Coordinator (process runtime, assign-only). The one manual step per programme is a person creating the company-shared Claude account in Paperclip; Mandate binds every Claude agent to it. Re-running `POST /api/v1/programmes` reconciles the fleet in place and never deletes.
- The wave reuses the lab Postgres and Temporal (database `mandate_wave`, namespace `mandate-wave`): purge, never tear down. One Paperclip company per programme; the probe company on :3190 runs the W2 walk, and the lab company is never touched by hand.
- Fast loop: live fixes go on one working PR with `make check` and unit tests, the branch image is deployed to the probe, KD verifies in Paperclip; full journeys, the challenger review and the merge run once the walk is stable, then a final end-to-end run.
- rc.6 everywhere the W2 walk runs (4 Dec): the sandbox pin moved by PR through the Apps; the agents' skills follow by re-running onboarding (not mid-walk).
- The team model (4 Dec): Mandate is the lead. It understands each turn, decides the next move from the handoff and the pin, delegates it to the right persona agent, and checks the result against the contract. The agents are team members: each has a persona, uses the skills and understands what it is doing; they improvise how, inside what the pin says. The Delivery Coordinator is Mandate's hands in Paperclip; the intent agent is Mandate's understanding (W2-27); the PM builder and PM challenger do the work.
- One shared meta folder per programme, as a person works in one directory with several tools: every PM agent works in the same checkout, one step at a time. Every step starts from a clean `develop` (`git fetch`, `git checkout develop`, `git reset --hard origin/develop`), then works on its initiative's branch; every step of one initiative's PM lane (rounds, candidates, any runtime) uses that same branch. Preparing the folder is a forge activity, like commit, push and opening the PR: before each step Mandate's forge brings the folder to a clean `develop` (fetch, reset), checks out the initiative's branch with the forge App's latest commits, and initialises the `prayog-skills` submodule; the agent never runs git for this. Agents edit files; the forge App commits them to the branch before the next step (KD chose this over agents committing).
- A skill's question is answered the way a person answers in chat: on the step's thread, by the owner of the decision. PM decisions go to a PM persona agent other than the one that asked; the person keeps the window and may answer there.
- No hardcoding (4 Dec): Mandate's code never names a value the pin defines (skill, node, artifact, path, outcome, mode, decision kind, persona). The sources of truth are the pin's `delivery-contract.yaml` and `workflow.yaml`, the agent prompts (skills and personas), and Mandate's forge and policy files. The architecture must carry every lane of `workflow.yaml` (pm, spec, implement, ops; meta and service repos; `parallel` and `loop` blocks; all kinds), so the engine is made generic first (W2-T0).
- Assumptions checked live on the probe before building (4 Dec, MAN-146 to MAN-151): agents work in a shared local-path desk; a reply wakes the same conversation; each issue has its own session; the agents' user is uid 502, so the forge leaves the desk owned by it; the Delivery Coordinator writes only inside its own runs; the runtime question tool always asks a person, so agents ask teammates with `not_creator` cards through their API tool, which a teammate (through the Coordinator) or a person may answer.
- Learning and governance (review-learnings, persona and policy changes through protected paths) and variety (a rival builder on another runtime) are wanted but out of W2.
- The plan is updated during the wave when the model changes (4 Dec), not only at W2 close.

## 9. WorkManifest

```yaml
apiVersion: prayog/v1
kind: WorkManifest

initiative: INIT-MANDATE-001
metadata:
  title: Mandate, the governor for an autonomous agent delivery organisation
  summary: |
    Mandate built to completion (every capability up to phase 3) as one initiative.
    This revision covers product wave 1 (walking skeleton and project layout) as
    manifest waves W0 and W1, and product wave 2 (intake to accepted PRD) as W2.
    Later waves are added when the previous wave closes.
  playbook:
    - docs/specification/product/mandate-core.md

target:
  org: drivestream-lab
  project: none (project board disabled for Mandate programmes)

defaults:
  initiative: INIT-MANDATE-001
  parent: EPIC
  labels:
    - init-mandate-001

epic:
  id: EPIC
  repo: mandate
  title: "INIT-MANDATE-001: Mandate core"
  codebase: mandate
  spec_path: docs/specification/product/mandate-core.md
  verify_command: make journeys
  body: |
    Build Mandate core against the engineering-ready PRD. One PR per task under
    human review; live tests against real Paperclip and GitHub sandbox repos.

work:
  - id: W0
    kind: issue
    repo: mandate
    title: "Walking skeleton, part a: layout and foundations"
    depends_on: []
    codebase: mandate
    spec_path: docs/specification/product/mandate-core.md
    verify_command: "make journeys -- tests/journeys/onboard_a_programme tests/journeys/decide_blind_first"
    body: |
      Everything in product wave 1 that does not depend on phase 0 platform
      behaviour: the project layout and checks, kernel, database and roles, the
      ledger hash chain, the outbox, the local platform stack, the Paperclip client
      acting inside runs, deterministic test agents, programme readiness from
      Launchpad configuration, and the gate brief with a sealed deciding-role call.
    tasks:
      - id: TASK-W0-01
        implements: [REQ-120]
        depends_on: []
        files:
          - path: .importlinter
            action: modify
          - path: pyproject.toml
            action: modify
          - path: Makefile
            action: modify
          - path: .pre-commit-config.yaml
            action: modify
          - path: src/engine/__init__.py
            action: create
          - path: src/engine/workflows/__init__.py
            action: create
          - path: src/worker_main.py
            action: create
          - path: src/context_main.py
            action: create
          - path: scripts/record_review_decision.py
            action: create
          - path: tests/README.md
            action: create
          - path: tests/conftest.py
            action: create
          - path: docs/specification/as-built/requirements.md
            action: modify
          - path: docs/specification/adr/ADR-014-inside-mandate.md
            action: modify
        exit:
          criteria:
            - "src/ follows ADR-014: engine/, engine/workflows/, worker_main.py and context_main.py exist beside the scaffold's layers; ADR-014 records that workflows live in engine/workflows/ with no change to python-services-rules"
            - "import-linter carries the rules' layer contract plus: engine imports no IO layer, and only engine.workflows may import temporalio.workflow; workflows call activities by typed name, and a unit test checks every activity name is registered in worker_main.py; context_main imports only models, engine and its own infra client; a deliberate violation fails make check"
            - "pyright runs in strict mode over src/ and tests/ with zero errors"
            - "Makefile has the five targets every repo has (setup, check, test, deploy, verify; mandate-verify PR 7) plus journeys for the ephemeral stack; pre-commit runs make check, pre-push runs make test"
            - "tests use a pytest marker req(...) and a check fails the test run when a requirement listed for W0 and W1 has no test"
            - "scripts/record_review_decision.py writes a review decision for a merged PR as a JSON line in the ledger entry format (actor, choice, target commit, version stamp) to a local file; it is run by hand and its output is committed to mandate-meta/ledger-import/ by KD"
          proof:
            kind: command
            command: "make check && make test"
            expected: "exit 0; import-linter reports all contracts kept; pyright 0 errors"
            evidence_expected: "PR body, check output attached"

      - id: TASK-W0-02
        implements: [REQ-54]
        depends_on: [TASK-W0-01]
        files:
          - path: src/models/kernel_models.py
            action: create
          - path: src/engine/kernel/version_stamp.py
            action: create
          - path: src/engine/kernel/idempotency_key.py
            action: create
          - path: src/engine/kernel/clock.py
            action: create
          - path: tests/unit/engine/kernel/test_version_stamp.py
            action: create
          - path: tests/unit/engine/kernel/test_idempotency_key.py
            action: create
        exit:
          criteria:
            - "A version stamp model carries contract, block versions, skills, rules, agent setup, policy revision and Mandate release (ER-05)"
            - "Idempotency keys derive deterministically from work item and step; the same inputs always give the same key (ER-01)"
            - "Time comes from an injectable clock; nothing in engine/ reads the system clock"
          proof:
            kind: command
            command: "make check && pytest tests/unit/engine/kernel -q"
            expected: "exit 0"
            evidence_expected: "PR body"

      - id: TASK-W0-03
        implements: [REQ-55]
        depends_on: [TASK-W0-01]
        files:
          - path: postgres_migrations/versions/create_capability_schemas_and_grants.py
            action: create
          - path: src/database/postgres/schema/ledger/ledger_entry_schema.py
            action: create
          - path: src/database/postgres/schema/runner/work_item_schema.py
            action: create
          - path: src/database/postgres/schema/gates/gate_schema.py
            action: create
          - path: src/database/postgres/schema/outbox/outbox_message_schema.py
            action: create
          - path: tests/journeys/database_roles/test_runtime_role_cannot_rewrite_ledger.py
            action: create
        exit:
          criteria:
            - "One Postgres schema per capability needed by W0 and W1 (ledger, runner, gates, release, programmes, policy, outbox, inbound) with tables owned by mandate_owner"
            - "mandate_app has only INSERT and SELECT on ledger.entries; an UPDATE or DELETE by mandate_app fails"
            - "A trigger rejects UPDATE and DELETE on ledger.entries even for mandate_owner unless the migration is explicitly marked for it"
            - "The migration was created with scripts/create_postgres_migration.sh; lab and test stacks apply it automatically at deploy (the image entrypoint, as the runner already does); a production apply stays a human step with scripts/run_postgres_migration.sh"
          proof:
            kind: command
            command: "make check && pytest tests/journeys/database_roles -q"
            expected: "exit 0; the rewrite attempts are refused by Postgres"
            evidence_expected: "PR body"

      - id: TASK-W0-04
        implements: [REQ-54, REQ-55]
        depends_on: [TASK-W0-02, TASK-W0-03]
        files:
          - path: src/engine/ledger/hash_chain.py
            action: create
          - path: src/models/ledger_models.py
            action: create
          - path: src/business_services/ledger/ledger_append_service.py
            action: create
          - path: src/database/postgres/repository/ledger/ledger_repository.py
            action: create
          - path: tests/properties/test_ledger_chain_detects_any_edit_or_deletion.py
            action: create
          - path: tests/unit/business_services/ledger/test_ledger_append_service.py
            action: create
        exit:
          criteria:
            - "Each entry stores sequence, previous hash, own hash, type, payload and version stamp; a decision entry records actor, role, rung, options offered, choice, reasons, evidence, target version and versions"
            - "Chain verification detects any edited, deleted, inserted or reordered entry (property test)"
            - "A correction is a new entry that references the original"
          proof:
            kind: command
            command: "make check && make test"
            expected: "exit 0; property tests pass across generated chains"
            evidence_expected: "PR body"

      - id: TASK-W0-11
        implements: [REQ-55]
        depends_on: [TASK-W0-03]
        files:
          - path: docker/mandate/entrypoint.sh
            action: modify
          - path: src/configs/postgres_settings.py
            action: modify
          - path: docker/docker-compose.deploy.yml
            action: modify
          - path: README.md
            action: modify
          - path: tests/journeys/database_roles/test_service_runs_as_the_app_role.py
            action: create
        exit:
          criteria:
            - "The image migrates with the owner credentials (mandate_owner) and then starts the service with the app credentials (mandate_app); the running service never holds the owner credentials (ADR-020)"
            - "The env file carries both sets: the app's as the service's connection settings and the owner's as separate migration settings; a missing set stops the start with its name, never falls back to the other (ER-09)"
            - "The deploy stack and the lab both run the service as mandate_app: a journey shows the service's database session is mandate_app and that it cannot rewrite ledger.entries"
            - "The README's lab env table lists both sets of keys (names only)"
          proof:
            kind: command
            command: "make journeys ARGS=tests/journeys/database_roles"
            expected: "exit 0"
            evidence_expected: "PR body"

      - id: TASK-W0-05
        implements: [REQ-55]
        depends_on: [TASK-W0-04, TASK-W0-11]
        files:
          - path: src/business_services/outbox/outbox_dispatch_service.py
            action: create
          - path: src/database/postgres/repository/outbox/outbox_repository.py
            action: create
          - path: src/database/postgres/repository/inbound/inbound_event_repository.py
            action: create
          - path: tests/unit/business_services/outbox/test_state_change_and_action_commit_together.py
            action: create
          - path: tests/unit/business_services/outbox/test_repeated_event_has_one_effect.py
            action: create
        exit:
          criteria:
            - "A state change, its ledger entry and its outbox message commit in one transaction (ER-02, ADR-020)"
            - "The dispatcher delivers and retries outbox messages; a message sent twice has one effect downstream (ER-01)"
            - "A repeated inbound event id is recorded once and ignored after (ER-03)"
          proof:
            kind: command
            command: "make check && make test"
            expected: "exit 0"
            evidence_expected: "PR body"

      - id: TASK-W0-06
        implements: [REQ-02]
        depends_on: [TASK-W0-01]
        files:
          - path: docker/docker-compose.test-stack.yml
            action: create
          - path: scripts/test_stack_up.sh
            action: create
          - path: scripts/test_stack_down.sh
            action: create
          - path: tests/journeys/conftest.py
            action: create
        exit:
          criteria:
            - "make journeys brings up an ephemeral stack (Paperclip from drivestream-lab/paperclip:mandate-baseline-a665ed6 with its own database, Postgres, Temporal) per run and tears it down after"
            - "Two runs at once do not share Paperclip state; GitHub work is namespaced per run in the sandbox repos"
            - "The stack reads the test App's credentials from ~/.mandate/secrets/test/ by path; nothing secret is written into the repo or test output"
          proof:
            kind: command
            command: "make journeys"
            expected: "stack starts healthy, an empty journey session passes, stack is removed"
            evidence_expected: "PR body"

      - id: TASK-W0-07
        implements: [REQ-40]
        depends_on: [TASK-W0-06]
        files:
          - path: src/infra_services/paperclip_service.py
            action: create
          - path: src/models/paperclip_models.py
            action: create
          - path: src/configs/paperclip_settings.py
            action: create
          - path: tests/contract/paperclip/test_writes_carry_a_run_and_an_idempotency_key.py
            action: create
          - path: tests/contract/paperclip/test_unrecognised_release_stops_work.py
            action: create
        exit:
          criteria:
            - "Every Paperclip write by Mandate happens inside a run obtained with POST /api/agents/:id/wakeup and carries X-Paperclip-Run-Id and an idempotency key"
            - "The client refuses to run against a Paperclip release other than the pinned baseline (ER-09)"
            - "Mandate's identity can create issues, post comments, open and read a question and read state; it cannot create agents or skills or assign tasks"
          proof:
            kind: command
            command: "make journeys -- tests/contract/paperclip"
            expected: "exit 0 against the ephemeral Paperclip"
            evidence_expected: "PR body"

      - id: TASK-W0-08
        implements: [REQ-118]
        depends_on: [TASK-W0-07]
        files:
          - path: tests/agents/deciding_role.py
            action: create
          - path: tests/agents/sandbox_coder.py
            action: create
          - path: tests/agents/README.md
            action: create
          - path: src/models/role_output_models.py
            action: create
          - path: tests/journeys/test_agents/test_scripted_agent_returns_a_schema_checked_result.py
            action: create
        exit:
          criteria:
            - "Deterministic real agents run on Paperclip's process adapter with scripts from tests/agents/; they call no model (ADR-022)"
            - "Their outputs are validated against the same Pydantic models Mandate uses; an output that fails its schema counts as missing"
            - "A deciding-role script returns a structured call: option, reasons, evidence cited"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/test_agents"
            expected: "exit 0; a process-adapter agent round-trips a schema-checked result"
            evidence_expected: "PR body"

      - id: TASK-W0-09
        implements: [REQ-01, REQ-02]
        depends_on: [TASK-W0-05, TASK-W0-07]
        files:
          - path: src/business_services/programmes/programme_from_meta_service.py
            action: create
          - path: src/business_services/programmes/programme_readiness_service.py
            action: create
          - path: src/models/programme_models.py
            action: create
          - path: tests/journeys/onboard_a_programme/test_programme_created_from_launchpad_config.py
            action: create
          - path: tests/journeys/onboard_a_programme/test_readiness_names_each_failure_with_its_cause.py
            action: create
          - path: tests/fixtures/onboard_a_programme/sandbox_meta_config/programme.yaml
            action: create
        exit:
          criteria:
            - "A programme is created on a Paperclip project from the meta repo's Launchpad configuration at a commit (repos, roles, decision owner per gate class, workflow version, starting rung)"
            - "Readiness shows every role has a usable agent, GitHub access works for every repo and the pinned workflow loads; each failure is shown with its cause; nothing starts while any fails"
            - "Readiness also checks Mandate's own Paperclip agent cannot create agents or skills or assign tasks: the agent permission flags alone do not deny these on the pinned Paperclip, so the interaction permissions and a company skill-policy deny rule must be set and are checked (KD, 27 Nov 2026)"
            - "PaperclipService is bound in the DI modules here, its first consumer"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/onboard_a_programme"
            expected: "exit 0 against the ephemeral Paperclip and mandate-sandbox repos"
            evidence_expected: "PR body"

      - id: TASK-W0-12
        implements: [REQ-55]
        depends_on: [TASK-W0-11]
        files:
          - path: docker/mandate/entrypoint.sh
            action: modify
          - path: src/configs/postgres_settings.py
            action: modify
          - path: docker/docker-compose.deploy.yml
            action: modify
          - path: README.md
            action: modify
        exit:
          criteria:
            - "Database credentials reach the container as files read by path (ADR-019), not as env values: the owner's are read only by the migration step, the app's by the service; docker inspect and docker exec show no password"
            - "mandate-verify's deployer mounts the lab credential files (a companion mandate-verify PR); the lab env file keeps only non-secret settings"
          proof:
            kind: command
            command: "make journeys ARGS=tests/journeys/database_roles"
            expected: "exit 0"
            evidence_expected: "PR body"

      - id: TASK-W0-10
        implements: [REQ-39, REQ-103, REQ-118]
        depends_on: [TASK-W0-04, TASK-W0-08]
        files:
          - path: src/engine/gates/brief.py
            action: create
          - path: src/business_services/gates/gate_opening_service.py
            action: create
          - path: src/business_services/gates/sealed_call_service.py
            action: create
          - path: src/models/gate_models.py
            action: create
          - path: tests/unit/engine/gates/test_brief_omits_the_call_at_blind_first_gates.py
            action: create
          - path: tests/journeys/decide_blind_first/test_call_sealed_before_the_holder_sees_the_decision.py
            action: create
        exit:
          criteria:
            - "A brief states what is decided, the options with their impact, the recommendation and why, evidence bound to the head commit, and what happens once it is signed off; it is posted on the gate's pull request"
            - "At intent and design gates the brief omits the deciding role's call; at verification and housekeeping gates it shows the recommendation with the evidence"
            - "The deciding role's call is hashed into the ledger before the brief is posted, never appears on the pull request, and is revealed only after the holder's signoff is recorded; a missing or invalid call is retried once, then counts as no call"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/decide_blind_first"
            expected: "exit 0; ledger order is sealed call, then decision, then reveal"
            evidence_expected: "PR body"

    verification:
      check: "make check"
      unit: "make test"
      live:
        applicable: true
        mode: sandbox
        command: "make journeys -- tests/journeys/onboard_a_programme tests/journeys/decide_blind_first"
        covers: [J-01, J-16, REQ-01, REQ-02, REQ-39, REQ-103, REQ-118]
        dependencies:
          - ephemeral Paperclip (pinned image)
          - postgres
          - temporal
          - mandate-sandbox-meta and mandate-sandbox-svc repos
        fixtures:
          - tests/fixtures/onboard_a_programme/sandbox_meta_config/programme.yaml
        prerequisites:
          - "Test App credentials present in ~/.mandate/secrets/test/"
          - "Docker running; the pinned Paperclip image built"
        safe_test_data:
          - "A Paperclip company created per run; GitHub work namespaced per run in the sandbox repos"
        steps:
          - "Run make journeys for the two journey folders"
        expected_observations:
          - "A programme is created from the sandbox meta config and passes readiness"
          - "A blind-first gate opening records the sealed call before the decision and reveals it after"
        evidence_expected: "KD's review of the wave's last PR"
        cleanup:
          - "make journeys removes the ephemeral stack and the run's namespaced branches and issues"
        stop_conditions:
          - "Any journey failure or an unrecognised Paperclip release: stop and report"

  - id: W1
    kind: issue
    repo: mandate
    title: "Walking skeleton, part b: signoff, check, evidence, merge"
    depends_on: [W0]
    codebase: mandate
    spec_path: docs/specification/product/mandate-core.md
    verify_command: "python tests/verify/verify_walking_skeleton.py"
    body: |
      Starts only after preflight passes. A gate is a merge into develop. A PRD pull
      request on mandate-sandbox-meta and one toy wave on mandate-sandbox-svc are each
      signed at L0 blind-first on the pull request (label, attested Approve, ready),
      with the deciding role's call sealed in the ledger and never on the PR. Mandate's
      one required check, mandate/gate-decision, allows each merge only when the
      signoff matches the head; the wave also needs run-signed evidence for that head.
    tasks:
      - id: TASK-W1-01
        implements: [REQ-40, REQ-43, REQ-86, REQ-121]
        depends_on: []
        files:
          - path: src/infra_services/github_app_service.py
            action: create
          - path: src/business_services/gates/signoff_service.py
            action: create
          - path: src/business_services/gates/gate_decision_check_service.py
            action: create
          - path: src/models/signoff_models.py
            action: create
          - path: tests/journeys/sign_a_gate/test_merge_blocked_until_the_signoff_matches_the_head.py
            action: create
          - path: tests/journeys/sign_a_gate/test_signoff_by_someone_not_holding_the_gate_is_refused.py
            action: create
          - path: tests/journeys/sign_a_gate/test_non_blocking_decisions_are_recorded_without_stopping_work.py
            action: create
        exit:
          criteria:
            - "Mandate reads a gate's signoff on the current head: the gate's label, an Approve carrying the attestation, and the pull request marked ready; all three are required"
            - "Mandate posts mandate/gate-decision as success only when the signoff matches the head, the signer held the gate at its rung and the decision is in the ledger; otherwise it posts failure with the reason; a human-held gate never passes on timeout or by default"
            - "Decisions that are not merges are recorded in the ledger with their holder and do not block work: a review on the pull request when there is one (technical review, clarification checkpoints), otherwise a Paperclip question (triage, hiring, adding a repo), with the deciding role's call sealed first"
            - "No endpoint or view offers a second place to decide"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/sign_a_gate"
            expected: "exit 0 against the mandate-sandbox repos"
            evidence_expected: "PR body"

      - id: TASK-W1-02
        implements: [REQ-42, REQ-121]
        depends_on: [TASK-W1-01]
        files:
          - path: src/business_services/gates/signoff_voiding_service.py
            action: create
          - path: tests/journeys/work_changes_after_approval/test_push_after_signoff_voids_it.py
            action: create
          - path: tests/journeys/work_changes_after_approval/test_upstream_change_marks_the_downstream_signoff_stale.py
            action: create
          - path: tests/journeys/work_changes_after_approval/test_recorded_no_fails_the_next_downstream_merge.py
            action: create
        exit:
          criteria:
            - "A new commit after signoff voids it: Mandate applies the -revised label, posts failure on the new head and records the void"
            - "An upstream change after a downstream signoff (the PRD after the spec is signed) applies the -stale label and the downstream gate must be signed again on its new head"
            - "A recorded no on a non-merge decision (a technical review rejecting the spec) does not stop work, but the next downstream merge fails mandate/gate-decision until the artifact is revised and decided again or the holder withdraws the no"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/work_changes_after_approval"
            expected: "exit 0"
            evidence_expected: "PR body"

      - id: TASK-W1-03
        implements: [REQ-60, REQ-61, REQ-62, REQ-108]
        depends_on: []
        files:
          - path: src/infra_services/attestation_service.py
            action: create
          - path: src/business_services/release/evidence_verification_service.py
            action: create
          - path: src/models/evidence_models.py
            action: create
          - path: tests/journeys/release_a_wave/test_evidence_from_an_edited_caller_is_rejected.py
            action: create
          - path: tests/unit/business_services/release/test_partial_evidence_counts_as_missing.py
            action: create
        exit:
          criteria:
            - "Mandate accepts evidence only when the attestation's signer workflow is mandate-verify at the pinned tag and the commit and protected test-set digest match the target (ADR-007)"
            - "A report, environment manifest and commit binding for the same commit are all required; partial or truncated evidence counts as missing"
            - "The reusable workflow in mandate-verify (merged by named humans only) builds the exact commit into a clean environment, runs the protected test set and attests the bundle"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/release_a_wave"
            expected: "exit 0; the pinned caller's evidence verifies and an edited caller's does not"
            evidence_expected: "PR body"

      - id: TASK-W1-04
        implements: [REQ-63, REQ-109, REQ-122]
        depends_on: [TASK-W1-01, TASK-W1-03]
        files:
          - path: src/business_services/release/merge_service.py
            action: create
          - path: src/infra_services/github_app_service.py
            action: modify
          - path: tests/journeys/release_a_wave/test_wave_merge_allowed_only_on_the_verified_head.py
            action: create
          - path: tests/unit/business_services/release/test_app_applies_the_signoff_and_merges_at_the_verified_head.py
            action: create
          - path: src/business_services/release/unguarded_merge_sweep_service.py
            action: create
          - path: tests/journeys/release_a_wave/test_merge_without_a_passing_check_is_detected_and_reverted.py
            action: create
          - path: tests/journeys/release_a_wave/test_unauthorised_ruleset_change_is_detected_and_escalated.py
            action: create
        exit:
          criteria:
            - "For a wave, mandate/gate-decision also requires run-signed evidence for that exact head; a moved head fails the check and triggers re-verification"
            - "At L0 the merger the workflow names merges once the check passes; Mandate does not merge"
            - "At L2 and L3 Mandate's App applies the three signoff artifacts and merges through the merge API with sha pinned to the verified head (unit-tested here; exercised live when a gate first reaches L2)"
            - "Within one sweep, a merge into develop or main whose head had no passing check, or a gate ruleset change no decided Launchpad run made, is recorded as a policy breach, escalated to the owner, and answered with a revert pull request that goes through the gate; on Mandate's own repos the named emergency humans are the only bypass actors"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/release_a_wave"
            expected: "exit 0"
            evidence_expected: "PR body"

      - id: TASK-W1-05
        implements: [REQ-01, REQ-02, REQ-39, REQ-40, REQ-42, REQ-43, REQ-54, REQ-55, REQ-60, REQ-61, REQ-62, REQ-63, REQ-86, REQ-103, REQ-108, REQ-109, REQ-118, REQ-121, REQ-122]
        depends_on: [TASK-W1-01, TASK-W1-02, TASK-W1-03, TASK-W1-04]
        files:
          - path: src/engine/workflows/walking_skeleton_workflow.py
            action: create
          - path: src/business_services/runner/walking_skeleton_runner_service.py
            action: create
          - path: tests/verify/verify_walking_skeleton.py
            action: create
          - path: tests/fixtures/walking_skeleton/toy_prd.md
            action: create
          - path: tests/fixtures/walking_skeleton/toy_change.patch
            action: create
          - path: docs/specification/as-built/requirements.md
            action: modify
        exit:
          criteria:
            - "On mandate-sandbox-meta a toy PRD pull request is signed at L0 blind-first with the call sealed and never on the PR; the check passes only after the signoff and the merger merges"
            - "On mandate-sandbox-svc one toy wave is verified with run-signed evidence, signed the same way, and merged at the verified head; every step is in the ledger and the chain verifies"
            - "The as-built rows for all W1 requirements are updated with evidence"
          proof:
            kind: command
            command: "python tests/verify/verify_walking_skeleton.py"
            expected: "PASS; ledger chain verifies; each merge commit's parent is the signed, verified head"
            evidence_expected: "PR body and as-built rows"

    verification:
      check: "make check"
      unit: "make test"
      live:
        applicable: true
        mode: sandbox
        command: "python tests/verify/verify_walking_skeleton.py"
        covers: [J-06, J-09, J-16, REQ-40, REQ-42, REQ-43, REQ-60, REQ-61, REQ-62, REQ-63, REQ-86, REQ-103, REQ-108, REQ-121, REQ-122]
        dependencies:
          - ephemeral Paperclip (pinned image)
          - postgres
          - temporal
          - mandate-sandbox-meta and mandate-sandbox-svc with mandate/gate-decision as the one required check
          - mandate-verify at the pinned tag
        fixtures:
          - tests/fixtures/walking_skeleton/toy_prd.md
          - tests/fixtures/walking_skeleton/toy_change.patch
        prerequisites:
          - "Preflight passed (planning/preflight-report.md merged)"
          - "Test App credentials present in ~/.mandate/secrets/test/"
        safe_test_data:
          - "Toy PRD and toy change on namespaced branches of the sandbox repos; a Paperclip company per run"
        steps:
          - "Run verify_walking_skeleton.py; sign each gate on its pull request on GitHub when prompted"
        expected_observations:
          - "Each merge is blocked until mandate/gate-decision passes on the signed head; the ledger chain verifies"
        human_observations:
          - locus: "The two gate pull requests on GitHub"
            expect: "A brief on the PR without the deciding role's call; the call appears only after the signoff is recorded; merging is blocked until the check passes"
            covers: [J-16]
        evidence_expected: "KD's review of the wave's last PR"
        cleanup:
          - "Revert the toy PRD and toy change on each sandbox repo's develop; remove the run's Paperclip company"
        stop_conditions:
          - "Any merge allowed without a passing mandate/gate-decision, any evidence accepted from an edited caller, the call visible on a PR before signoff, or a ledger chain failure: stop and report"

  - id: W2
    kind: issue
    repo: mandate
    title: "Intake to accepted PRD"
    depends_on: [W1]
    codebase: mandate
    spec_path: docs/specification/product/mandate-core.md
    verify_command: "python tests/verify/verify_pm_lane.py"
    body: |
      Mandate moves onto delivery contract v3 (prayog-skills v3.0.0-rc.1 at 39ed681,
      then v3.0.0-rc.5 at 3a49701 from 1 Dec 2026). Persona agents in Paperclip walk
      the PM lane on mandate-sandbox-meta like a human team: the lead's brief, the
      outline, PRD candidates, readiness by the PM challenger and promotion. The
      Delivery Coordinator assigns each step; the default policy holds only forge
      actions for a human go; the PRD merge into develop is the gate, signed with the
      v3 attestation and enforced with REVIEWERS. KD compares the walk with his own.
    tasks:
      - id: TASK-W2-01
        implements: [REQ-40, REQ-42, REQ-121]
        depends_on: []
        trust_critical: true
        model: sonnet
        files:
          - path: src/models/signoff_models.py
            action: modify
          - path: src/engine/gates/signoff_rules.py
            action: modify
          - path: src/engine/gates/voiding_rules.py
            action: modify
          - path: src/engine/gates/digest_rules.py
            action: create
          - path: src/business_services/runner/walking_skeleton_runner_service.py
            action: modify
          - path: tests/unit/engine/gates/test_v3_attestation_is_read_from_the_approve_body.py
            action: create
          - path: tests/unit/engine/gates/test_folder_digest_matches_the_contract_example.py
            action: create
        exit:
          criteria:
            - "Mandate reads the v3 attestation from the Approve review body exactly as records.attestation in v3.0.0-rc.1 defines it: hyphenated keys, stamp with all eight fields, upstream-heads as {repo, pull-request, head}, gate as the merge-gate id, digests as a map by artifact path; any other key or a missing field is refused with the field named"
            - "File and folder digests follow the contract rule; the contract's worked folder example gives 53b59f4608081cf3c7ae486be0d76284b8f1a3a1a3f3d56a473cfb438e0753cb"
            - "Gate labels are the v3 names ({gate}/approved, {gate}/revised, {gate}/stale); no v2 label name remains in src"
            - "Every W1 guarantee still holds on v3: edited or voided Approves never count, no revival, upstream heads attested, L0 refuses an App signer"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/sign_a_gate tests/journeys/work_changes_after_approval tests/journeys/release_a_wave"
            expected: "exit 0 against mandate-sandbox on v3"
            evidence_expected: "PR body"

      - id: TASK-W2-02
        implements: [REQ-22, REQ-23, REQ-24]
        depends_on: []
        model: sonnet
        files:
          - path: src/engine/workflows/contract_rules.py
            action: create
          - path: src/models/contract_models.py
            action: create
          - path: src/business_services/programmes/programme_readiness_service.py
            action: modify
          - path: tests/journeys/onboard_a_programme/test_the_v3_pin_loads_and_a_moved_pin_is_refused.py
            action: create
        exit:
          criteria:
            - "Mandate loads delivery-contract.yaml and workflow.yaml from the pinned prayog-skills ref; ids, kinds, gates, labels, the outline and PRD standards and the attestation format come from it, never from Mandate's code"
            - "A contract that needs a block version Mandate lacks, or a meta-repo pin that differs from the programme's, is refused with the cause"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/onboard_a_programme"
            expected: "exit 0"
            evidence_expected: "PR body"

      - id: TASK-W2-03
        implements: [REQ-09, REQ-121]
        depends_on: [TASK-W2-01]
        trust_critical: true
        model: sonnet
        files:
          - path: src/engine/gates/reviewers_rules.py
            action: create
          - path: src/business_services/gates/gate_decision_check_service.py
            action: modify
          - path: tests/journeys/sign_a_gate/test_reviewers_blocking_path_needs_its_reviewer.py
            action: create
          - path: tests/journeys/sign_a_gate/test_hold_label_fails_the_next_merge.py
            action: create
        exit:
          criteria:
            - "REVIEWERS is read from the base branch (develop), never from the pull request under review; a catch-all blocking line is refused"
            - "A change under a blocking path passes mandate/gate-decision only when that path's reviewer approved the head, at its threshold; advisory reviews are recorded and never block"
            - "A recorded blocking no applies hold and fails the next merge until it is resolved or withdrawn"
            - "The author of the change is never counted as its decider"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/sign_a_gate"
            expected: "exit 0"
            evidence_expected: "PR body"

      - id: TASK-W2-04
        implements: [REQ-05, REQ-06, REQ-08, REQ-09]
        depends_on: []
        model: sonnet
        files:
          - path: src/business_services/roles/role_service.py
            action: create
          - path: src/models/role_models.py
            action: create
          - path: tests/journeys/hire_a_role/test_hiring_is_a_recorded_decision.py
            action: create
          - path: tests/journeys/hire_a_role/test_an_agent_outside_its_role_is_refused.py
            action: create
        exit:
          criteria:
            - "A role card is versioned and states responsibilities, gates held, skills, tools and environments, and budget"
            - "Hiring an agent into a role is a Paperclip question decided at its rung, with the deciding role's call sealed first, and recorded in the ledger"
            - "An agent acting outside its role or programme is refused and recorded; only people and role agents hold gates"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/hire_a_role"
            expected: "exit 0 against the pinned Paperclip"
            evidence_expected: "PR body"

      - id: TASK-W2-05
        implements: [REQ-21, REQ-22, REQ-23, REQ-25, REQ-26]
        depends_on: [TASK-W2-02]
        model: sonnet
        files:
          - path: src/business_services/runner/step_runner_service.py
            action: create
          - path: src/engine/workflows/step_workflow.py
            action: create
          - path: src/engine/workflows/step_rules.py
            action: create
          - path: src/di/modules/runner_module.py
            action: modify
          - path: tests/journeys/outline_to_initiative/test_the_next_step_starts_for_the_right_role.py
            action: create
          - path: tests/journeys/outline_to_initiative/test_a_transition_outside_the_workflow_is_impossible.py
            action: create
        exit:
          criteria:
            - "When a step finishes, the next step starts for the right role agent as a Paperclip issue without human action, unless the next node is a gate; no transition outside the pinned workflow is possible"
            - "Each work item finishes on the workflow version it started on"
            - "Every artifact a step produces is attached to its work item with its author and the version it applies to; output that fails its schema counts as missing"
            - "The lead can stop a work item cleanly, with the reason recorded"
            - "recheck_open_gates and the sweep are scheduled outside any single run, and the runner is wired in production DI (carried from the PR #34 reviews)"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/outline_to_initiative"
            expected: "exit 0 against the pinned Paperclip and mandate-sandbox"
            evidence_expected: "PR body"

      # TASK-W2-06 (outline intake) and TASK-W2-07 (engineering readiness) were deleted on
      # 1 Dec 2026 (KD); their work is rebuilt in TASK-W2-14 to TASK-W2-22.

      - id: TASK-W2-08
        implements: [REQ-34, REQ-35, REQ-38]
        depends_on: []
        model: sonnet
        files:
          - path: src/context_main.py
            action: modify
          - path: src/business_services/context/context_level0_service.py
            action: create
          - path: tests/contract/context/test_every_answer_cites_repo_path_and_commit.py
            action: create
        exit:
          criteria:
            - "Agents ask over MCP where a behaviour is implemented, what calls what, which repos a capability touches and what crosses a repo boundary; every answer cites repo, path, lines and commit"
            - "An answer read at an older commit says so; each answer sends a usage record with engine and level; the service retrieves and cites and never judges"
          proof:
            kind: command
            command: "pytest tests/contract/context"
            expected: "exit 0"
            evidence_expected: "PR body"

      - id: TASK-W2-09
        implements: [REQ-104]
        depends_on: []
        model: sonnet
        files:
          - path: src/engine/gates/untrusted_rules.py
            action: create
          - path: src/business_services/gates/brief_service.py
            action: modify
          - path: tests/journeys/hostile_bug_report/test_hostile_text_is_marked_and_never_acted_on.py
            action: create
        exit:
          criteria:
            - "Content from outside the programme (issue text, comments and code from non-role accounts) is marked untrusted in every brief and agent input and shown raw beside any summary"
            - "Anything derived from it carries the same mark; nothing in it is acted on"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/hostile_bug_report"
            expected: "exit 0"
            evidence_expected: "PR body"

      - id: TASK-W2-10
        implements: [REQ-68]
        depends_on: [TASK-W2-05]
        model: sonnet
        files:
          - path: src/business_services/github/issue_copy_service.py
            action: create
          - path: tests/journeys/outline_to_initiative/test_one_issue_per_work_item.py
            action: create
        exit:
          criteria:
            - "Every work item has exactly one GitHub issue, keyed {initiative}/{id}, mirroring its state one way; a retry never creates a second issue and an edit in GitHub changes nothing in Mandate"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/outline_to_initiative"
            expected: "exit 0"
            evidence_expected: "PR body"

      - id: TASK-W2-11a
        implements: []
        depends_on: [TASK-W2-01]
        model: haiku
        files:
          - path: tests/fixtures/sandbox_cleanup/README.md
            action: create
        exit:
          criteria:
            - "mandate-sandbox-svc develop has no walking-skeleton-*.yml or walking-skeleton-*.txt; mandate-sandbox-meta develop has no prd/, planning/, work/, wiki/ or mandate-merges*.txt"
            - "Each cleanup PR merged only after Mandate posted mandate/gate-decision on its signed head"
          proof:
            kind: command
            command: "gh api repos/drivestream-lab/mandate-sandbox-svc/contents/.github/workflows?ref=develop"
            expected: "only ci.yml and policy-branch-name.yml"
            evidence_expected: "PR body"

      # TASK-W2-11b (script-driven sandbox journeys) was deleted on 1 Dec 2026 (KD) and is
      # replaced by TASK-W2-22. TASK-W2-05a to 05f, W2-12 and W2-13a were added during W2
      # and are recorded in section 7.

      - id: TASK-W2-13
        implements: []
        depends_on: []
        model: sonnet
        files:
          - path: src/business_services/runner/walking_skeleton_runner_service.py
            action: delete
          - path: src/engine/workflows/walking_skeleton_workflow.py
            action: delete
          - path: src/engine/workflows/step_workflow.py
            action: delete
          - path: src/business_services/runner/step_runner_service.py
            action: delete
          - path: src/business_services/runner/gate_resume_service.py
            action: delete
          - path: src/business_services/intake/outline_intake_service.py
            action: delete
          - path: src/business_services/readiness/readiness_service.py
            action: delete
          - path: tests/verify/verify_walking_skeleton.py
            action: delete
          - path: tests/verify/verify_intake_to_prd.py
            action: delete
          - path: src/di/wiring.py
            action: create
        exit:
          criteria:
            - "The walking-skeleton runner, the old step engine, the old outline intake, the old readiness, their journeys and test agents, and the old verify scripts are gone; nothing in src or tests imports them; the RUNNER_POLL_ISSUE_IDS setting and SkeletonExemption no longer exist"
            - "Every kept service is bound explicitly in DI and the app and worker refuse to start if one is missing or misconfigured; the lab deploy passes"
            - "Every kept journey (sign_a_gate, release_a_wave, work_changes_after_approval, decide_blind_first, hire_a_role, hostile_bug_report, onboard_a_programme, database_roles) passes; as-built rows of removed behaviour say replaced and by which task"
          proof:
            kind: command
            command: "make check && make test && make journeys -- tests/journeys/sign_a_gate tests/journeys/release_a_wave tests/journeys/work_changes_after_approval"
            expected: "exit 0 against mandate-sandbox"
            evidence_expected: "PR body"

      - id: TASK-W2-14
        implements: [REQ-22, REQ-23, REQ-24, REQ-30, REQ-32, REQ-123]
        depends_on: [TASK-W2-13]
        model: sonnet
        files:
          - path: src/engine/workflows/contract_rules.py
            action: modify
          - path: src/models/contract_models.py
            action: modify
          - path: src/business_services/gates/gate_decision_check_service.py
            action: modify
          - path: src/business_services/release/merge_service.py
            action: modify
        exit:
          criteria:
            - "Mandate loads prayog-skills v3.0.0-rc.5 (3a49701) at the pin: PRD candidates and promotion, artifact lifecycles with the gate that drops each walk-time paper, the question record with options, the ground-prd node, ready gate PRs; a contract field Mandate does not know is refused with its name"
            - "The PRD gate passes only for the promoted PRD with no blocking question open, read from the ledger, so the sign dropping the readiness papers in the same PR changes nothing; REVIEWERS, the v3 signoff, Mandate's check and the merge by Mandate's App still hold"
            - "A failed full check after signing no longer converts the PR to draft"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/onboard_a_programme tests/journeys/sign_a_gate tests/journeys/release_a_wave"
            expected: "exit 0 against mandate-sandbox on rc.5"
            evidence_expected: "PR body"

      # TASK-W2-15, 16, 19 and 21 were folded on 2 Dec 2026 (KD): cleanup into TASK-W2-13,
      # the PRD gate rule into TASK-W2-14, policy v0 into TASK-W2-18 and agents running skills into TASK-W2-20.

      - id: TASK-W2-17
        implements: [REQ-05]
        depends_on: []
        model: sonnet
        files:
          - path: personas/product-manager.builder.md
            action: create
          - path: personas/product-manager.challenger.md
            action: create
          - path: src/business_services/roles/persona_deploy_service.py
            action: create
        exit:
          criteria:
            - "PM builder and PM challenger personas are thin AGENTS.md files (stance and never-rules; the skills hold the procedure), each with a version and changelog; KD has reviewed the text"
            - "Mandate deploys the pinned persona version into each Paperclip agent's instructions and records the version on every run; a changed persona is an agent-setup change"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/hire_a_role"
            expected: "exit 0 against the pinned Paperclip"
            evidence_expected: "PR body"

      - id: TASK-W2-18
        implements: [REQ-21, REQ-40]
        depends_on: [TASK-W2-14]
        model: sonnet
        files:
          - path: policy/default.yaml
            action: create
          - path: src/business_services/policy/policy_service.py
            action: create
          - path: src/business_services/forge/forge_service.py
            action: create
          - path: src/engine/forge/forge_rules.py
            action: create
        exit:
          criteria:
            - "A versioned default policy file ships in mandate with one rule: every forge action (a commit, opening a pull request) waits for a human go; every decision records the policy version; a missing policy stops work"
            - "The forge service reads the skill's handoff.forge, waits for the human go, then commits only the allowlisted files and opens the ready pull request through the existing mandate-test pool App, never Mandate's gate App and never mandate-lab; each commit and pull request names the acting agent and work item, and the ledger records it"
            - "An empty or failed App token stops the work (ER-13); agents hold no credentials and never merge"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/release_a_wave"
            expected: "exit 0"
            evidence_expected: "PR body"

      - id: TASK-W2-20
        implements: [REQ-10, REQ-11, REQ-12, REQ-13, REQ-21, REQ-22, REQ-23, REQ-25, REQ-26, REQ-27, REQ-29, REQ-30, REQ-32, REQ-33, REQ-44]
        depends_on: [TASK-W2-14, TASK-W2-17, TASK-W2-18]
        model: sonnet
        files:
          - path: src/engine/workflows/lane_workflow.py
            action: create
          - path: src/engine/workflows/blocks/
            action: create
          - path: src/business_services/runner/step_runner_service.py
            action: modify
          - path: src/business_services/runner/agent_workspace_service.py
            action: create
          - path: src/models/step_result_models.py
            action: create
        exit:
          criteria:
            - "One generic LaneWorkflow interprets any lane of the pinned contract graph by block type; step, review, gate and forge blocks are plugins (Protocol, enum, binding); nothing in the engine names a lane or role; a new step, agent or skill in a lane needs only contract, role-card and persona changes"
            - "LaneWorkflow continues as new after every block; the work item's position and decisions live in Postgres; a restart mid-lane loses, repeats and skips nothing (AD-4 as amended)"
            - "On the PM lane a brief starts an initiative; the Delivery Coordinator assigns write-outline and write-prd to the PM builder and run-readiness to the PM challenger; each agent's workspace has mandate-sandbox-meta at its pin with the rc.5 skills and returns a structured result with a decision and reason per skill question; findings loop back within 3 rounds then escalate"
            - "The initiative gets its id when the outline first passes the challenger; questions, answers and rounds are recorded as they happen; the lane ends at the promoted PRD's ready pull request"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/outline_to_initiative tests/journeys/make_a_prd_ready"
            expected: "exit 0 against the pinned Paperclip and mandate-sandbox"
            evidence_expected: "PR body"

      - id: TASK-W2-22
        implements: [REQ-10, REQ-11, REQ-12, REQ-27, REQ-29, REQ-44, REQ-104, REQ-123]
        depends_on: [TASK-W2-20]
        model: sonnet
        files:
          - path: tests/verify/verify_pm_lane.py
            action: create
        exit:
          criteria:
            - "On mandate-sandbox-meta, a brief in Paperclip becomes a promoted PRD merged into develop with nothing scripted beyond the brief: persona agents run the skills and record their reasons, KD's go is asked only at forge actions, and Mandate merges only after its check"
            - "Hostile text in the brief is marked and not acted on; the ledger chain verifies; the evidence is posted for KD to compare with his own walk"
          proof:
            kind: command
            command: "python tests/verify/verify_pm_lane.py"
            expected: "PASS; ledger chain verifies"
            evidence_expected: "PR body, as-built rows and KD's comparison"

    verification:
      check: "make check"
      unit: "make test"
      live:
        applicable: true
        mode: sandbox
        command: "python tests/verify/verify_pm_lane.py"
        covers: [J-02, J-03, J-04, J-29, REQ-03, REQ-04, REQ-05, REQ-06, REQ-08, REQ-09, REQ-10, REQ-11, REQ-12, REQ-13, REQ-21, REQ-22, REQ-23, REQ-24, REQ-25, REQ-26, REQ-27, REQ-29, REQ-30, REQ-32, REQ-33, REQ-34, REQ-35, REQ-38, REQ-44, REQ-68, REQ-104, REQ-123]
        dependencies:
          - lab Paperclip with the PM builder, PM challenger and Delivery Coordinator agents
          - postgres
          - temporal
          - mandate-sandbox-meta and mandate-sandbox-svc on prayog-skills v3.0.0-rc.5 with sdd-governed bound to App 5832609
          - one mandate-test pool App for the agents' forge actions
        prerequisites:
          - "TASK-W2-14, W2-17, W2-18 and W2-20 merged"
          - "Test App credentials present in ~/.mandate/secrets/test*/"
        safe_test_data:
          - "A namespaced brief per run on the sandbox; the run's PRD removed afterwards through the closure gate"
        expected_observations:
          - "The PM lane runs from the brief to a promoted PRD with every decision and reason recorded; forge actions wait for KD's go; the PRD merge passes only after the v3-attested signoff, REVIEWERS and mandate/gate-decision"
        human_observations:
          - locus: "Paperclip (the Delivery Coordinator's tasks, the PM agents' reasons and findings) and the PRD pull request on mandate-sandbox-meta"
            expect: "The experience matches KD's own walk of the same contract: the same skills in the same order, readable reasons, waiting only at forge actions"
            covers: [J-03, J-04]
        evidence_expected: "KD's comparison and review of the wave PR"
        cleanup:
          - "Remove the run's walk-time papers and PRD through the closure gate"
        stop_conditions:
          - "Any merge allowed without a passing mandate/gate-decision, a forge action made without its human go or under a person's credentials, an agent merging, a question answered by anyone but the PM builder, or untrusted text acted on: stop and report"
```

