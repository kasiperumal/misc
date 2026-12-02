# pod.ai Workspace — Product Requirements Document

Dec 2, 2026 · @Kasiperumal

pod.ai Workspace is a control plane where small delivery pods of humans and Claude-powered agents take backlog items from idea to a tested, merged change, with a human approving every governed step. This PRD defines V1 and a POC that demonstrates one feature flowing end to end on a laptop.

## 1. Vision, goals and non-goals

Every enterprise delivery (EDE) pod gets one shared workspace where its backlog, its people, their agents and its toolchain meet. Humans set direction and approve; agents do the bulk of the drafting, coding and testing.

**Problem today**

- Engineers already use Claude locally, but each person's agent work is invisible to the pod: no shared backlog state, no audit trail, no consistent hand-offs.
- Hand-offs between PO, developer, crew lead and testers are manual (chat, email, tickets), so cycle time is dominated by waiting.
- Context (PRDs, architecture, code wikis) is scattered, so every agent session re-discovers the same facts.
- There is no GitHub MCP inside the enterprise, so agent-driven PR workflows need a Git-over-HTTPS path.

**Goals (V1)**

1. Model a pod as a first-class unit: members, roles, agents, app components and a backlog, scoped to the pod.
2. Run one governed delivery loop: backlog item → implementation + tests → PR → review/merge → local deploy → functional test → performance test → done.
3. Keep humans in the loop: every human role's agent output is reviewed, steerable and explicitly approved before it moves on.
4. Make roles data, not code: built-in roles ship as templates; pods add new roles without a release.
5. Make integrations pluggable through MCP, with Git over HTTPS as the built-in fallback for source control.
6. Use Knowledge OS as the system of record for context and artifacts, for both greenfield and brownfield apps.

**Non-goals (V1)**

- Not a replacement for Jira, Bitbucket/GitLab or the CI server: pod.ai orchestrates them.
- No cloud-hosted agent execution: agents run on members' machines (or a pod runner box) using local Claude.
- No production deployment: the POC deploys to a local environment only.
- No fine-grained enterprise RBAC beyond pod roles and crew scope.

## 2. Roles

A pod has five built-in roles: three are held by humans who each drive a personal Claude agent, and two are autonomous agent members. Each role is a template (Section 10) that defines its skills, tools, gates and the work-item states it may move.

| Role | Member type | Scope | Core responsibilities | Agent does | Human gate (approve / steer) |
| --- | --- | --- | --- | --- | --- |
| Product Owner (PO) | Human + personal agent | One pod | Owns the backlog and acceptance criteria | Drafts stories, acceptance criteria (Gherkin) and priorities from PRD and Knowledge OS | Approves each story before it becomes Ready |
| Developer (Frontend / Backend / Full-stack) | Human + personal agent; one or more per pod | One pod | Implements Ready items | Plans, codes, writes unit and BDD tests, raises PR via Git over HTTPS, watches CI and fixes failures | Approves the implementation plan and the PR before it is raised; steers on CI fixes |
| Crew Lead | Human + personal agent | Many pods (a crew) | Code quality and merge authority | Pre-reviews the PR against standards, architecture and the story, summarises risk | Approves and merges the PR, or requests changes |
| Functional Tester | Agent member | One pod | Validates behaviour after deploy | Deploys merged build locally, generates and runs functional/BDD/API tests, files defects | No gate; a failed run reopens the item to the developer |
| Performance Tester | Agent member | One pod | Validates non-functional targets | Runs load scripts (k6/JMeter/Gatling) against local deploy, compares with the baseline and SLOs | No gate; a breach opens a perf defect, the PO may waive |
| Custom role (e.g. Security Reviewer, Tech Writer, SRE) | Human or agent | Pod or crew | Defined by the pod | Defined by its template | Defined by its template |

**Role rules**

- Single assignee: a work item has exactly one current owner role and member at any time.
- Human-held roles never auto-advance. Their agent produces a proposal; the human approves, edits or sends it back with steering notes.
- Agent-held roles (testers) advance automatically but every run, verdict and artifact is logged and visible.
- Crew Lead is a crew-scoped role: one person sees a merged review queue across all their pods.

**Adding a new role**

