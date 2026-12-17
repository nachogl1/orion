# Runbook

What a person sees orion do in a project, and what to do about it.

## At session start: an orion update

- **`updateMode: ask`** (the default): when a higher orion version exists, the session asks "Update now" or "Not now".
  A yes makes the agent ship the update through its own pull request: a worktree on `feat/orion-update-v<new>` from
  the default branch, `orion.sh update` there, the project's gate, a pull request titled
  `chore(orion): update orion from <old> to <new>` merged once its checks are green, then a pull into your folder.
  "Not now" keeps quiet until the next version.
- **`updateMode: auto`**: the same, without asking. Until the pull request merges, every session start asks again.
  A run that stopped (red checks, checks still pending, a person merges) is picked up by the next one from its
  branch, which reports the waiting pull request's link instead of starting over.
- **`updateMode: off`**: nothing newer from orion is offered: no update check, no rules check (`/orion-verify`), no
  status line offer, no mod offer and no personal rules offer. Each still runs by hand: `/orion-verify`,
  `bash .claude/orion/orion.sh statusline merge`, `bash .claude/orion/orion.sh mod install <name>`, and asking to go
  through orion's personal rules. Rules that changed while it was `off` are asked about once when it is `ask` or
  `auto` again. Letter case and spaces around the value do not matter (`OFF`, ` off ` are `off`).
- **A value orion does not understand** (`false`, `never`, an empty string), or a `config.json` saved as UTF-16 (as
  Windows PowerShell 5.1 writes it): orion treats it as `off`, and every session start says so in one line, naming
  `ask`, `auto` and `off` (and, for UTF-16, that the file must be saved as UTF-8), until the file is fixed.
- Your own folder is never updated by the session-start hook. If an update reaches it as uncommitted files anyway,
  see the next section.

## When an orion file is missing or damaged

- `bash .claude/orion/orion.sh repair` re-copies every file orion owns from the commit already installed (line 1 of
  `.claude/orion/VERSION`), in every update mode. The installed version, `VERSION` and `config.json` stay as they
  are; only what was missing or changed comes back. `/orion-verify` runs it for the files it finds missing.
- A project skill of your own in an orion skill's place is skipped; `repair --force` replaces it, only on your word.
- When that commit cannot be fetched (no network, or the source no longer has it), nothing changes: one line, exit 1.
  `/orion-verify` then asks whether to update to the newest orion instead.
- After an update by an older orion (16 or earlier) left line 5 of `VERSION` empty, the next session start under
  `ask` or `auto` writes the release number back there without a word; the old script's own
  `ORION_VERSION: No such file or directory` line during that update stays, since only a version set by hand could
  silence it.

## At session start: orion's files left uncommitted

- When an orion skill (a folder under `.claude/skills/` with an `.orion-managed` marker) or a file
  `.claude/orion/.orion-manifest` lists differs from the last commit in the main checkout, the session says so and
  asks "Ship them" or "Not now". It never discards them: they may hold edits of your own.
- A yes ships them through their own pull request the same way. A first install nobody committed also brings
  `.claude/orion/config.json`, `.claude/settings.json` and `CLAUDE.md`; since it changes `CLAUDE.md`, a person merges
  that pull request.
- "Not now" asks again at the next session start while the files still differ. Commit them yourself, on a branch, to
  stop it.
- Silent in a linked worktree, outside a git repository, and for files that are the project's own
  (`.claude/orion/config.json`, skills without the marker).

## During install

- The update-mode question now reads `auto - an agent ships it through its own pull request without asking`.
- Two more questions follow it: the development branch (where daily work starts and merges) and the release branch
  (where the project deploys production from). Enter keeps the current default branch for both; the same name for both is a
  one-branch project. Without a terminal, pass `--dev-branch <name>` and `--release-branch <name>`.
- A development branch other than the current default becomes the repository's default branch on GitHub, and a
  declared branch that does not exist yet is created from the current default. orion then says what it left alone:
  open pull requests keep their old base (`gh pr edit <N> --base <development branch>`), a workflow that runs only on
  a push to the old default gets no run, and a workflow started by hand or on a schedule runs on the new one.
