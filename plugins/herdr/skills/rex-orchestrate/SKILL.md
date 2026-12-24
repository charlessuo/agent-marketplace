---
name: rex-orchestrate
description: Coordinate a project's work from a Rex terminal using visible interactive Codex workers and independent reviewers. Use when the user asks to orchestrate tasks in Rex, delegate across worktrees, route approvals or questions, or carry changes through review and CI. Load in the orchestrator only.
---

# Rex Orchestrate

Coordinate one project from its Rex session. Plan and dispatch tasks, keep track of dependencies, route findings, and verify results. Delegate implementation to visible interactive Codex workers and code review to separate reviewers. The user decides what merges.

## Establish context

- Verify that `REX_BLOCK` is set and `rex whoami --json` identifies the orchestrator's live pane. Resolve its full session and block IDs. If that identity is missing or ambiguous, stop before sending input to any pane.
- Read the installed `rex` skill or run `rex skill show` for the local CLI guide. Use `rex COMMAND --help` when command behavior matters.
- Identify the project with Git. Check GitHub access when the task requires PR or CI operations.
- Use one Rex session per project. Keep the orchestrator in its own tab. Put workers in visible tabs or splits, with up to four agent panes per worker tab. Place a reviewer beside its worker when there is room.
- Use `--focus=false` when creating tabs and splits. Address workers by full block ID. The user may be viewing or operating a different pane from their Mac or phone.

## Record the work

Keep orchestration records under `$(git rev-parse --path-format=absolute --git-common-dir)/rex-orchestrate/`. This location is shared by the project's worktrees. The orchestrator owns these records.

- `tasks.json` — task ID, scope, dependencies, status, branch and worktree, base and revision SHAs, worker and reviewer block IDs, current dispatch, review verdicts, PR, CI, and relevant user authorizations.
- `briefs/` — the exact briefs and review findings sent for each task and round.
- `requests/` — incoming and outgoing cross-project requests when needed.

Record the intended dispatch before sending it. Update the record from observed evidence. Keep event logs and waiter diagnostics in private temporary storage. Store the small amount of evidence needed for recovery in the task record. Keep a single writer for `tasks.json` so simultaneous worker completions cannot overwrite each other.

## Start and address a worker

1. Resolve dependencies and define scope, acceptance criteria, validation, and expected deliverables.
2. Create the task branch and worktree with `git worktree add`, following the repository's existing worktree convention. For a read-only investigation, use the requested working directory.
3. Launch interactive `codex` in a visible Rex terminal with the appropriate permissions. For example, with `worktree` set to the task's absolute path:

   ```sh
   rex window new w-survey -c "$worktree" --focus=false --json -- codex
   ```

   Save the full new block ID from `.block_ids[0]`. For an existing worker, check its current program, cwd, and pane contents before reuse. Preserve the user's approval settings unless they explicitly request a different policy.
4. Capture the pane and confirm Codex has reached its input prompt. An update screen, trust dialog, or approval prompt can appear before the worker is ready. Identify that screen before sending any brief.
5. Arm the event watcher described below. Once ready, put the brief into the target pane and submit it. `rex send` sends text; `rex send-key ... enter` submits it. Confirm the observed turn starts. If delivery is uncertain, inspect the pane before retrying.

   ```sh
   rex send -b "$worker_block" < "$brief_file" &&
     rex send-key -b "$worker_block" enter
   ```

Use `rex capture -b "$worker_block" --trim --unwrap` to read the worker. When a report is too long for the pane, ask the worker to write it to an agreed file and return its path. Keep workers open for follow-up and mobile access.

## Watch each dispatch through completion

Use Rex session events for interactive turns. `rex wait` waits for a process or resource to end. An interactive Codex worker normally stays open after finishing its turn.

```sh
rex events -s "$project_session" --json
```

**Separate continuous recording from wake-ups.** Start a recorder before dispatch, confirm the subscription is live, and retain incoming events through every approval, question, and response. Give each dispatch its own starting cursor and target block ID. A session-wide recorder with independent per-worker cursors or a dedicated recorder per worker can both work. Creating a process or an empty log file alone does not confirm subscription readiness.

Use the orchestrator harness's background completion mechanism to wake the orchestrator. In Claude Code, a background Bash waiter can exit when it finds the next actionable event. Its exit wakes Claude while the recorder keeps collecting. Resume from the last consumed event, including events already recorded while Claude handled the previous one. If the harness cannot wake a finished turn, keep the orchestration turn active while waiting.

- Filter by the exact worker block ID and `program_status_changed`. Track whether **this dispatch** has entered `working`; a startup `idle` or a previous round's `done` can otherwise produce a false completion.
- Handle each worker independently. When B finishes first, process B immediately and leave A's waiter active. Before yielding, account for every outstanding worker, including workers awaiting user input.
- On timeout or a disconnected stream, capture the pane and reconcile live state with the last recorded event. Recover the watcher if the worker is still active. Report an uncertain delivery or outcome instead of sending the same brief again.

