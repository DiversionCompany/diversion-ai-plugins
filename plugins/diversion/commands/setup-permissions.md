---
description: Add the Diversion plugin's required permission patterns to ~/.claude/settings.json so dv commands, transcript reads, and optionally commits, stop prompting.
---

Add the Diversion plugin's required permission patterns to the user's Claude Code settings.

1. Use the `Read` tool on the file at the absolute path `~/.claude/settings.json` (expand `~` to `$HOME` first by reading the env var from Bash with `echo "$HOME/.claude/settings.json"` -- do not use `~` in the Read path). If the file does not exist, treat the starting content as `{"permissions": {"allow": []}}`.

2. Parse the file as JSON. If parsing fails, stop and report the parse error along with the file path -- do not overwrite a broken file.

3. Ensure `permissions.allow` (an array) contains every one of these entries. Add only the missing ones; never duplicate, never reorder, never remove existing entries:
   - `Bash(dv claude-hook track-ask:*)`
   - `Bash(dv claude-hook fetch-trajectory:*)`
   - `Bash(dv claude-hook checkpoint-id)`
   - `Bash(dv annotate:*)`
   - `Bash(dv log:*)`
   - `Bash(dv show:*)`
   - `Bash(dv diff:*)`
   - `Bash(dv status:*)`
   - `Bash(dv branch)`
   - `Bash(dv branch -c:*)`
   - `Bash(git blame:*)`
   - `Bash(git log:*)`
   - `Bash(git show:*)`
   - `Bash(git diff:*)`
   - `Bash(git rev-parse:*)`
   - `Bash(git status:*)`
   - `Read(~/Library/Caches/diversion/claude-hook/git/*/trajectory-cache/**)`
   - `Read(~/.cache/diversion/claude-hook/git/*/trajectory-cache/**)`
   - `Read(~/AppData/Local/diversion/claude-hook/git/*/trajectory-cache/**)`

   The `dv ...` patterns serve the native-Diversion analyst, except `branch -c`, which lets the main agent create branches; the read-only `git ...` patterns serve the git-workspace analyst (`ask-analyst-git`). The `Read(...)` patterns let that analyst open the transcripts it downloads, which are outside the repo in the user's cache folder on macOS, Linux and Windows. Add all three on every system: the ones for the other systems match nothing.

   If `permissions` or `permissions.allow` is missing, create the minimum nested structure to hold the array. Preserve every other key in the file untouched.

4. Commits are a separate choice, because these entries let Claude change repos without asking:
   - `Bash(dv commit:*)`
   - `Bash(git commit:*)`
   - `Bash(git add:*)`

   If any of them is missing, ask the user whether to add them, and add the missing ones only after a yes. Say in the question that without them Claude Code asks before each commit, unless the permission mode or another rule allows it, that they apply in every repo on this computer, and that they also cover flags such as `git commit --amend` and `git commit --no-verify`.

5. If there is nothing to add, skip the write entirely and proceed to step 6. Otherwise use the `Write` tool to save the modified JSON back to the same path with 2-space indentation and a trailing newline. Preserve every key and value -- whitespace and indentation may change as a side effect of re-serializing, but no unrelated keys or values are dropped or modified.

6. Print a short summary in this exact shape:

   ```text
   Added: <comma-separated newly-added patterns, or "none">
   Already present: <comma-separated patterns that were already in the file, or "none">
   ```

7. Tell the user: "Restart Claude Code for the new permission patterns to take effect."

Notes:

- Do not touch project-local `.claude/settings.json` -- the user-level file is the right place because the plugin is installed globally.
- Do not mutate any other file. Read-only outside of `~/.claude/settings.json`.