- It also names each workflow that checks only pull requests into branches it lists, when the development or the
  release branch is not one of them: pull requests into that branch get no checks, which counts as red, so nothing
  merges until you add the branch there. orion never edits the workflow; `bash .claude/orion/orion.sh verify` warns
  about it too (`ci-branches`), and `/orion-verify` offers the exact edit on your yes.
- When it cannot make the change (no `gh`, no GitHub remote, no admin right), it prints the one step to do by hand
  and the install still finishes. Change the names later with `bash .claude/orion/orion.sh branches --dev <name>
  --release <name>`.

## When a project has a staging website

- A project with a release branch may deploy a staging website (a test copy real users do not depend on, whatever the
  project calls it) from its development branch. Production still deploys only from the release branch.
- It says so in one line of its `CLAUDE.md`: `- Staging website: deploys to <where>, from the development branch
  <name>.` A new project with two branches gets that line to fill, under "Production deploys to"; delete it when there
  is no staging. A one-branch project gets no such line. An older project adds the line itself.
- `/orion-verify` accepts a stated staging deploy without a word. For a deploy from the development branch that is not
  stated, it asks whether it is staging, then writes the line or offers to limit the deploy to the release branch. It
  warns when a workflow could deploy production from the development branch, by a push or on a schedule, and asks when
  the files do not show which one it deploys. It edits a workflow only on your yes.
- `/dev-next` does not wait for the staging deploy after a merge. A failed one stops nothing and files no issue, so
  watch it yourself.

## When `/harvest` decides a note

- **Fix now** no longer changes anything in the harvest's own pull request: each such note is handed to `/dev-quick`,
  which files it as a story that `/dev-next` builds, reviews and merges, before the harvest moves its bookmark. When
  `/dev-quick` is not installed, a gate command in `CLAUDE.md` still reads `TBD`, or its run ends without filing an
  issue, the note becomes a ticket instead, so no note to fix now is lost.
- The harvest's pull request holds no code change: only the bookmark, the changelog file, rule edits in the
  project's own `CLAUDE.md` or own skills and, when you say yes to the PRD question, the PRD edit. It never edits orion's files (a skill carrying `.orion-managed`, anything under
  `.claude/orion/`), since every update overwrites them: a lesson about orion itself is listed at the end under
  **Lessons for orion**, as text to paste into an issue on orion's repository.

## Who merges a story

- The agent merges a story's pull request whatever it touches, `CLAUDE.md`, the PRD or an ADR included. A story you
  want to merge yourself must be labelled `needs-human`, with that reason as its last comment: no agent builds it.
- The pull requests of the skills you run (`/harvest`, `/harvest-qa`, `/reconcile`, `/wayfinder`, `/prd-to-tickets`,
  an orion update) still wait for you when they touch the PRD, an ADR, the UX prototype or `CLAUDE.md`. One with no
  code change (logs, bookmarks, documents, an orion update) gets no fresh-agent review.
- After an orion update that changed the rules, the agent lists each line of your `CLAUDE.md` that now contradicts
  them, with a proposed rewrite; the fix lands in a separate pull request, never in the update's own.

## At session start: GitHub's default branch is not the declared one

- Every session refreshes this clone's idea of GitHub's default branch (`origin/HEAD`). When it differs from the
  development branch in `.claude/orion/config.json`, the session says so once a day; `/orion-verify` offers the fix
  and runs it only on your yes. Silent when the remote cannot be reached.

## At session start: a new status line

- The status line now draws four short lines instead of one long one: the session (time, name, context, model,
  effort), then spending and usage limits, then git (absent outside a git repository), then the folder. It reaches
  your computer once you take or merge the newer status line at the session start offer.
- A release that changes only the status line's help text (its `*.md` files) is no longer offered: the session start
  and `orion update` say nothing, and the new help text comes in with the next change you take or merge.