1. A Crew Lead or pod admin opens Roles → New role, or copies an existing template.
2. They set the member type (human + agent, or agent), the skills and MCP tools it may use, the states it can move items between, and whether it has an approval gate.
3. They insert the role into the pod's workflow by naming the state it picks up from and the state it hands to (for example, Security Review between PR Raised and Approved).
4. Saving publishes a new workflow version; items already in flight finish on the old version.

## 3. Paperclip vs pod.ai Workspace

pod.ai keeps Paperclip's control-plane ideas (single-assignee tasks, atomic checkout, approvals, audit, budgets, pluggable adapters) but swaps the autonomous "AI company" for a human-led delivery pod with a fixed SDLC workflow. The biggest shift is governance: Paperclip has one human board over autonomous agents; pod.ai has a human gate on every human-owned role.

| Area | Paperclip | pod.ai Workspace | How it is adapted for the pod |
| --- | --- | --- | --- |
| Top-level unit | Company with a goal | Workspace → Crew → Pod | A pod replaces the company as the scoping boundary; a crew groups pods under one Crew Lead |
| Members | Every employee is an AI agent in an org chart (CEO, CTO…) | Humans with personal agents, plus agent-only members | Members carry a role and a member type; humans own outcomes, agents act on their behalf |
| Governance | One board approves hires and CEO strategy | Role-level gates: PO approves stories, Dev approves plan/PR, Crew Lead approves merge | Approvals move from org events to every SDLC hand-off |
| Work model | Issues with parent chain up to the company goal | Backlog items (epic → story → task) linked to an app component and PRD in Knowledge OS | "Why" traces to a PRD requirement instead of a company goal |
| Workflow | Generic statuses (backlog, todo, in\_progress, in\_review, done) | Configurable SDLC states with an owner role per state | The state decides which role is assigned next; hand-off is automatic |
| Task semantics | Single assignee, atomic checkout | Same | Kept as-is: prevents two agents working one item |
| Agent runtime | Adapters (Claude Code, Codex, Cursor, HTTP…) woken by heartbeats | Local Claude runner on each member's machine, woken by work arriving in their queue | Event-driven instead of timed heartbeats; runner reports back to the server |
| Roles | Free-text title + capabilities | Role templates with skills, tools, gates and state permissions | Roles are versioned data; pods add roles without code |
| Source control | Worktrees, PR links | Git over HTTPS push + PR via the Git server's REST API; CI status polling | Built-in Git connector because no GitHub MCP exists internally |
| Testing | Not in scope | Functional and performance tester agents with local deploy | New first-class stages with test reports as artifacts |
| Context | Issue documents, agent memory files | Knowledge OS: PRD, architecture, DeepWiki, ADRs, test reports per app component | Agents read context from and write artifacts back to Knowledge OS |
| Integrations | Plugins and adapter plugins | MCP connector hub (Jira, Confluence, Git, CI, Knowledge OS, observability) | Connectors registered per pod, permissions per role |
| Cost control | Budgets with hard-stop auto-pause | Token/cost budget per pod and per member agent | Kept; paused agent notifies its human owner |
| Audit | Activity log for every mutation | Same, plus approval and steering history per item | Every human decision is recorded with the artifact version it approved |
| Templates | Company import/export (agent companies) | Pod templates (roles + workflow + connectors) | New pods start from a crew-approved template |

## 4. Concept model

&#91;embedded content: concept model · workspace, crew, pods, shared services\]

A workspace holds crews; a crew holds pods and one Crew Lead. Each pod owns its members, backlog and app components, while role templates, MCP connectors and the audit trail are shared across pods. Knowledge OS, enterprise tools and the local Claude runners sit outside the workspace and are reached through connectors.

## 5. End-to-end delivery flow

&#91;embedded content: end-to-end delivery flow · 5 roles, 4 human gates\]

Each human role's agent does the work and stops at a gate; nothing advances until that person approves, edits or steers. Tester agents run without a gate, and any failure, like a Crew Lead change request, sends the item back to the same developer with the evidence attached.

## 6. Work item lifecycle

&#91;embedded content: work item lifecycle · 10 states, 4 gated transitions\]

Each state has one owner role, and entering a state assigns that role's member automatically. The four gated transitions only fire from a recorded human approval; every rework path lands back in In Progress with the same developer.

## 7. Functional requirements

