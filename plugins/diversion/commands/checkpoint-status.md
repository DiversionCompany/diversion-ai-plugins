---
description: Show the Diversion plugin checkpoint state for the current session.
allowed-tools:
  - Bash(dv status:*)
---

Print a summary of the Diversion plugin state.

1. Read `${CLAUDE_PROJECT_DIR}/.diversion/diversion-claude/state-<session_id>.json` for the current session. If missing, report that this command found no checkpoint state, and give the possible reasons without choosing one: recording is off (to turn it on, run `/plugin configure diversion@diversion`, turn on "Record sessions", and restart Claude Code), the session has no file edit or shell command yet, or this is a git repo, whose state this command does not read.
2. Resolve the Diversion CLI path (`which dv`) and run `dv status -nowait` once; report whether it exited 0 so the user can tell if the CLI prerequisite is met in this cwd.
3. Print a one-line summary: `agent_session_id`, `transcript_lines`, `last_checkpoint_id`, `last_transcript_bytes`, `updated_at`.

Do not mutate any files. If the state file exists but is unreadable, report the path and the parse error.
