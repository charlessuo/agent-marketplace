# herdr

Runs a project's work through Herdr or Rex: Claude orchestrates,
Codex workers implement in their own branch and worktree, separate Codex
reviewers review, and each approved change goes through a PR and GitHub Actions
before it reaches you.

## Requirements

For `herdr-orchestrate`:

- Herdr 0.9.5 or later, with Claude running inside a Herdr pane (`HERDR_ENV=1`).
- Herdr's own `herdr` skill installed. `herdr --skill` prints it. This plugin
  relies on it for command details and doesn't copy them.

For `rex-orchestrate`:

- Claude running inside a Rex terminal (`REX_BLOCK` is set).
- The `rex` skill, or the guide that `rex skill show` prints.

For both:

- The Codex CLI, and `gh` signed in to the repository's GitHub account.

## Install

Install it only where the orchestrator runs. Codex workers shouldn't see the
orchestration rules, so don't add it to the Codex installation the workers use.

```
/plugin marketplace add charlessuo/agent-marketplace
/plugin install herdr@agent-marketplace
```

## Usage with Herdr

Open the project in Herdr, start Claude in a pane there, and ask:

```
/herdr:herdr-orchestrate Add rate limiting to the public API and a
`--dry-run` flag to the import CLI. Two tasks, independent.
```

Claude then:

1. names itself `orch-<project>` and plans the two tasks;
2. creates a branch and worktree for each, opens a worker tab, and starts a
   Codex worker per task in visible panes without taking your focus;
3. starts a fresh Codex reviewer for each revision and sends findings back
   until the reviewer approves;
4. has the worker push and open a PR, sends GitHub Actions failures back
   through the same loop, and sends you a Herdr notification when CI passes.

Merge on GitHub and tell Claude, or ask it to have the worker merge. Claude
asks before merging, deploying, or removing a worktree, unless you already
authorized it.

Task records live in `<git-common-dir>/herdr-orchestrate/`, so after a restart
Claude checks them against live agents, worktrees, and PRs before continuing.

## Usage with Rex

Start Claude in a tab of the project's Rex session, and ask:

```
/herdr:rex-orchestrate Add rate limiting to the public API and a
`--dry-run` flag to the import CLI. Two tasks, independent.
```

Claude follows `rex events` to see when a worker finishes, needs a decision, or
stops. The plugin does not include a script for this. The skill describes the
recorder and the background wait, and Claude sets them up for each run.

Task records live in `<git-common-dir>/rex-orchestrate/`, separate from the
Herdr records.

## Skills

- `herdr-orchestrate`: the orchestrator's workflow in Herdr. It covers layout, task
  records, worker and reviewer briefs, the review and PR loop, coordination
  with other projects' orchestrators, and resuming.
- `rex-orchestrate`: the orchestrator's workflow in Rex. It covers task records,
  event watching for each dispatch, approvals and questions, the review and PR
  loop, and resuming.