46 requirements across 11 modules; 32 are needed for the POC. Priority: **POC** = needed for the demo, **MVP** = first pilot pod, **Later** = after pilot.

| ID | Module | Requirement | Priority |
| --- | --- | --- | --- |
| FR-01 | Workspace & pods | Create a workspace, crews and pods; every entity is pod-scoped and pod boundaries are enforced in the API | POC |
| FR-02 | Workspace & pods | Add members to a pod with a role and member type (human, agent) | POC |
| FR-03 | Workspace & pods | Link a pod to one or more app components (repo URL, Knowledge OS component ID) | POC |
| FR-04 | Workspace & pods | Crew view: Crew Lead sees all pods, queues and blocked items in one place | MVP |
| FR-05 | Workspace & pods | Pod templates: create a pod from a saved set of roles, workflow and connectors | MVP |
| FR-06 | Roles | Ship five built-in role templates (PO, Developer, Crew Lead, Functional Tester, Performance Tester), with Frontend, Backend and Full-stack Developer variants | POC |
| FR-07 | Roles | Create, copy and version custom roles from the UI or YAML | MVP |
| FR-08 | Roles | Insert a role into the pod workflow at a named state | MVP |
| FR-09 | Roles | Per-role allow-list of skills and MCP tools enforced by the runner | POC |
| FR-10 | Backlog | PO agent drafts stories with Gherkin acceptance criteria from a PRD section in Knowledge OS | POC |
| FR-11 | Backlog | Epic → story → task hierarchy; each item links to an app component and PRD requirement | POC |
| FR-12 | Backlog | Import and sync items with Jira through MCP | Later |
| FR-13 | Workflow | Configurable states with an owner role per state; default SDLC workflow shipped | POC |
| FR-14 | Workflow | Single assignee and atomic checkout; conflicting checkout returns 409 | POC |
| FR-15 | Workflow | Automatic hand-off: entering a state assigns the next role's member by rule (round-robin, named, least-loaded) | POC |
| FR-16 | Workflow | Rework loops: tester failure or PR change-request returns the item to its developer with the evidence attached | POC |
| FR-17 | Human in the loop | Approval inbox per human: each proposal shows the artifact, diff, agent rationale and cost | POC |
| FR-18 | Human in the loop | Actions: Approve, Approve with edits, Steer (free-text instruction that re-runs the agent), Reject | POC |
| FR-19 | Human in the loop | Every decision records the approver, timestamp and artifact version | POC |
| FR-20 | Human in the loop | Autonomy levels per role (always ask, ask on risk, auto) configurable by the Crew Lead | Later |
| FR-21 | Agent runtime | Local runner CLI (`podai runner`) registers a member's machine and executes Claude Code sessions for that member's queue | POC |
| FR-22 | Agent runtime | Runner streams progress, transcript summary and cost events to the server | POC |
| FR-23 | Agent runtime | Session resume: a steer continues the same Claude session with the new instruction | POC |
| FR-24 | Agent runtime | Agent-only members run on a shared pod runner host | MVP |
| FR-25 | Agent runtime | Budget hard-stop: runner pauses when the pod or member budget is spent | MVP |
| FR-26 | Source control | Clone, branch, commit and push over HTTPS using a per-member token held in the OS keychain | POC |
| FR-27 | Source control | Create the PR through the Git server REST API (Bitbucket Server / GitLab / Gitea / GitHub Enterprise drivers) | POC |
| FR-28 | Source control | Poll PR status, review comments and build status; post them to the work item | POC |
| FR-29 | Source control | Developer agent proposes CI fixes on failure; up to 3 automatic attempts, then escalate to the human | MVP |
| FR-30 | Source control | Merge through the API only after the Crew Lead approval is recorded | POC |
| FR-31 | Code review | Crew Lead agent produces a review summary: standards, architecture fit, test coverage, risk score | POC |
| FR-32 | Code review | Review comments written back to the PR as inline comments | MVP |
| FR-33 | Testing | Local deploy step (docker compose or a pod-defined script) after merge; health check before tests | POC |
| FR-34 | Testing | Functional tester generates and runs tests from the acceptance criteria; publishes a pass/fail report | POC |
| FR-35 | Testing | Performance tester runs a k6 scenario, compares p95 latency, throughput and error rate to the stored baseline | POC |
| FR-36 | Testing | Defects filed as child items assigned back to the developer | POC |
| FR-37 | MCP hub | Register MCP servers per workspace (stdio or HTTP), with credentials in the secret store | POC |
| FR-38 | MCP hub | Grant MCP tools per role; runner injects only granted servers into the Claude session | POC |
| FR-39 | MCP hub | Connector catalogue with health status and last-call audit | MVP |
| FR-40 | Knowledge OS | Read PRD, architecture, ADRs and DeepWiki for the item's app component at session start | POC |
| FR-41 | Knowledge OS | Write back artifacts: stories, plans, review summaries, test and perf reports, versioned per item | POC |
| FR-42 | Knowledge OS | Trigger DeepWiki refresh for the component after merge | MVP |
| FR-43 | Onboarding | Greenfield wizard: create component, seed PRD and architecture stubs, scaffold repo from template | MVP |
| FR-44 | Onboarding | Brownfield wizard: connect existing repo, generate DeepWiki and baseline tests/perf before first item | MVP |
| FR-45 | Observability | Pod dashboard: flow by state, cycle time, wait time on human gates, cost per item | POC |
| FR-46 | Observability | Activity log for every mutation, approval and agent run | POC |

