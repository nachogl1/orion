<p align="center">
  <img src="assets/orion-twinkle.gif" alt="orion: plan, build, review, learn. The AI development lifecycle for Claude Code" width="520"/>
</p>

# orion

> [!CAUTION]
> **orion is an experimental framework, provided as-is with no warranty. You are responsible for how you use it and for every change its agents make in your projects.** orion tells an AI assistant how to work in your project, and the assistant will run commands and edit files on your machine. Review what you install, keep your work saved, and use it at your own risk. It is under constant improvement.

**orion is a framework you install into your own project** to help you build software better and faster with [Claude Code](https://claude.com/claude-code), Anthropic's AI coding assistant.

Once installed, it lives inside the project itself, so there is nothing for teammates to set up: whoever clones the project gets orion with it, and improvements arrive with a normal update.

## What you get

- **Skills** – ready-made abilities for the everyday tasks of a software project, which the assistant can run on request.
- **Working rules** – a set of mandatory good practices your project's own instructions file (`CLAUDE.md`) imports, so the assistant works the same careful way for everyone on the team. Your `CLAUDE.md` holds the facts that are specific to your project and stays yours.
- **A status bar** (optional, per computer) – four short lines at the bottom of the assistant that show useful live information such as time, cost and usage while you work.

## How the skills fit together

orion's skills are built around one way of working, from a first idea to finished, checked software. You do not have to use all of them, but they are designed to hand over to each other:

1. **Find out what to build.** `/wayfinder` takes a loose idea, names the destination it is heading for and turns every open question into a small decision ticket. It settles them one at a time until the way is clear.
2. **Write it down.** You turn the decisions into a PRD (a product requirements document: a plain description of what the software should do), kept in the project under `docs/PRDs/`; the agent never writes one on its own. A decision that would be hard to undo later is recorded as a short ADR (a decision record) under `docs/ADRs/`, which you approve before any work on it starts.
3. **Cut it into work.** `/prd-to-tickets` splits the PRD into epics and stories on GitHub Issues, arranged so several people or agents can build in parallel without getting in each other's way. `/dev-quick` is the side door for a change that has no ticket yet: ask an agent for the change, say yes when it offers `/dev-quick`, and it files the issue and ships it. It only asks questions when something is unclear.
4. **Build, review, merge.** `/dev-next` picks the next free story and takes it all the way: it claims it, builds the change on its own branch, has a fresh agent review it, merges once the automatic checks pass, closes the story and writes an audit of how the run went.
5. **Check the work and learn from it.** `/harvest-qa` re-tests every finished story against the main branch, shows you what failed and how much it matters, and files a bug for each one you choose. `/harvest` goes through the notes each run left behind (problems spotted, things that slowed it down, tips) with you and turns what matters into tasks. Both feed new issues back into the list, so the loop continues. `/reconcile` is the periodic sanity check that the issues, the PRDs and the code still describe the same product.

<p align="center">
  <a href="https://nachogl1.github.io/orion/"><img src="docs/guide/orion-workflow.svg" alt="The orion workflow: define (stakeholders and brief, /wayfinder, the PRD, /prd-to-tickets), build (/dev-next: claim, Q&amp;A, develop, review, merge, audit), learn (/harvest-qa, /harvest, /reconcile), and the skills that are always available" width="100%"/></a>
</p>

**[Open the interactive guide](https://nachogl1.github.io/orion/)**: click any box to see what happens at that step, what you do and what it leaves behind. The guide also explains each part orion installs (the base rules, the skills, your personal rules and the status bar), where it lives and how it is updated. Amber boxes are steps you lead, violet ones you take with an agent, blue ones an agent leads, and teal ones are where the work is kept; a person badge marks where you decide.

A few skills sit outside this loop and help with the project around it: `/orion` and `/orion-verify` keep the installation itself healthy, `/clear-git-resources` tidies up the branches, worktrees and leftover files the loop leaves behind (it deletes your own stale leftovers whose work is already safe, asks before deleting anyone else's, and never touches unfinished work; the session-start hook offers it once the project has 20 or more branches or 20 or more worktrees), `/handoff` packs up a conversation for the next session, and `/project-handover` and `/generate-project-writeup` produce shareable documents that explain the project to newcomers and stakeholders.

## Install

You need two things on your computer first:

1. **Git** – the tool that downloads and tracks code. On Windows, install [Git for Windows](https://git-scm.com/download/win).
2. **Claude Code** – the AI assistant itself. Follow the [Claude Code setup guide](https://docs.anthropic.com/en/docs/claude-code/setup) and open it once inside your project.

Then open a terminal **in your project folder** and paste one line:

**Mac, Linux or Git Bash**

```sh
curl -fsSL https://raw.githubusercontent.com/nachogl1/orion/main/orion.sh | bash -s -- init
```

**Windows PowerShell**

```powershell
irm https://raw.githubusercontent.com/nachogl1/orion/main/orion.ps1 | iex
```

The command fetches the latest orion and first tells you what its agents then do on their own: claim issues, file tickets and merge their own pull requests once the checks are green. Say yes and it puts orion into your project and tells you what it added; say no and nothing is installed. For an unattended install (a script, or no terminal to answer in), add `--yes` to say yes up front.

Before you save (commit) those files, open Claude Code in the project and type `/orion-verify` (the first session asks for it anyway). It checks that everything fits together: your project's instructions file, the rules it now imports, the skills (orion's and any you already had) and the settings. It repairs what is mechanical by itself, asks before changing anything that is yours (filling in the build and test commands it finds in your project, moving a folder the rules expect somewhere else, letting orion's files past your `.gitignore`), and tells you what is left. Then commit the files so your teammates get them too. It offers the check again whenever orion's rules change (unless updates are `off`), after an update or after you pull one a teammate made, and once on a computer where the project is new (a fresh clone); every worktree of one clone counts as the same project. It also looks for clashes with your own personal rules file. You can repeat the check any time by typing `/orion-verify`.

Prefer to let the assistant do it? Open Claude Code in your project and say *"set up orion in this project"*. It shows you the same notice first and installs (with `--yes`) only once you agree.

The status bar is not installed by default, because it is a personal setting rather than part of the project. If you want it, add `--statusline` to the end of the Mac/Linux command above, or answer *yes* when the installer asks.

The installer also asks for two branches: the *development branch*, where daily work starts and merges, and the *release branch*, where the project deploys production from. Press Enter to keep the current default branch for both, or add `--dev-branch <name>` and `--release-branch <name>` to the command. A development branch other than the current default becomes the repository's default branch on GitHub; orion changes no other setting there. With two branches, a staging website (a test copy) may deploy from the development branch: the new `CLAUDE.md` has a line to say so.

## Keeping it up to date

orion has one version number, raised each time something a project receives changes. Each time you start a session, it checks whether a higher number exists and, only then, asks whether you want to update; say "not now" and it stays quiet until the next number. Say yes and an agent ships the update through its own pull request: it updates orion in a separate working copy of the project (a worktree), runs the project's checks, merges once they are green and then brings your folder up to date. The update never runs in your own folder, and nothing is ever changed without your say-so. If orion's files in your folder ever differ from the last commit (an install or update nobody saved, or edits of your own), each session start says so and offers to ship them the same way; they are never thrown away.

The status bar is offered too: once a newer one reaches the project (one that changes more than its help text), everyone is asked at their next session start whether to take it, even with automatic updates on (with updates `off` it is not offered: take it any time with `bash .claude/orion/orion.sh statusline merge`). If you changed your own status bar, saying yes merges the new changes into yours and keeps your edits.

orion also recommends rules for your own personal instructions file (`~/.claude/CLAUDE.md`, the one that follows you into every project): how the assistant should reply to you, and good working and git habits. When there are rules you have not been offered yet, the session start asks once whether to go through them, and asks again only when orion adds or changes one. Say yes and the assistant walks you through them in small batches; you accept, skip or reword each one. What you accept is added to one section at the end of your file, and the rest of the file is never touched. Nothing is ever written without your yes, not even with automatic updates on, and with updates `off` you are never asked (you can still say *"go through orion's personal rules"* any time). Uninstalling orion leaves your file as it is.

If you would rather have updates shipped that way without being asked each time, choose *auto* when the installer asks during install (or add `--update-mode auto` to the install command). You can change your mind later by editing `updateMode` in `.claude/orion/config.json` to `ask`, `auto` or `off` (letter case and spaces do not matter). `off` means orion offers nothing newer at all: no update, no rules check, no status bar, no mod and no personal rules, and you run each by hand when you want it (`/orion-verify`, `bash .claude/orion/orion.sh statusline merge`, `bash .claude/orion/orion.sh mod install <name>`). A value orion does not understand, or the file saved as UTF-16, counts as `off`, and each session start says so in one line until you fix it. If an orion file goes missing or gets damaged, `bash .claude/orion/orion.sh repair` puts it back from the version you already have, in any mode, without updating anything. The same file holds `branchLimit` and `worktreeLimit` (20 each by default): once the project has that many branches (local and remote together) or that many worktrees, the session start offers the `/clear-git-resources` tidy-up; set them higher, or to `off`, if you prefer not to be asked. Every session also starts by pulling the latest commits of the branch you are on, only when that can be done without a merge; if it cannot, you are told in one line.

## Why it works this way

- **Harvest and QA run apart from each pull request.** Each story `/dev-next` merges leaves its notes and QA checks behind; `/harvest` and `/harvest-qa` work through them later in one long batch session per harvest, instead of about 30 minutes on every pull request. That saves time and machine resources, and `/dev-next` tells you when one is due.
- **The status bar** shows, without you asking: session time and name, how full the conversation is, the branch with its stashed, untracked, modified, unstaged and unpushed counts, session and month cost, the model and its effort level, and, on a subscription, your 5-hour and weekly usage.
- **Your personal rules** make the assistant reply in a way you can follow (short labelled lines, problems first, one next step, a risk line marked `Risk (open):` or `Risk (fixed):`) and carry good working and git habits into every project. You take only the ones you want.

## License

[MIT](LICENSE) — free to use, modify and redistribute with attribution.
