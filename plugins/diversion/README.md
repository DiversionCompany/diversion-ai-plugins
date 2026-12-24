# Diversion plugin for Claude Code

It links your Claude Code conversations to the commits they produced -- so you can later query why any change was made, what was discussed, and how decisions were reached.

**Session recording is off until you turn it on.** Until then, the plugin uploads none of your conversations. See [Turn on session recording](#turn-on-session-recording).

Works in two flavors of repository:

- **Diversion workspaces** -- each `dv commit` that the agent runs links to the session.
- **Git repository continuously synced to Diversion** -- the agent's commits get a `Diversion-Checkpoint-Id` trailer (the plugin asks Claude to add it), and Diversion's git import links them to the session after the push.

For Codex, use the [Diversion plugin for Codex](https://github.com/DiversionCompany/diversion-ai-plugins/tree/master/plugins/diversion-codex).

## What you get

- **Checkpointed chat history, when recording is on.** File edits and shell commands record a checkpoint that covers the new part of the transcript.
- **Commits linked to their chat, when recording is on.** In Diversion repos, `dv commit` links the commit to the latest checkpoint of the session. In git repos continuously synced to Diversion, the commit message gets a `Diversion-Checkpoint-Id` trailer; the link appears once the commit is pushed and Diversion imports it.
- **`dv` as the default VCS in Diversion workspaces.** The plugin tells Claude to use `dv` (not `git`) for commit, branch, merge, etc.
- **Plain `git` in Git repositories continuously synced to Diversion.** You and the agent keep using `git`. When recording is on, the plugin asks Claude to add a trailer to its commits, and uploads the session transcript. See [What the plugin runs and sends](#what-the-plugin-runs-and-sends).
- **`/diversion:ask` slash command.** Ask questions about any commit, file, or feature -- the analyst blames the relevant files, picks the commits that matter, and reads each commit's linked chat transcript to answer. Works in both flavors: in Diversion workspaces it blames with `dv` and looks up `dv.commit.*` ids; in git repos synced to Diversion it blames with `git` and looks up commits by SHA.
- **`/diversion:checkpoint-status` slash command.** Print a one-line summary of the current session's checkpoint state.

Failure mode is fail-open: if anything goes wrong (no `dv` on PATH, repo not synced to Diversion, server unreachable) the tool call proceeds unchanged.

## Install

### Prerequisites

- [Install the latest version of Diversion](https://docs.diversion.dev/quickstart) so `dv` is on your `PATH`. See [what older CLI versions can send](#cli-privacy-and-other-usage-data).
- Launch `claude` from inside a `.diversion/` workspace (or a subdir of one).

### Install via the Claude Code marketplace

Run inside Claude Code:

```
/plugin marketplace add DiversionCompany/diversion-ai-plugins
/reload-plugins
/plugin install diversion@diversion
```

When Claude Code opens **Configure diversion**, you can turn on **Record sessions** to link your chats to commits. Leave it off or dismiss the dialog to skip uploads. Before enabling recording, see [what the plugin sends](#what-the-plugin-runs-and-sends).

After install, quit Claude Code (`/quit` or Ctrl-D) and relaunch from the repo you want to use it in:

```bash
cd path/to/your/diversion/repo
claude
```

### Turn on session recording

Recording is an option of the plugin, and it is off by default. When it is on, the plugin uploads the full transcript of your sessions, and anyone who can read the repo can read it. See [What the plugin runs and sends](#what-the-plugin-runs-and-sends) before you turn it on.

1. In Claude Code, run `/plugin configure diversion@diversion`.
2. Turn on **Record sessions**.
3. Restart Claude Code.

`/diversion:ask` works without recording: it reads the sessions that other people linked to their commits.

### Updating

```
/plugin marketplace update diversion
/plugin install diversion@diversion
```

Then relaunch `claude`.

## Permissions

The plugin does not change your Claude Code settings, your permission mode, or the sandbox.

- **`/diversion:ask` and `/diversion:checkpoint-status`** list the commands that they need in `allowed-tools`, at the top of the files in `commands/`. Claude Code runs those without asking until you send your next message. They are `dv annotate`, `blame`, `log`, `show`, `diff` and `status`, `dv branch` without arguments, and `dv claude-hook track-ask` and `fetch-trajectory`, which send a usage event without your question and download transcripts. `/diversion:ask` can also read the transcripts that it downloaded to your user cache folder.
- **Follow-up questions** without `/diversion:ask` follow your own Claude Code permissions, so Claude Code can ask before each kind of `dv` command.
- **Commits** follow your own Claude Code permissions. By default Claude Code asks before each one. See [Permissions for commits](https://docs.diversion.dev/advanced/coding-agent-plugins#permissions-for-commits) before you choose "don't ask again".
- **Rules from older versions:** versions before 0.9.9 had a setup command that added allow rules to your user settings, and an update does not remove them. They can let Claude commit, or run every `dv claude-hook` command, including the ones that upload your session, without asking. To review and remove them, run `/permissions` in Claude Code.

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

## What the plugin runs and sends

The plugin runs `dv`, the Diversion CLI, from its hooks. Without `dv` on your `PATH`, the hooks send nothing.

No hook runs before a tool call, so the hooks cannot approve, block, or change a command.

| Hook | What it does |
| - | - |
| SessionStart | In a Diversion workspace, tells the agent to use `dv`. Only when recording is on: in a git repo, sends the URL of the `origin` remote and the branch name to Diversion, to find out if the repo is synced to Diversion. Also asks Claude to run a status command before a commit, so that there is a checkpoint to link to, and to add a `Diversion-Checkpoint-Id` trailer to commits in a synced git repo. |
| PostToolUse, after file edits and shell commands | Does nothing when recording is off. When it is on: uploads the new part of the session transcript and records a checkpoint. After Bash commands only: sends the new commit SHA to Diversion after a `git commit` without the trailer, and when a history command such as `git log` or `dv show` prints a full commit id, reminds the agent about `/diversion:ask`. |
| SessionEnd | Deletes the transcripts that `/diversion:ask` downloaded to your computer, except when the session ends with `/clear`. |

When recording is on and Claude runs `dv commit`, `dv` itself links the commit to the last checkpoint of that session.

What `dv` sends for the plugin:

- **Session transcripts, only when you turned on recording:** your prompts, the files you attach, the agent's replies and thinking, and its tool calls with their output, which includes the contents of files that the agent read. They also hold context that the coding agent adds, such as its system prompt, the git status, the lists of skills and tools, the text of the skills that it uses, instructions from MCP servers, the output of your other hooks, and the ids of your Claude account and organization. The first upload holds the whole session so far, including work in other folders. Each checkpoint also has your latest prompt, the model name, and the paths of the edited files. The plugin sends these only from Diversion workspaces and from git repos linked to a Diversion repo, even if the sync is off.
  - `dv` removes your email address and the instruction files (`CLAUDE.md`, `AGENTS.md`, rules, and auto memory) that Claude Code adds to the transcript.
- **The `origin` URL and the branch name of a git repo:** when you use `/diversion:ask`, and at session start when recording is on, to find the Diversion repo that the git repo is synced to.
- **CLI usage events.** For each `dv` command that Claude Code or the plugin runs, including hooks in any folder, the CLI sends the command name and omits its arguments. Some commands, such as `dv worktree add`, send a second event with IDs, counts, and timings. When `/diversion:ask` finishes, another event identifies Claude Code, the kinds of commands it used, how many commits and transcripts it read, whether it succeeded, and the repo, workspace, and branch IDs. Diversion adds your account name and email, IP address, and system details such as the operating system.
- **CLI error reports.** The CLI sends errors to Diversion's Sentry account, including on self-hosted installs. Reports include your account ID, email, username, device ID, computer name, Diversion server name, time zone, and the error text, which can include a file path or URL. For commands that Claude Code or the plugin runs, the CLI omits recent log lines.

Login goes to `auth.diversion.dev`, and error reports go to Sentry. Everything else in this list goes to the Diversion API, `api.diversion.dev`. For `/diversion:ask`, `dv` downloads transcripts from Diversion's file storage. Diversion cloud passes usage events to its analytics providers, Segment and Mixpanel. See the [privacy policy](https://www.diversion.dev/privacy-policy).

### CLI privacy and other usage data

Diversion uses these CLI events and error reports to understand how people use the plugin and to diagnose problems. When Claude Code or the plugin runs the latest `dv`, these events and reports exclude prompts, `/diversion:ask` questions, commit messages, and file contents. The plugin uploads your prompts and questions as part of the transcript only if you [turn on recording](#turn-on-session-recording).

The Diversion server records separate usage events when you or a coding agent create a repo, branch, tag, or commit. These events can include repo, branch, and tag names. The background sync agent's Sentry reports can include recent sync log lines.

**Older CLI versions** can include full command lines in usage events and error reports. Older versions that support the recording hook can still upload transcripts when you enable recording. With recording off, the plugin skips that hook. An older CLI can still send the Git `origin` URL and branch name at session start and ask Claude to run a status command and add a commit trailer.

## Your recorded sessions

While recording is on, the plugin uploads the transcript of each Claude Code session to Diversion and links it to your commits. The transcripts belong to your Diversion account, no matter which computer or Claude account recorded them. For Codex sessions, see the [Codex plugin](https://github.com/DiversionCompany/diversion-ai-plugins/tree/master/plugins/diversion-codex#your-recorded-sessions).

Anyone who can read the repo can read the full transcript of a session that is linked to one of its commits.

### Stop recording

The option is set per computer. On each computer where you turned it on, run `/plugin configure diversion@diversion` in Claude Code and turn off **Record sessions**. To turn off the whole plugin, use `/plugin disable diversion@diversion`. To remove it, use `/plugin uninstall diversion@diversion`. Then restart Claude Code, so that sessions that are already open stop recording too. If you resume a session that was recorded before, its new commits can still link to the part that was already recorded. Start a new session to avoid that. In the same way, if you turn on recording and resume an older session, the upload includes the part from before you turned it on.

### Delete recorded sessions

Open **Settings > AI** in the [Diversion web app](https://app.diversion.dev/settings/ai) and use **Delete Claude Code and Codex session transcripts**:

- Choose **All repositories**, or pick up to 10 specific repositories.
- The deletion removes the transcripts, and the `/diversion:ask` questions that older versions stored separately. Until then, Diversion keeps them. It does not remove usage events. Events from older versions of `dv` can include the text of questions and commit messages. Your commits stay, but no longer show a transcript. Your files do not change.
- It deletes the sessions of your Diversion account only. Other users' sessions do not change.
- Stop recording first. Otherwise the plugin records your next sessions again.

This page is available on Diversion cloud. On a self-hosted install, contact support.

## Support

For questions or issues with the plugin:

- **Chat with us** in the [Diversion app](https://app.diversion.dev) (desktop or web) -- look for the chat widget
- **Email** [support@diversion.dev](mailto:support@diversion.dev?subject=Claude%20Code%20Plugin%20Support)
- **Bug reports** -- open an issue on [GitHub](https://github.com/DiversionCompany/diversion-ai-plugins/issues)
- **Security problems** -- do not open a public issue. See the [security policy](https://github.com/DiversionCompany/diversion-ai-plugins/blob/master/plugins/diversion/SECURITY.md)