## 8. Architecture

&#91;embedded content: POC architecture · 3 tiers\]

The server holds workflow state, approvals, roles and connector grants; it never runs Claude or holds source code. Each human's runner executes Claude Code locally with only the MCP servers their role is granted, and pushes to Git over HTTPS; a shared runner host does the same for tester agents and owns the local deploy.

**Runner job loop**

1. Runner authenticates with its member-bound token and subscribes to that member's queue.
2. On a job, it atomically checks out the item, fetches the context pack (item, approved upstream artifacts, Knowledge OS pointers) and the role spec.
3. It writes the session's CLAUDE.md, skills and MCP config from the role spec, then starts or resumes the Claude Code session.
4. It streams progress, a transcript summary and cost events; on finishing it posts the output artifact and requests the role's gate.
5. On approve the workflow advances; on steer the runner resumes the same session with the instruction; on reject the item returns to the previous state.

## 9. Integrations: MCP hub and Knowledge OS

All external systems are reached through MCP servers registered once per workspace and granted per role; Git over HTTPS is the one built-in connector, so the POC works without an enterprise GitHub MCP.

**MCP connector framework**

- A connector = an MCP server definition (stdio command or HTTP URL), its secrets, and a tool allow-list.
- The runner writes a per-session MCP config containing only the servers the active role is granted, then starts Claude Code with it.
- Every tool call is logged (connector, tool, item, member, outcome); write tools can be flagged "needs approval" so the human sees the call before it runs.
- New systems are added by registering an MCP server; no pod.ai release is needed.

| Connector | Transport | Used by | POC |
| --- | --- | --- | --- |
| Git over HTTPS (built-in) | git CLI + Git server REST API | Developer, Crew Lead | Yes |
| CI status (Jenkins / GitLab CI / Bamboo) | REST via MCP or built-in poller | Developer | Yes (poll) |
| Knowledge OS | MCP (HTTP) | All roles | Yes |
| Local deploy | Shell script / docker compose | Functional and Performance Tester | Yes |
| k6 / JMeter | CLI via runner | Performance Tester | Yes |
| Playwright / REST test runner | CLI or Playwright MCP | Functional Tester | Yes |
| Jira | MCP | PO | Later |
| Confluence | MCP | PO, Crew Lead | Later |
| Observability (Splunk, Grafana) | MCP | Performance Tester | Later |
| SonarQube / security scanners | MCP | Crew Lead, custom Security role | Later |

**Knowledge OS contract**

Knowledge OS is the system of record for context and artifacts, organised by app component. pod.ai stores only pointers and versions.

| Operation | Called when | Content |
| --- | --- | --- |
| `get_component_context(componentId)` | Every agent session start | PRD, architecture doc, ADRs, DeepWiki summary, coding standards, test strategy |
| `search(componentId, query)` | During a session | Semantic search across component documents and code wiki |
| `put_artifact(componentId, itemId, type, content)` | After each approved step | Story, plan, review summary, functional report, perf report |
| `get_artifact(itemId, type, version)` | Hand-off to the next role | The approved artifact from the previous stage |
| `refresh_deepwiki(componentId, commit)` | After merge | Re-index changed source |

