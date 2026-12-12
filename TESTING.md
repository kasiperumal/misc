# Testing Pod.ai with the payment demo

This is the demo script for Pod.ai (PRD revision 4.1 plus task order, WF-2a, local branch `podai/poc`), using the sample repository `kasiperumal/spring-payment-project`.

The service is a demo. It creates, captures and cancels payment records. It moves no money and takes no card data. The demo sprint adds **refunds**.

Keep this folder out of every knowledge folder and every member folder. The agents must not see the hold-out check.

## Before you start

- **Agents run unsandboxed** under your user account, with permission prompts skipped. Logins stop them acting as a person through Pod.ai, not reading files on this machine.
- **Budgets will not stop a run on a Claude subscription.** It records each run as $0. Starting a sprint launches agents unattended, so watch them. Your plan's usage limit is shared with your own Claude Code sessions.
- Keep `ANTHROPIC_API_KEY` unset, or runs are billed to the API instead.
- You need JDK 21 (`java -version`) and a signed-in Claude Code (`claude --model sonnet -p "say hi"`).
- Everyone signs in on this one machine. Use a separate browser profile (or private window) for each person.

## What is already set up

| Item | Where |
| --- | --- |
| Repository (public) | <https://github.com/kasiperumal/spring-payment-project>, base branch `main` |
| Baseline commit | tag `demo-baseline` |
| Local copy (yours, not the agents') | `/Users/kasiperumal/Documents/Code/spring-payment-project` |
| Business knowledge folder, with the refunds PRD | `/Users/kasiperumal/Documents/Code/spring-payment-knowledge` |
| Technical knowledge folder, with the logging design note | `/Users/kasiperumal/Documents/Code/spring-payment-knowledge-tech` |
| Hold-out check | `/Users/kasiperumal/Documents/Code/spring-payment-demo/holdout-refund.feature` |

## 1. GitHub tokens

Create both with a short expiry (7 days is enough), under GitHub **Settings > Developer settings > Personal access tokens**.

| Token | Who creates it | Type | Access |
| --- | --- | --- | --- |
| Developer | `kasiperumal` | Fine-grained | Only `spring-payment-project`. Contents: read and write. Pull requests: read and write |
| Crew Lead | A second GitHub account | Classic | Scope `public_repo` only |

A token you made for `spring-todo-project` does not reach this repository. Create a new Developer token, or add this repository to the old one. The classic Crew Lead token works as it is, if it has not expired or been revoked.

Each token is entered by its own member in Pod.ai, nowhere else.

## 2. Folders

```sh
mkdir -p /Users/kasiperumal/Documents/Code/podai-work/developer
mkdir -p /Users/kasiperumal/Documents/Code/podai-work/crew-lead
```

The knowledge folders and their documents already exist.

## 3. Start Pod.ai

For a clean demo, stop any running instance and set the old data aside. It is kept, not deleted.

```sh
[ -d ~/.podai ] && mv ~/.podai ~/.podai.$(date +%Y%m%d-%H%M%S)
cd /Users/kasiperumal/SarkariSahay/code/paperclip
ENABLE_CLAUDEAI_MCP_SERVERS=false pnpm dev:once
```

Open <http://localhost:3100>.

To keep your existing Pod.ai data instead, skip the `mv`, and add a new pod and the two projects below to your crew.

- [ ] The terminal banner says **Pod.ai**.

**Stopwatch (PRD G1, under 15 minutes):** start it when the Manager first signs in (section 5), stop it when the approved strategy creates the task (section 7). Tokens and folders are ready by then.

## 4. Admin

1. On the first-run screen, create the Admin account.
2. Add a Manager: name `Manager`, email `manager@example.com`.
3. Note the temporary password. It is shown once. Sign out.

- [ ] The Admin sees no crews, pods or tasks.

## 5. Manager sets up

Sign in as the Manager and set a new password.

**Crew:** `Payments Crew`. **Pod:** `Payments Pod`.

- [ ] The crew's **Manager agent** exists before you add any agent.

**Agents.** Every agent uses Claude Code (local). For the model, choose a Claude Sonnet model from the list or leave the default. Do not type a display name such as "Sonnet 5.5": the run fails with a model error. Set 150 max turns per run.

| Member | Email | Role | Needs agent |
| --- | --- | --- | --- |
| Priya | `po@example.com` | Product Owner | Yes |
| Dev | `dev@example.com` | Backend Developer | Yes |
| Lee | `lead@example.com` | Crew Lead | Yes |
| (none) | | Deployment | Agent only |
| (none) | | Functional Tester | Agent only |

Use **Add member and agent** for Priya, Dev and Lee (tick *Needs an agent*) and *Agents with no member* for the other two. Note the three temporary passwords: each is shown once.

**Projects** (both use repository `kasiperumal/spring-payment-project`, base branch `main`):

| Name | Type | Knowledge folder |
| --- | --- | --- |
| `payment-features` | Business | `/Users/kasiperumal/Documents/Code/spring-payment-knowledge` |
| `payment-platform` | Technical | `/Users/kasiperumal/Documents/Code/spring-payment-knowledge-tech` |

- [ ] Saving a project with no knowledge folder is refused.
- [ ] Each project page shows its knowledge folder, which now also has `architecture/`, `testing/`, `sprints/` and `tasks/`.

## 6. Members sign in

Each signs in and sets a new password. Dev and Lee open **My workspace** (an amber banner shows until it is set), enter a folder and their token, then **Save**.

| Member | Local folder | Token |
| --- | --- | --- |
| Dev | `/Users/kasiperumal/Documents/Code/podai-work/developer` | Developer |
| Lee | `/Users/kasiperumal/Documents/Code/podai-work/crew-lead` | Crew Lead |
| Priya | Not asked | Not asked |

- [ ] Before Dev saves, the Manager's Members list says Dev has not set a folder and GitHub token.
- [ ] Lee's token from the same GitHub user as Dev's is refused.
- [ ] Neither token is shown again after saving, to anyone.

## 7. Business sprint: refunds (Claude usage begins here)

Sign in as Priya. On **Sprints** (or the project page), press **Start sprint** for `payment-features`:

- Duration: 2 weeks
- Context: `One small feature: refunds. Plan it as one task.`
- Document: `requirements/payment-refunds.md`

- [ ] The sprint shows as planning, and Priya's Product Owner agent starts a run.
- [ ] A **Sprint Strategy** approval arrives for Priya, listing one task. Nothing has been created yet.
- [ ] Starting the sprint again is refused while it is planning.
- [ ] The Manager cannot start a sprint in this project.

Optional: write `Name the task "Add refunds"` in the note box and press **Request revision**. The agent revises and the same approval comes back.

Approve the strategy.

- [ ] One task appears, assigned to Dev's agent, and starts at Build. The strategy is saved under `sprints/` in the knowledge folder.
- [ ] If the drafting run fails, the sprint page shows the error with **Retry drafting** and **Cancel sprint**.

## 8. Approvals during delivery

| Approval | Who decides | Check first |
| --- | --- | --- |
| Raise Pull Request | Dev | The summary says the build passed. For the hold-out check, do the step below first |
| Pull Request Review | Lee | The verdict and comments. Exactly these are posted on GitHub |

- [ ] Priya cannot decide either.

### Optional: force one test-and-fix loop

`holdout-refund.feature` sends refund amounts that the PRD's scenarios do not, such as `"10.00"` in quotes and `10.001`. The PRD (RF-3) says they must be rejected. Spring accepts a quoted number by default, so a plain implementation is likely to fail the `"10.00"` row. If the agent handled it, the first test run passes, which is also a valid result.

Before approving **Raise Pull Request**:

```sh
# The task's own worktree: the path is on the task page under Delivery, e.g.
cd /Users/kasiperumal/Documents/Code/podai-work/developer/kasiperumal/spring-payment-project-tasks/<TASK-ID>
git branch --show-current     # podai/<task-id>, the branch named in the approval
cp /Users/kasiperumal/Documents/Code/spring-payment-demo/holdout-refund.feature src/test/resources/karate/
git add src/test/resources/karate/holdout-refund.feature
git commit -m "test: check invalid refund amounts"
```

Record that you staged this failure.

## 9. Check the result

- [ ] The task is **Done** and GitHub shows the pull request as merged, with a review from the second account.
- [ ] The task's **Artifacts** section lists the pull request, commits, jar and Karate reports, and the Karate report opens.
- [ ] The task's **Activity** tab lists everything from the sprint start to the merge, oldest first, with exact date and time.
- [ ] Commits on GitHub made by Pod.ai show a no-reply address.
- [ ] The task's worktree folder is gone from Dev's folder after the merge; the clone `kasiperumal/spring-payment-project` stays.
- [ ] Dev's clone `.git/config` contains no token.
- [ ] No deployment is left running.

Try the new feature yourself:

```sh
cd /Users/kasiperumal/Documents/Code/spring-payment-project
git pull
./gradlew bootRun
```

In a second terminal (on a fresh start the first payment has id 1):

```sh
curl -X POST localhost:8080/api/payments -H 'Content-Type: application/json' \
  -d '{"amount":100,"currency":"USD","reference":"ORDER-1"}'
curl -X POST localhost:8080/api/payments/1/capture
curl -X POST localhost:8080/api/payments/1/refunds -H 'Content-Type: application/json' -d '{"amount":40.50}'
curl localhost:8080/api/payments/1      # PARTIALLY_REFUNDED, refundedAmount 40.5
```

## 10. Technical sprint, with task order

Run this after the refunds task is merged. Sign in as the Manager. In `payment-platform`, **Start sprint**:

- Duration: 1 week
- Context: `Two tasks. First: add request logging as in the design note. Second: give every response an X-Request-Id header and include that id in the log line. The second task needs the first one's code.`
- Document: `design/request-logging.md`

(For a shorter demo, use the context `Add request logging, as one task.` and skip the order checks.)

- [ ] The **Manager agent** drafts the strategy, and the approval goes to the Manager. The second task is listed as "after #1".
- [ ] Priya cannot start a sprint in this project or decide its strategy.

Approve it.

- [ ] Only the logging task starts. The second shows **Waiting for:** the logging task, and no agent runs for it.
- [ ] After the logging pull request is merged and that task is `done`, the second task starts at Build by itself.
- [ ] If you cancel the logging task instead, the second stays waiting; **Start now** (Manager) starts it anyway.

## If something goes wrong

| Problem | What to do |
| --- | --- |
| An agent is doing something it should not | Sign in as the Manager, open the agent, press **Pause**. Stop the server with Ctrl+C if needed |
| A run fails at once with a model error | Choose a model from the list or leave it empty, then retry |
| A sprint stays in planning or shows an error | Check Approvals for a strategy waiting on you. If there is none, read the drafting agent's run, then retry or cancel the sprint |
| A task gets no agent work | Check that its Developer member has set a folder and token |
| GitHub refuses a token | Check it includes `spring-payment-project` and has not expired |
| Forgotten password | The Manager resets a member's; the Admin resets the Manager's |

## Afterwards

Revoke both tokens.

## Running the demo again

This puts `main` back to the baseline. **It discards everything merged during the demo**, so run it only on this sample repository and only when you no longer need that code.

```sh
cd /Users/kasiperumal/Documents/Code/spring-payment-project
git fetch origin --tags
git switch main
git reset --hard demo-baseline
git push --force-with-lease origin main
```

Also close any open pull request and delete the `podai/...` branches on GitHub, and delete the `sprints/` and `tasks/` contents of the two knowledge folders.

## Running it on the office laptop

The office laptop uses a company repository and company accounts, not these. Follow [the migration guide](/Users/kasiperumal/SarkariSahay/code/paperclip/doc/plans/2026-12-07-podai-office-laptop-migration.md), copy this sample into a company repository, and replace the repository name and folder paths above.