- A project on an orion from before three-part version numbers keeps offering its own older status line until
  someone runs `orion update` there. Answering it no longer makes your updated projects ask again, unless taking it
  changed your copy's files. orion keeps its own note of what you took or skipped in `~/.cache/orion/statusline-seen`.
- On Windows, taking the status line while a program holds `~/.claude/statusline` open replaces its files in place,
  where it used to nest the new copy inside as `statusline.new/` and then call every later offer "your own edits".
  Such a leftover is no longer counted as an edit, and the next take or merge removes it.

## When `/clear-git-resources` lists the branches

- The release branch (the one the project deploys production from) is listed as kept, local and remote, with no delete command,
  even when every commit on it is already on the default branch. It is the `releaseBranch` named in
  `.claude/orion/config.json`; an install from before that key counts `main` as the release branch whenever the
  default branch is another one. A one-branch project sees no change.
- Every branch name and path in a delete command it prints sits in single quotes, so a name holding spaces or shell
  characters is read as plain text and the command deletes only what it names.

## When `/orion-verify` lists a skill that is not in the project

- The project's `CLAUDE.md` names a skill that is not installed under `.claude/skills/` (a personal one in
  `~/.claude/skills/`, say). Teammates without it cannot follow that rule, and the check cannot see whether the skill
  keeps orion's rules. On your yes, it copies the skill into `.claude/skills/` (read it first for personal data, since
  it becomes a shared file) so the check reviews it, or removes the reference.

## When `/orion-verify` checks the commands table

- `orion.sh verify` prints one `WARN  claude-md-row` line for each commands-table row the rules rely on that your
  `CLAUDE.md` lacks (build, full suite, one file, one test, typecheck, lint). A row counts as present when
  its label holds the row's key word in any case (`lint` for the lint row), so a reworded label still counts.
- `/orion-verify` then works out the command from your CI workflow, build files or README and proposes the row with
  its source; it adds the row only on your yes. When the row is there under a label the key word misses, it offers to
  rename that label to orion's wording and keeps your command.
- orion no longer sizes a test run's parallel workers ("test copies"): the full suite runs exactly as your
  `CLAUDE.md` lists it. A "Test copies" row an older orion wrote is read by nothing; `/orion-verify` offers once to
  delete it and never asks you to fill it.

## The status line's month-to-date cost

- The cost figure comes from `ccusage@20.1.2`, run through `npx` at that one exact version, never whatever release the
  package registry serves that day. A newer version comes only with a newer orion status line, offered at the session
  start the usual way; until you take it, the figure stays as that version computes it.

## When `/orion check` or `/orion-verify` reports something

- `/orion check` with no output means orion is up to date and nothing is waiting, when `updateMode` is `ask` or
  `auto`. Under `off` it looks for nothing newer from orion, so no output then says nothing about whether orion is up
  to date. Any message is relayed for what it says (a newer orion, a refused pull, changed rules, the branch or
  worktree limit, and so on), and an update is offered only when the message names a newer orion.
- `/orion-verify` now fixes four more failures: a `branchLimit` or `worktreeLimit` that is neither a whole number nor
  `off` is repaired like the update mode (it asks when your intent is unclear), a missing `CLAUDE.md` is restored as
  the starter by `orion.sh repair`, and two skills declaring the same name are fixed only on your yes when one of
  them is the project's own.
- A new project's `CLAUDE.md` labels the dev server row "if any: how to start the product; the QA pass needs it".
  `/harvest-qa` starts the product with that row's command and stops without it; an older project's label still
  works, since the row is found by what it is, not by its words.

## When `/dev-next` meets text from someone without write access

- Only text written by an owner, member or collaborator of the repository binds a `/dev-next` run. A comment from
  anyone else is never followed, whatever its heading, and never answered, deleted or hidden: the run report on the
  `audit/<login>` branch names it in one `friction` line, so `/harvest` brings it to you.
- A story opened by someone without write access is not taken automatically: the first batch of questions asks about
  it, recommending to leave it alone, also when it has no label yet (it is never recommended `agent-ready`) and when
  you name it to resume it. A yes holds for that run only; the next run asks again.