Artifact types: `story`, `impl_plan`, `pr_summary`, `review_summary`, `func_test_report`, `perf_report`, `defect`, `retro_note`. Each is versioned; the approval record stores the exact version approved.

For the POC, if Knowledge OS is not ready, a folder-backed stub (`knowledge/<component>/...` in a Git repo) behind the same MCP interface stands in.

## 10. Role and agent definition schema

A role is a versioned YAML document stored in the workspace; built-in roles use the same schema, so a custom role is a copy with edits. The runner turns it into the Claude session's system prompt, skills, MCP config and permission settings.

```yaml
apiVersion: podai/v1
kind: Role
metadata:
  name: developer-backend
  version: 3
  displayName: Backend Developer
spec:
  memberType: human_with_agent      # human_with_agent | agent
  scope: pod                        # pod | crew
  picksUpFrom: [ready]              # workflow states this role is assigned in
  handsOffTo: pr_raised
  gates:
    - name: approve_plan            # human must approve before coding starts
      artifact: impl_plan
    - name: approve_pr              # human must approve before PR is raised
      artifact: pr_summary
  agent:
    model: claude-sonnet-5-5
    instructions: roles/developer-backend/CLAUDE.md
    skills: [tdd-java, bdd-cucumber, git-http-pr, ci-triage]
    mcp:
      - knowledge-os
      - git-http
      - ci-status
    permissions:
      allowBash: ["mvn *", "gradle *", "git *", "npm test"]
      denyPaths: ["**/secrets/**"]
    limits:
      maxTurnsPerRun: 80
      maxCostUsdPerItem: 15
      ciFixAttempts: 3
  outputs:
    - impl_plan
    - pr_summary
  doneCriteria:
    - unit tests pass locally
    - BDD scenarios exist for every acceptance criterion
    - CI green
```

The agent-only roles (Functional Tester, Performance Tester) set `memberType: agent` and declare no gates; their `outputs` are reports, and a failing verdict triggers the workflow's rework transition.

## 11. Data model

Thirteen core entities; every row carries `workspace_id` and, below crew level, `pod_id`.

| Entity | Key fields | Notes |
| --- | --- | --- |
| Workspace | id, name, settings | Tenant boundary |
| Crew | id, workspace\_id, crew\_lead\_member\_id | Groups pods under one Crew Lead |
| Pod | id, crew\_id, name, workflow\_id, budget | Scoping boundary for all work |
| AppComponent | id, pod\_id, repo\_url, kos\_component\_id, mode (greenfield, brownfield) | Links code and Knowledge OS |
| Member | id, pod\_id, user\_id (null for agents), role\_id, member\_type, runner\_id | One person can be a member in many pods |
| Role | id, name, version, spec (YAML) | Built-in or custom |
| Workflow | id, version, states\[\], transitions\[\], owner\_role per state | Default SDLC workflow shipped |
| WorkItem | id, pod\_id, parent\_id, type, component\_id, state, assignee\_member\_id, checkout\_run\_id | Single assignee, atomic checkout |
| AgentRun | id, item\_id, member\_id, runner\_id, session\_id, status, cost, transcript\_ref | One Claude session execution |
| Approval | id, item\_id, gate, artifact\_ref, artifact\_version, decision, approver\_id, steer\_note | Human-in-the-loop record |
| ArtifactRef | id, item\_id, type, kos\_uri, version | Pointer into Knowledge OS |
| Connector | id, workspace\_id, kind, mcp\_config, secret\_ref, granted\_roles\[\] | MCP hub entry |
| ActivityLog | id, actor, action, entity, payload, at | Every mutation |

## 12. Greenfield vs brownfield onboarding

Both modes end in the same state, a component with a repo, a Knowledge OS context pack and test baselines, so the delivery loop is identical afterwards.

| Step | Greenfield (new app) | Brownfield (existing app) |
| --- | --- | --- |
| 1. Register component | Name, tech stack, target repo to create | Existing repo URL, default branch, build command |
| 2. Context in Knowledge OS | PO agent drafts PRD; Crew Lead agent drafts architecture and ADR-001 from a reference template; humans approve | DeepWiki generated from source; agent drafts an "as-is" architecture doc and a glossary; Crew Lead approves |
| 3. Code baseline | Scaffold from an approved service template (build, lint, unit, BDD, Dockerfile, compose) | Detect build, test and run commands; record current test pass rate and coverage |
| 4. Test baselines | Functional suite starts empty; perf baseline captured after the first deployable story | Functional tester captures a smoke suite; perf tester records p95, throughput and error rate as baseline |
| 5. Guardrails | Coding standards file and CLAUDE.md generated from template | Standards inferred from codebase, reviewed by Crew Lead; legacy areas can be marked read-only for agents |

