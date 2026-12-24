# Diversion plugin for Codex

It records your Codex conversations and links them to the commits they produced, so you can later ask why a change was made. It works in Diversion workspaces and in git repos continuously synced to Diversion.

For Claude Code, use the [Diversion plugin for Claude Code](https://github.com/DiversionCompany/diversion-ai-plugins/tree/master/plugins/diversion).

## Install

The hooks need a recent `dv`, so update Diversion to the latest version first. Then run:

```
codex plugin marketplace add DiversionCompany/diversion-ai-plugins
codex plugin add diversion@diversion
```

## Trust the hooks

Codex does not run plugin hooks until you trust them. Start `codex` in your repo, run `/hooks`, and trust the Diversion hooks. After a plugin update, Codex can ask you to trust them again.

## One-time: let `dv` run outside the sandbox

`dv` talks to the local Diversion agent over the network, and the Codex sandbox blocks the network. So in the sandbox every `dv` command fails, or Codex asks before it runs. To fix this, run this once and restart Codex:

```
$diversion:setup-permissions
```

It copies the plugin's rules file to `rules/diversion.rules` in your Codex home folder, which is `$CODEX_HOME` if you set it, otherwise `~/.codex`. The rules let Codex run `dv` commands outside the sandbox without asking, including commands that change a repo, such as `dv commit` and `dv merge`. Codex still asks before these commands: `dv repo -d`, `dv workspace delete`, `dv obliterate`, `dv prune`, and `dv api`. Other commands still run in the sandbox, without network access.

Once you trust the hooks, the plugin also writes this file at the start of a Codex session when it is missing or different, so it replaces your own edits to the file.

## Updating

Codex updates the plugin on its own when it starts. To update right away, run `codex plugin marketplace upgrade diversion` and restart Codex.

The rules file comes from `dv`, so a Diversion update can change it. When the plugin writes new rules, it asks you to restart Codex.

## Ask about a commit

Use the `$diversion:ask` skill. It answers from the code, the commit history, and the linked transcripts. The raw transcripts stay in a sub-agent, and only its summary comes back. If your Codex cannot start sub-agents, the main agent reads the raw transcripts itself. Examples:

```
$diversion:ask dv.commit.41508
$diversion:ask why did we change the retry logic in core/src/sync/engine.py
```

## Notes

- If a `dv` command fails with `timeout waiting for agent to become ready`, the sandbox blocked it. Run `$diversion:setup-permissions` and restart Codex, or approve the command.
- In a Diversion workspace that has no `.git` directory, trust the folder when Codex asks.

## What the plugin runs and sends

The plugin runs `dv`, the Diversion CLI, from its hooks. Without `dv` on your `PATH`, the hooks send nothing.

| Hook | What it does |
| - | - |
| SessionStart | Writes the rules file described above. In a Diversion workspace, tells the agent to use `dv`. In a git repo, sends the URL of the `origin` remote and the branch name to Diversion, to find out if the repo is synced to Diversion. |
| PreToolUse, before file edits and shell commands | Uploads the new part of the session transcript and records a checkpoint. When a command contains `dv commit` or `git commit`, adds the checkpoint and session ids to it. |
| PostToolUse, after shell commands | When a history command such as `git log` or `dv show` prints a full commit id, reminds the agent about `$diversion:ask`. |
| SessionEnd | Deletes the transcripts that `$diversion:ask` downloaded to your computer, except when the session ends with `/clear`. |

What `dv` sends for the plugin:

- **Session transcripts:** your prompts, the files you attach, the agent's replies and thinking, and its tool calls with their output, which includes the contents of files that the agent read. They also hold context that the coding agent adds, such as its system prompt, the git status, the lists of skills and tools, the text of the skills that it uses, instructions from MCP servers, the output of your other hooks, and the ids of your ChatGPT account and organization. The first upload holds the whole session so far, including work in other folders. Each checkpoint also has your latest prompt, the model name, and the paths of the edited files. The plugin sends these only from Diversion workspaces and from git repos linked to a Diversion repo, even if the sync is off.
- **CLI usage events.** For each `dv` command that Codex or the plugin runs, including hooks in any folder, the CLI sends the command name and omits its arguments. Some commands, such as `dv worktree add`, send a second event with IDs, counts, and timings. When `$diversion:ask` finishes, another event identifies Codex, the kinds of commands it used, how many commits and transcripts it read, whether it succeeded, and the repo, workspace, and branch IDs. Diversion adds your account name and email, IP address, and system details such as the operating system.
- **CLI error reports.** The CLI sends errors to Diversion's Sentry account, including on self-hosted installs. Reports include your account ID, email, username, device ID, computer name, Diversion server name, time zone, and the error text, which can include a file path or URL. For commands that Codex or the plugin runs, the CLI omits recent log lines.

Login goes to `auth.diversion.dev`, and error reports go to Sentry. Everything else in this list goes to the Diversion API, `api.diversion.dev`. For `$diversion:ask`, `dv` downloads transcripts from Diversion's file storage. Diversion cloud passes usage events to its analytics providers, Segment and Mixpanel. See the [privacy policy](https://www.diversion.dev/privacy-policy).

### CLI privacy and other usage data

Diversion uses these CLI events and error reports to understand how people use the plugin and to diagnose problems. When Codex or the plugin runs the latest `dv`, these events and reports exclude prompts, `$diversion:ask` questions, commit messages, and file contents. The plugin includes your prompts and questions in the recorded session. To stop these uploads, see [Stop recording](#stop-recording).

The Diversion server records separate usage events when you or a coding agent create a repo, branch, tag, or commit. These events can include repo, branch, and tag names. The background sync agent's Sentry reports can include recent sync log lines.

**Older CLI versions** can include full command lines in usage events and error reports.

## Your recorded sessions

While the plugin is on, it uploads the transcript of each Codex session to Diversion and links it to your commits. The transcripts belong to your Diversion account, no matter which computer or ChatGPT account recorded them.

Anyone who can read the repo can read the full transcript of a session that is linked to one of its commits.

### Stop recording

On each computer where you use the plugin, run `codex plugin remove diversion@diversion`, delete `rules/diversion.rules` in your Codex home folder (`$CODEX_HOME` if you set it, otherwise `~/.codex`), then restart Codex. While that file exists, Codex still runs `dv` outside the sandbox.

### Delete recorded sessions

Open **Settings > AI** in the [Diversion web app](https://app.diversion.dev/settings/ai) and use **Delete Claude Code and Codex session transcripts**:

- Choose **All repositories**, or pick up to 10 specific repositories.
- The deletion removes the transcripts, and the `$diversion:ask` questions that older versions stored separately. Until then, Diversion keeps them. It does not remove usage events. Events from older versions of `dv` can include the text of questions and commit messages. Your commits stay, but no longer show a transcript. Your files do not change.
- It deletes the sessions of your Diversion account only. Other users' sessions do not change.
- Stop recording first. Otherwise the plugin records your next sessions again.

This page is available on Diversion cloud. On a self-hosted install, contact support.

## Support

For questions or issues with the plugin:

- **Chat with us** in the [Diversion app](https://app.diversion.dev) (desktop or web) -- look for the chat widget
- **Email** [support@diversion.dev](mailto:support@diversion.dev?subject=Codex%20Plugin%20Support)
- **Bug reports** -- open an issue on [GitHub](https://github.com/DiversionCompany/diversion-ai-plugins/issues)
- **Security problems** -- do not open a public issue. See the [security policy](https://github.com/DiversionCompany/diversion-ai-plugins/blob/master/plugins/diversion/SECURITY.md)
