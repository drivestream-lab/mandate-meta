# Implementation plan: INIT-MANDATE-001

> Walk-time plan for building Mandate. Product intent: `prd/INIT-MANDATE-001.md`. Design: `prd/INIT-MANDATE-001-engineering.md`. Durable spec for the code: `mandate/docs/specification/`. Exported 21 Nov 2026.

## 1. What this initiative delivers

Mandate built to completion (every capability up to phase 3) as one initiative against the whole engineering-ready PRD, in nine product waves, followed by a sandbox fix stage and a Conduit fix stage. Programme two (phase 4) is a later initiative.

## 2. How it is built

- Built by a Claude Code swarm (engineering-ready PRD PL-16, REQ-120): a stateless lead per round, builder subagents in their own worktrees (at most 4 at a time from W2, KD 28 Nov 2026), and challengers on a different model. From W2, agents run on low-cost models: Sonnet by default, Haiku for mechanical work, and no Opus unless KD approves a specific task (KD, 30 Nov 2026). One pull request per WorkManifest task, about 400 changed lines, into `develop` (ADR-021).
- A task PR merges through the builder App only when `mandate-runner`'s check `mandate/build-verified` passes on its head and the challenger (and, on the ledger, signoff check, evidence verification and merge control, a second challenger) approved that head. Protected paths need that second challenger too (PL-16 BP-10).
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
| W2 Intake to accepted PRD | **W2** | Mandate moved onto contract v3 (signoff, labels, REVIEWERS), the pinned contract, roles and hiring, the step engine, outline intake, engineering readiness, context at level 0, untrusted content marked, GitHub issue copies (brought forward from W4, KD 28 Nov 2026), sandbox journeys | W1 closed; `prayog-skills` `v3.0.0-rc.1` tagged and mandate-sandbox on v3 (both 30 Nov 2026) |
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
| Contract v3: gate nodes with a class, nine kinds, deciding roles | `prayog-skills` (parallel initiative) | Done: `v3.0.0-rc.1` at `39ed681`, accepted by KD on 30 Nov 2026 with epic #45 still open |
| Adopt contract v3: pin, labels, REVIEWERS, ruleset with `mandate/gate-decision` bound to App 5832609 | `launchpad` | Done: `v0.5.40-rc.1` at `c238676`; mandate-sandbox applied on 30 Nov 2026 (meta #724, svc #108, rulesets 28386784 and 28386787) |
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
| B0-04 Swarm definitions | `mandate` | `.claude/agents/` (builder, challenger, second challenger, verifier, integrator), the lead's section of `CLAUDE.md` (how a task moves), a git credential helper and `as_role.sh` that mint the role's App token, `merge_task.sh`, `labels.sh`. No unattended loop: KD decided on 27 Nov 2026 that the lead is a session working this plan with KD (`make swarm` was built in mandate PR 3 and removed) | Done (`mandate` PRs 3, 7); no unattended loop (KD) |
| B0-05 Dry run | `mandate` | The mandate B0 PR itself (with the build-log issue template and labels) run end to end through the flow | Done (`mandate` PR 7, through the full flow) |

## 7. Wave W2: intake to accepted PRD

Planned 30 Nov 2026, when KD lifted the pause. W2 takes an outline from the programme lead to an accepted, engineering-ready PRD on mandate-sandbox: Paperclip role agents do the steps, the PM answers readiness questions in Paperclip's inbox, and the PRD merge into develop is the gate. Requirements: REQ-03, 04, 05, 06, 08, 09, 10 to 13, 21 to 35, 38, 104 (PRD section 15), plus REQ-68 (brought forward).

**Inputs fixed for W2.** The delivery contract is `prayog-skills` `v3.0.0-rc.1` (`39ed681`): attestation in the Approve review body with hyphenated keys, `stamp`, `upstream-heads`, `gate` as the merge-gate id, digests as a map with the contract's folder rule; labels `{gate}/approved|revised|stale`, `kind/*`, `attr/*`, `hold`; REVIEWERS read from develop. mandate-sandbox is on v3 (pin, REVIEWERS, labels, `sdd-governed` bound to App 5832609). The W1 sandbox journeys fail until TASK-W2-01 merges.

**How W2 runs.**

- At most 4 builders at a time. Trust-critical tasks (W2-01 signoff on v3, W2-03 REVIEWERS) get a design note attacked by both challengers before code; the other tasks have one challenger.
- Fix rounds run only the journey sets the change touches, plus `make check-ci`, `make test` and `make verify`; the full journey sets run once on the final head.
- Models: builders, verifier and challengers on Sonnet; Haiku for W2-11a (mechanical sandbox cleanup). No Opus unless KD approves a task. Sandbox role agents in Paperclip run on a low-cost model through LiteLLM.
- Spend: KD is warned at 80% of the $1,000 wave cap, or as soon as the session switches to usage credits, whichever comes first, and no new agents start until KD says go.

| Task | Delivers | Depends on | Builder | Review |
| --- | --- | --- | --- | --- |
| W2-01 Signoff on contract v3 | v3 attestation, digests and labels in signoff, voiding and the skeleton; W1 journeys green on v3 | | Sonnet | Design review, two challengers |
| W2-02 Pinned contract | Load the rc.1 contract and workflow at the pinned commit; ids, gates, kinds, standards from it; readiness against the v3 pin | | Sonnet | One challenger |
| W2-03 REVIEWERS | Blocking and advisory paths, thresholds and `hold`, read from develop, enforced in the gate check | W2-01 | Sonnet | Design review, two challengers |
| W2-04 Roles and hiring | Versioned role cards; hiring as a recorded Paperclip question; agents only in their role; only people and role agents hold gates | | Sonnet | One challenger |
| W2-05 Step engine | Generic runner on the pinned workflow replacing the skeleton runner: next step to the right role agent, version pin per item, artifacts attached, lead stop, polling Paperclip | W2-02 | Sonnet | One challenger |
| W2-06 Outline intake | Lead-only submission, outline standard with named gaps, intent decision creating the id, no duplicate initiative, walking skeleton first, recorded programme changes | W2-04, W2-05 | Sonnet | One challenger |
| W2-07 Engineering readiness | Grounding report, question records answered only by the PM, blocking questions hold the stage, differences confirmed, outputs bound to the PRD version, readiness measures | W2-06, W2-08 | Sonnet | One challenger |
| W2-08 Context level 0 | MCP answers citing repo, path, lines and commit; stale answers say so; usage record per answer; never judges | | Sonnet | One challenger |
| W2-09 Untrusted content | Outside content marked untrusted in every brief and agent input, shown raw beside any summary, the mark carried to derived content | | Sonnet | One challenger |
| W2-10 GitHub issue copies | One issue per work item keyed `{initiative}/{id}`, one way only | W2-05 | Sonnet | One challenger |
| W2-11a Sandbox cleanup | Remove the W1 leftovers on mandate-sandbox-svc and the v2 folders on mandate-sandbox-meta, as the first PRs through Mandate's v3 check | W2-01 | Haiku | One challenger |
| W2-11b Sandbox journeys | J-03, J-04 and J-29 live on mandate-sandbox; the W2 verify script | all above | Sonnet | Two challengers (wave close) |

Order: W2-01, 02, 04, 08 first; then 03, 05, 09, 11a; then 06 and 10; then 07; then 11b and the wave PR into `main`.

**Decisions taken during W2 (30 Nov 2026).**

- W2-05 is split into 05a (workflow model and step rules), 05b (work item pin, artifacts and stop storage, with a migration applied by the lab deployer), 05c (the engine), 05d (roles in the running app, the assignment cross-check and stall escalation) and 05e (outside content marked in production).
- Assigning step work (amends EOQ-07, KD): Mandate's Paperclip agent may assign tasks to agents, and nothing more; it still cannot create agents or skills or configure agents. Readiness checks exactly that permission set. Mandate assigns a step only to the agent the ledger shows hired into that role on that programme and records each assignment; the sweep compares Paperclip's assignments with the ledger and escalates any it cannot explain; an assigned step that does not start in time escalates (J-21). The check moves into `paperclip-plugin-rules` in W5.
- Role cards live in the meta repo at `config/roles/{role}.yaml`, read at the programme's pinned meta commit.
- The outline and PRD standards are read from `skills/sign-gate/SKILL.md` at the pinned commit (W2-06), since `delivery-contract.yaml` at rc.1 does not carry them.
- The sweep journey (unguarded merge detected and reverted) merges as App `mandate-lab` (5832212), the only bypass actor KD added to `sdd-governed` on the sandbox repos; a Launchpad re-apply removes it.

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
    verify_command: "python tests/verify/verify_intake_to_prd.py"
    body: |
      Mandate moves onto delivery contract v3 (prayog-skills v3.0.0-rc.1 at 39ed681)
      and takes an outline from the programme lead to an accepted, engineering-ready
      PRD on mandate-sandbox. Paperclip role agents run the steps; the PM answers
      readiness questions in Paperclip's inbox; the PRD merge into develop is the
      gate, signed with the v3 attestation and enforced with REVIEWERS.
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

      - id: TASK-W2-06
        implements: [REQ-03, REQ-04, REQ-10, REQ-11, REQ-12, REQ-13]
        depends_on: [TASK-W2-04, TASK-W2-05]
        model: sonnet
        files:
          - path: src/business_services/intake/outline_intake_service.py
            action: create
          - path: src/engine/intake/outline_rules.py
            action: create
          - path: tests/journeys/outline_to_initiative/test_a_failing_outline_comes_back_with_its_gaps.py
            action: create
          - path: tests/journeys/outline_to_initiative/test_resubmitting_never_creates_a_second_initiative.py
            action: create
        exit:
          criteria:
            - "Only the programme lead can submit an outline; it is checked against the contract's outline standard and a failing outline comes back naming each gap, with nothing started"
            - "Accepting an outline is an intent decision by the decision owner and creates the initiative with an id from the contract convention; the same outline again never creates a second initiative"
            - "No feature initiative starts before the walking skeleton is released; changing repos, roles, owners or the workflow version is a recorded decision"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/outline_to_initiative"
            expected: "exit 0"
            evidence_expected: "PR body"

      - id: TASK-W2-07
        implements: [REQ-27, REQ-28, REQ-29, REQ-30, REQ-31, REQ-32, REQ-33]
        depends_on: [TASK-W2-06, TASK-W2-08]
        model: sonnet
        files:
          - path: src/business_services/readiness/readiness_service.py
            action: create
          - path: src/engine/readiness/question_rules.py
            action: create
          - path: src/models/readiness_models.py
            action: create
          - path: tests/journeys/make_a_prd_engineering_ready/test_only_the_pm_answers_a_question.py
            action: create
          - path: tests/journeys/make_a_prd_engineering_ready/test_a_blocking_question_holds_the_stage.py
            action: create
        exit:
          criteria:
            - "Readiness runs after the product PRD passes validation and before PRD acceptance; no review work happens inside the gate"
            - "Every claim about what exists cites code at a commit, the service catalogue or the platform contract"
            - "Questions are records in the contract's question format, asked in Paperclip; only the PM answers; the principal engineer proposes whether one blocks and the PM confirms; the stage cannot finish while a blocking question is open, and rounds past the limit are recorded for escalation"
            - "Every difference from product intent is listed and confirmed by the PM; grounding report, question log, engineering-ready PRD, impact per repo and contract seeds all exist and are bound to the PRD version; readiness measures are recorded"
          proof:
            kind: command
            command: "make journeys -- tests/journeys/make_a_prd_engineering_ready"
            expected: "exit 0 against the pinned Paperclip and mandate-sandbox"
            evidence_expected: "PR body"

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

      - id: TASK-W2-11b
        implements: [REQ-10, REQ-11, REQ-12, REQ-27, REQ-29, REQ-31, REQ-104]
        depends_on: [TASK-W2-03, TASK-W2-07, TASK-W2-09, TASK-W2-10, TASK-W2-11a]
        model: sonnet
        files:
          - path: tests/verify/verify_intake_to_prd.py
            action: create
          - path: tests/fixtures/intake_to_prd/outline_missing_success_measures.md
            action: create
        exit:
          criteria:
            - "On mandate-sandbox: an outline missing success measures comes back naming the gap; resubmitted, it passes and gets its id and issue; the PM agent writes the PRD; the principal engineer agent raises a question; the PM answers in Paperclip; differences are confirmed; the PRD merges into develop only after the v3-attested signoff, REVIEWERS and mandate/gate-decision"
            - "A push after signoff relabels prd/revised and reopens the gate; hostile issue text is marked and not acted on"
          proof:
            kind: command
            command: "python tests/verify/verify_intake_to_prd.py"
            expected: "PASS; ledger chain verifies"
            evidence_expected: "PR body and as-built rows"

    verification:
      check: "make check"
      unit: "make test"
      live:
        applicable: true
        mode: sandbox
        command: "python tests/verify/verify_intake_to_prd.py"
        covers: [J-02, J-03, J-04, J-29, REQ-03, REQ-04, REQ-05, REQ-06, REQ-08, REQ-09, REQ-10, REQ-11, REQ-12, REQ-13, REQ-21, REQ-22, REQ-23, REQ-24, REQ-25, REQ-26, REQ-27, REQ-28, REQ-29, REQ-30, REQ-31, REQ-32, REQ-33, REQ-34, REQ-35, REQ-38, REQ-68, REQ-104]
        dependencies:
          - ephemeral Paperclip (pinned image)
          - postgres
          - temporal
          - mandate-sandbox-meta and mandate-sandbox-svc on sdd-delivery/v3 with sdd-governed bound to App 5832609
          - prayog-skills v3.0.0-rc.1
        prerequisites:
          - "TASK-W2-01 merged, so Mandate reads v3 signoffs"
          - "Test App credentials present in ~/.mandate/secrets/test/"
        safe_test_data:
          - "Namespaced outline and PRD per run on the sandbox repos; a Paperclip company per run"
        expected_observations:
          - "The outline is refused then accepted; the PRD merge is blocked until the v3-attested signoff, REVIEWERS and mandate/gate-decision all pass on the head"
        human_observations:
          - locus: "The PM's Paperclip inbox and the PRD pull request on mandate-sandbox-meta"
            expect: "The readiness question arrives in the inbox; the PRD PR shows the v3 attestation in the Approve body and merges only after Mandate's check"
            covers: [J-04]
        evidence_expected: "KD's review of the wave PR"
        cleanup:
          - "Revert the run's outline and PRD on mandate-sandbox-meta develop; remove the run's Paperclip company"
        stop_conditions:
          - "Any merge allowed without a passing mandate/gate-decision, a v2 attestation or label accepted, a REVIEWERS blocking path passed without its reviewer, a question answered by anyone but the PM, or untrusted text acted on: stop and report"
```