Brownfield-specific rules: agents must read the DeepWiki page for every file they change, characterisation tests are required before refactoring untested code, and changes to legacy paths add the Crew Lead as a mandatory reviewer.

## 13. Non-functional requirements

| Area | Requirement |
| --- | --- |
| Data residency | Source code and prompts stay on member machines and enterprise systems; the server stores metadata, summaries and pointers only |
| Model access | Claude through the enterprise-approved route (Claude Code with Bedrock, Vertex or the enterprise Anthropic org); model is set per role |
| Secrets | Git tokens and connector credentials in the OS keychain (runner) or the server secret store, never in prompts or logs; redaction on transcript upload |
| Authentication | Enterprise SSO (OIDC/SAML) for humans; runners authenticate with a scoped runner token bound to one member |
| Authorisation | Pod-scoped access; Crew Lead gets crew scope; agent members cannot approve gates or change roles, budgets or connectors |
| Audit | Immutable activity log for every mutation, approval, tool call flagged as write, and merge; exportable |
| Agent safety | Per-role Bash and path allow-lists; no force-push; no merge without a recorded approval; protected branches enforced server-side |
| Cost | Budget per pod per month and per item; alert at 80%, hard stop at 100% |
| Reliability | Runner tolerates disconnects and resumes; server-side atomic checkout prevents double work |
| Performance | Approval inbox loads in under 2 s for 200 open items; state hand-off triggers the next runner within 10 s |
| Portability | Runs on macOS, Linux and Windows (WSL) laptops; server on a single container with Postgres |
| Observability | OpenTelemetry traces for runs and connector calls |

## 14. POC scope and end-to-end demo

The POC proves one story can travel from PRD to a performance-tested merge on one laptop, with four human approvals and two agent test stages, in under one hour of wall-clock time.

**POC setup (everything local)**

| Piece | POC choice | Enterprise swap later |
| --- | --- | --- |
| pod.ai server + UI | TypeScript (Node API, React UI), Postgres in Docker | Same, deployed internally |
| Agent runner | `podai runner` CLI built on the Claude Agent SDK / Claude Code, one per human, one shared for tester agents | Same |
| Git server | Gitea in Docker (Git over HTTPS + PR REST API) | Bitbucket Server / GitLab / GHE driver |
| CI | Gitea Actions or Jenkins in Docker running build + unit + BDD | Enterprise CI |
| Knowledge OS | Folder-backed stub behind the Knowledge OS MCP interface | Real Knowledge OS |
| Sample app | "Expense Tracker": Spring Boot API + React UI + Postgres, docker compose | Pilot pod's real component |
| Test tools | Playwright + REST-assured (functional), k6 (performance) | Same or enterprise standard |

**Demo pod "Expenses"**: Priya (PO), Dev A (backend), Dev B (frontend), Ravi (Crew Lead, also leads pod "Payments"), FT-1 (functional tester agent), PT-1 (performance tester agent). Names are placeholders.

**Demo story**: "As an employee, I can export my expenses for a date range as CSV." Acceptance: correct columns, date filter applied, empty range returns header only, export of 10,000 rows has p95 under 800 ms at 20 concurrent users.

**Demo script**

