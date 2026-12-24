# Diversion AI Plugins

Diversion plugin for Claude Code and Codex. It captures your Claude Code and Codex conversations and links them to the commits they produced -- so you can later query why any change was made, what was discussed, and how decisions were reached. Works in two flavors of repository:

- **Diversion workspaces** -- each `dv commit` that the agent runs links to the session.
- **Git repository continuously synced to Diversion** -- the agent's commits get a `Diversion-Checkpoint-Id` trailer (Claude is asked to add it; in Codex the plugin adds it), and Diversion's git import links them to the session after the push.

## What you get

- **Checkpointed chat history.** File edits and shell commands record a checkpoint that covers the new part of the transcript.
- **Commits linked to their chat.** In Diversion repos, `dv commit` links the commit to the latest checkpoint of the session. In git repos continuously synced to Diversion, the commit message gets a `Diversion-Checkpoint-Id` trailer; the link appears once the commit is pushed and Diversion imports it.
- **`dv` as the default VCS in Diversion workspaces.** The plugin tells Claude to use `dv` (not `git`) for commit, branch, merge, etc.
- **Plain `git` in Git repositories continuously synced to Diversion.** You and the agent keep using `git`. The plugin asks Claude to add a trailer to its commits, and uploads the session transcript. See [What the plugin runs and sends](#what-the-plugin-runs-and-sends).
- **`/diversion:ask` slash command.** Ask questions about any commit, file, or feature -- the analyst blames the relevant files, picks the commits that matter, and reads each commit's linked chat transcript to answer. Works in both flavors: in Diversion workspaces it blames with `dv` and looks up `dv.commit.*` ids; in git repos synced to Diversion it blames with `git` and looks up commits by SHA.
- **`/diversion:checkpoint-status` slash command.** Print a one-line summary of the current session's checkpoint state.

Failure mode is fail-open: if anything goes wrong (no `dv` on PATH, repo not synced to Diversion, server unreachable) the tool call proceeds unchanged.

## Install

### Prerequisites

- The latest version of Diversion, which provides `dv` on your `PATH`. With an older version, Claude Code sessions are not recorded. To install it, follow the guide at https://docs.diversion.dev/quickstart.
- Launch `claude` from inside a `.diversion/` workspace (or a subdir of one).

### Install via the Claude Code marketplace

Run inside Claude Code:

```
/plugin marketplace add DiversionCompany/diversion-ai-plugins
/reload-plugins
/plugin install diversion@diversion
```

After install, quit Claude Code (`/quit` or Ctrl-D) and relaunch from the repo you want to use it in:

```bash
cd path/to/your/diversion/repo
claude
```

### Updating

```
/plugin marketplace update diversion
/plugin install diversion@diversion
```

Then relaunch `claude`.

### One-time: stop the permission prompts

By default Claude Code prompts before running each `dv` (and, in git workspaces, read-only `git`) subcommand the plugin invokes from `/diversion:ask` and `/diversion:checkpoint-status`. In git workspaces it also prompts before `/diversion:ask` reads a downloaded transcript, because the transcripts are in your user cache folder, outside the repo. Add the plugin's patterns to `~/.claude/settings.json` once. They cover read-only `dv` and `git` commands, reading the downloaded transcripts, `dv branch -c`, which creates a branch, and `dv claude-hook`, which loads transcripts and sends data such as your `/diversion:ask` questions to Diversion:

```
/diversion:setup-permissions
```

The command also asks if you want to add rules for `dv commit`, `git commit` and `git add`. With them, Claude commits without asking you, in every repo on your computer and also with flags such as `--amend` and `--no-verify`. Without them, Claude Code asks before each commit, unless your permission mode or another rule allows it.

The command edits `~/.claude/settings.json` in place, only adds missing entries, and prints which ones were new. Restart Claude Code afterwards.

## Using `/diversion:ask`

`/diversion:ask <query>` answers questions about your repo by combining the code, blame/log metadata, and the Claude Code transcripts that were captured at commit time. The raw transcripts stay inside a sub-agent's context; only the summarized answer comes back to your session. The command auto-detects your workspace: a `.diversion/` workspace routes to the `dv`-based analyst, a `.git/` workspace synced to Diversion routes to the `git`-based analyst.

You can ask about:

- **A specific commit** -- "what was the AI doing in `dv.commit.41508`?" (or a git SHA in a git workspace).
- **A file or path** -- "why was `core/src/api/auth.py` rewritten last month?"
- **A feature or area** -- "how did we end up with the current merge-conflict resolver?"
- **A line range** -- "explain `core/src/sync/engine.py` lines 120-180."
- **A time window** -- "what AI-assisted work landed last week?"

Examples:

```
/diversion:ask dv.commit.41508
/diversion:ask 0123456789abcdef0123456789abcdef01234567
/diversion:ask why did we change the retry logic in core/src/sync/engine.py
/diversion:ask summarize last week's AI work on the auth subsystem
```

In a git workspace, `/diversion:ask` resolves a commit only after it has been pushed to the Diversion-synced remote (the link materializes at import time); commits that are still local-only return "no trajectory".

Follow-up questions on the same subject reuse the analyst's local cache, so they're cheap -- just keep asking.

## Codex

The same plugin works in the Codex CLI. It records your Codex conversations and links them to your commits, like in Claude Code.

### Install

The hooks need a recent `dv`, so update Diversion to the latest version first. Then run:

```
codex plugin marketplace add DiversionCompany/diversion-ai-plugins
codex plugin add diversion@diversion
```

### Trust the hooks

Codex does not run plugin hooks until you trust them. Start `codex` in your repo, run `/hooks`, and trust the Diversion hooks. After a plugin update, Codex can ask you to trust them again.

### One-time: let `dv` run outside the sandbox

`dv` talks to the local Diversion agent over the network, and the Codex sandbox blocks the network. So in the sandbox every `dv` command fails, or Codex asks before it runs. To fix this, run this once and restart Codex:

```
$diversion:setup-permissions
```

It copies the plugin's rules file to `~/.codex/rules/diversion.rules`. The rules let Codex run `dv` commands outside the sandbox without asking, including commands that change a repo, such as `dv commit` and `dv merge`. Codex still asks before these commands: `dv repo -d`, `dv workspace delete`, `dv obliterate`, `dv prune`, and `dv api`. Other commands still run in the sandbox, without network access.

Once you trust the hooks, the plugin also writes this file at the start of a Codex session when it is missing or different, so it replaces your own edits to the file.

### Updating

Codex updates the plugin on its own when it starts. To update right away, run `codex plugin marketplace upgrade diversion` and restart Codex.

The rules file comes from `dv`, so a Diversion update can change it. When the plugin writes new rules, it asks you to restart Codex.

### Ask about a commit

Use the `$diversion:ask` skill. It works like `/diversion:ask` above:

```
$diversion:ask dv.commit.41508
$diversion:ask why did we change the retry logic in core/src/sync/engine.py
```

### Notes

- If a `dv` command fails with `timeout waiting for agent to become ready`, the sandbox blocked it. Run `$diversion:setup-permissions` and restart Codex, or approve the command.
- In a Diversion workspace that has no `.git` directory, trust the folder when Codex asks.

## What the plugin runs and sends

The plugin runs `dv`, the Diversion CLI, from its hooks. Without `dv` on your `PATH`, the hooks send nothing.

In Claude Code, no hook runs before a tool call, so the plugin cannot approve, block, or change a command.

| Hook | What it does |
| - | - |
| SessionStart | In a Diversion workspace, tells the agent to use `dv`. In a git repo, sends the URL of the `origin` remote and the branch name to Diversion, to find out if the repo is synced to Diversion. In Claude Code, also asks Claude to run a status command before a commit, so that there is a checkpoint to link to, and to add a `Diversion-Checkpoint-Id` trailer to commits in a synced git repo. In Codex, also writes the rules file described above. |
| PreToolUse, before file edits and shell commands (Codex only) | Uploads the new part of the session transcript and records a checkpoint. When a command contains `dv commit` or `git commit`, adds the checkpoint and session ids to it. |
| PostToolUse, after file edits and shell commands | In Claude Code, uploads the new part of the session transcript and records a checkpoint. After Bash commands only: in Claude Code, sends the new commit SHA to Diversion after a `git commit` without the trailer, and when a history command such as `git log` or `dv show` prints a full commit id, reminds the agent about `/diversion:ask`. |
| SessionEnd | Deletes the transcripts that `/diversion:ask` downloaded to your computer, except when the session ends with `/clear`. |

When Claude runs `dv commit`, `dv` itself links the commit to the last checkpoint of that session.

What `dv` sends for the plugin:

- **Session transcripts:** your prompts, the files you attach, the agent's replies and thinking, and its tool calls with their output, which includes the contents of files that the agent read. They also hold context that the coding agent adds, such as its system prompt, the git status, the lists of skills and tools, the text of the skills that it uses, instructions from MCP servers, the output of your other hooks, and the ids of your Claude or ChatGPT account and organization. The first upload holds the whole session so far, including work in other folders. Each checkpoint also has your latest prompt, the model name, and the paths of the edited files. The plugin sends these only from Diversion workspaces and from git repos linked to a Diversion repo, even if the sync is off.
  - In Claude Code, `dv` removes your email address and the instruction files (`CLAUDE.md`, `AGENTS.md`, rules, and auto memory) that Claude Code adds to the transcript.
- **`/diversion:ask` questions:** the text of each question.
- **Usage events:** one for every `dv` command that the plugin or the agent runs, in any folder, including each hook run. The event holds the full command line, so it includes the text of `/diversion:ask` questions and `dv commit` messages. When `/diversion:ask` finishes, another event says which coding agent ran it, which kinds of commands it used, how many commits and transcripts it read, whether it succeeded, and the repo, workspace and branch ids. Diversion adds your account name and email, your IP address, and details about your system, such as the operating system, to usage events.
- **Error reports:** `dv` sends its errors to Diversion's Sentry account, also on self-hosted installs. A report has your account id, email, username, a device id, the names of your computer and of the Diversion server you use, your time zone, and recent `dv` log lines, which can include command lines.

Login goes to `auth.diversion.dev`, and error reports go to Sentry. Everything else in this list goes to the Diversion API, `api.diversion.dev`. For `/diversion:ask`, `dv` downloads transcripts from Diversion's file storage. Diversion cloud passes usage events to its analytics providers, Segment and Mixpanel. See the [privacy policy](https://www.diversion.dev/privacy-policy).

## Your recorded sessions

While the plugin is on, it uploads the transcript of each Claude Code or Codex session to Diversion and links it to your commits. The transcripts belong to your Diversion account, no matter which computer, Claude account, or ChatGPT account recorded them.

Anyone who can read the repo can read the full transcript of a session that is linked to one of its commits.

### Stop recording

The plugin is installed per computer. On each computer where you use it, run inside Claude Code:

```
/plugin disable diversion@diversion
```

To remove it completely, use `/plugin uninstall diversion@diversion`. Then restart Claude Code, so that sessions that are already open stop recording too. If you resume a session that was recorded before, its new commits can still link to the part that was already recorded. Start a new session to avoid that.

In Codex, run `codex plugin remove diversion@diversion`, delete `~/.codex/rules/diversion.rules`, then restart Codex. While that file exists, Codex still runs `dv` outside the sandbox.

### Delete recorded sessions

Open **Settings > AI** in the [Diversion web app](https://app.diversion.dev/settings/ai) and use **Delete Claude Code and Codex session transcripts**:

- Choose **All repositories**, or pick up to 10 specific repositories.
- The deletion removes the transcripts and the stored `/diversion:ask` questions. Until then, Diversion keeps them. It does not remove usage events, which can include the text of questions. Your commits stay, but no longer show a transcript. Your files do not change.
- It deletes the sessions of your Diversion account only. Other users' sessions do not change.
- Stop recording first. Otherwise the plugin records your next sessions again.

This page is available on Diversion cloud. On a self-hosted install, contact support.

## Support

For questions or issues with the plugin:

- **Chat with us** in the [Diversion app](https://app.diversion.dev) (desktop or web) -- look for the chat widget
- **Email** [support@diversion.dev](mailto:support@diversion.dev?subject=Claude%20Code%20Plugin%20Support)
- **Bug reports** -- open an issue on [GitHub](https://github.com/DiversionCompany/diversion-ai-plugins/issues)
- **Security problems** -- do not open a public issue. See the [security policy](https://github.com/DiversionCompany/diversion-ai-plugins/blob/master/plugins/diversion/SECURITY.md)