| Observed event | Orchestrator action |
|---|---|
| `working` | Mark this dispatch active, or resumed after a decision. Continue listening. |
| `blocked`, `kind=permission` | Read the actual command, directory, requested permission, and available choices. Apply the decision policy below. Keep recording. |
| `blocked`, `kind=question` | Read the question and options. Apply the decision policy below. Keep recording. |
| Other `blocked` or an unfamiliar prompt | Inspect the pane and identify what the worker needs. Surface the original prompt when user input is required. |
| `done` after this dispatch started | Read the result and check the brief's acceptance criteria. Close the dispatch waiter once its outcome is recorded. |
| Return to `idle` after activity | Wake and inspect. Record a verified interruption, rejection, or completed result as appropriate. If the outcome is unclear, inspect the pane, transcript, or repository evidence before acting. |
| Error, closed pane, or lost connection | Record what is known, check work already produced, and reconcile before restarting or redispatching. |

A denied command has been observed to produce `blocked/permission → working → idle` in about 33 ms between the last two events, with the turn interrupted and no final worker message. A structured question has produced `blocked/question → working → done`. Preserve event order. After `idle`, consume any already-buffered changes and inspect current state before finalizing the outcome. A worker can also ask a question in ordinary final text; read the report even when Rex says `done`.

## Handle decisions and notifications

- **Known answer.** Answer an interactive question when the user's current brief, stated preference, or delegated decision authority determines the answer. Record the choice and its basis.
- **Delegated permission.** Select “allow once” only when the user has authorized the orchestrator to handle that approval and the actual command, directory, and effects match the authorization. A general request to finish a task does not by itself delegate all permission prompts. Respect the agent harness's approval policy.
- **User decision.** For a new tradeoff, expanded permissions, or an ambiguous choice, leave the prompt open. Tell the user which project and worker need attention, what is being asked, and which options are available. Continue processing other workers.
- **Before sending any selection**, re-read the exact block and verify that the same prompt is still active. The user may have just answered on their phone. If the state changed, consume the new events. If the UI cannot be identified reliably, let the user operate it.
- After an explicit denial, record the interruption. Do not retry the operation or route around the denial. Resume with a different approach only within the user's instructions.
- Show decision requests in the orchestrator tab. If the user has configured and authorized a mobile notification channel, use it for decisions that genuinely need them. Deduplicate notifications for the same outstanding prompt. Only report a phone notification as sent when the delivery integration acknowledges it. Rex status events alone establish that the orchestrator was alerted.

## Implement, review, and ship

1. **Brief the worker.** Include the goal, boundaries, exact worktree and branch, acceptance criteria, and validation commands. Request commit SHAs, commands actually run, exit status, results, and open questions. For implementation, have the worker commit locally and wait for instructions before pushing.
2. **Verify the result.** Inspect the branch commits, working tree, and validation evidence. Distinguish finding a test command from running it. Resolve discrepancies with the same worker.
3. **Review the exact revision.** Give a fresh interactive reviewer a detached review worktree at the candidate SHA. Include base SHA, revision SHA, criteria, and worker validation evidence. Ask it to inspect the diff, rerun appropriate checks, make no edits, and return `APPROVE` or concrete findings.
4. **Route fixes.** Send findings verbatim, with the reviewed SHA, to the same implementation worker. Start a new dispatch watcher. Give each new revision a fresh reviewer. After three review rounds without agreement, present the unresolved disagreement to the user.
5. **Open the PR and check CI.** For a task authorized through PR, have the worker push and open the PR after the exact branch head is approved. Record the URL. Send CI failures and actionable review comments back to the worker with their original evidence. Review changed SHAs before pushing again.
6. **Hand off.** Report task status, branch, approved SHA, validation, CI, PR URL, and outstanding decisions. Merge, deploy, or remove worktrees only within the user's explicit authorization for that action. Record the outcome.

## Resume and coordinate across projects

On restart, reconcile task records with `rex session inspect`, block listings and captures, `git worktree list --porcelain`, branch heads, and current PR/CI state. Check which workers and recorders are still live. Restore watches from the last reliable position. If there is a gap, inspect the actual worker and its outputs before sending anything. A matching tab label alone does not identify the same worker or turn.

For a cross-project dependency, identify the destination orchestrator by its project, Rex session, and full block ID. Send a scoped request with an ID and acceptance criteria only when the destination is ready for input. Record the request and continue independent work. Each orchestrator owns its project's workers and records. Cross-project messages carry no additional authority to merge, deploy, or remove resources.