1. **Setup (pre-recorded, 2 min).** Workspace, crew and pod exist; the Expense Tracker component is linked to its Gitea repo and Knowledge OS folder (PRD v1, architecture doc, DeepWiki).
2. **PO drafts the story.** Priya selects PRD section 4.2 "Exports" and clicks Draft backlog. Her agent reads the PRD and architecture from Knowledge OS and proposes one story with four Gherkin scenarios and a perf criterion.
3. **Gate 1, PO approval.** Priya edits one scenario (adds the empty-range case) and approves. The story moves to Ready; the approved version is written to Knowledge OS.
4. **Developer plan.** The workflow assigns backend and frontend tasks to Dev A and Dev B. Dev A's runner checks out the task and the agent proposes an implementation plan (endpoint, streaming CSV writer, repository query, tests).
5. **Gate 2, steer.** Dev A steers: "use the existing ReportService, do not add a new library." The agent resumes the same session and revises the plan; Dev A approves.
6. **Implementation.** The agent creates branch `feat/EXP-12-csv-export`, writes code, JUnit tests and Cucumber scenarios matching the four Gherkin cases, runs them locally until green.
7. **Gate 3, PR approval.** Dev A reviews the diff and PR summary in the inbox and approves. The runner pushes over HTTPS and opens the PR through the Gitea API.
8. **CI failure and fix.** CI fails on a checkstyle rule (seeded for the demo). The agent reads the CI log, pushes a fix, CI goes green. The item shows both runs.
9. **Crew Lead review.** Ravi's inbox shows the PR alongside items from his other pod. His agent's review summary flags one risk (no row limit). Ravi asks for a 50,000-row cap; the item returns to Dev A, the agent adds it, CI passes.
10. **Gate 4, merge.** Ravi approves; pod.ai merges through the API and logs the approval with the commit SHA.
11. **Functional test.** FT-1 deploys the merged build with docker compose, waits for health, generates Playwright and REST tests from the four scenarios, runs them: 4/4 pass. Report saved to Knowledge OS.
12. **Performance test.** PT-1 runs a k6 scenario (20 virtual users, 10,000-row export, 3 min). p95 = 610 ms against an 800 ms target; report saved with comparison to baseline.
13. **Done.** The story closes. The dashboard shows cycle time, time spent waiting at each human gate, agent cost per stage and the full audit trail.

**Alternate path to show (optional, 3 min)**: re-run step 12 with a seeded N+1 query; PT-1 reports p95 = 2.1 s, files a perf defect assigned to Dev A with the k6 output attached, and the story returns to In Progress.

**Out of POC scope**: Jira sync, crew-wide autonomy settings, inline PR comments, greenfield/brownfield wizards, SSO.

## 15. Roadmap

&#91;embedded content: roadmap · 3 phases, 2 gates (durations proposed)\]

Durations are proposals for planning and assume one small build team; each phase starts only when the previous gate's criteria are met.

## 16. Success metrics, risks and open questions

**Success metrics**

| Metric | POC target | Pilot target (one pod, 8 weeks) |
| --- | --- | --- |
| Demo story end to end without manual Git or CI steps | 1 story, 0 manual steps | 80% of stories |
| Lead time, Ready to Done | Under 60 min (demo) | 40% lower than the pod's current baseline |
| Agent proposals approved without steering | Tracked | Over 60% |
| CI failures fixed by the developer agent without human code | 1 of 1 | Over 50% |
| Escaped defects found after functional test | n/a | No increase over baseline |
| Agent cost per story | Recorded | Under an agreed cap per story |

**Risks**

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Humans become the bottleneck at four gates | Lead time does not improve | Inbox with batching, wait-time metric per gate, autonomy levels in a later release |
| Agent pushes unsafe or out-of-scope changes | Quality and security | Role allow-lists, protected branches, no merge without recorded approval, Crew Lead review |
| Local deploy differs from real environments | Test results do not transfer | Same compose file in CI; treat POC results as functional evidence only |
| Git server API differences (Bitbucket vs GitLab) | Driver rework | Thin driver interface; build Gitea first, then the enterprise server |
| Knowledge OS not ready or stale | Agents lack context | Folder-backed stub; DeepWiki refresh after every merge |
| Token costs grow with large brownfield repos | Budget overrun | Context packs from Knowledge OS instead of whole-repo reads; per-item budget hard stop |

**Open questions**

- [ ] Which Git server and CI does the pilot pod use (Bitbucket Server, GitLab, other)?
- [ ] Which approved Claude route is available on developer laptops (Bedrock, Vertex, enterprise org)?
- [ ] Do tester agents run on a laptop or on a shared pod runner host in the pilot?
- [ ] What is the Knowledge OS API today: MCP, REST, or neither yet?
- [ ] Should the PO's approval also be required before a perf waiver, or is that the Crew Lead's call?
- [ ] Is Jira sync needed for the pilot, or can pod.ai be the backlog of record for 8 weeks?
