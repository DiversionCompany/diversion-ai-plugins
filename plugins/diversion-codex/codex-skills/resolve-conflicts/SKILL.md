---
name: resolve-conflicts
description: Resolve Diversion merge conflicts without the app. Use when `dv merge` or `dv update` reports conflicts or exits with code 102, when `dv merge -l` lists an open merge, or when the user names a merge ID (`dv.merge.`).
allowed-tools:
  - Bash(dv status:*)
  - Bash(dv merge -l)
  - Bash(dv merge-tool)
  - Bash(dv help:*)
---

# Resolve Diversion merge conflicts

`<dv>` below is the Diversion CLI: write `dv` in Claude Code's Bash, and plain `dv` everywhere else (in Codex, so its permission rules match the command; in PowerShell; in `cmd`).

A merge with conflicts stays open on the server until it is finalized or closed. Resolve it with `<dv> api`, which uses the CLI sign-in. **BASE** is the destination (your branch, or your workspace for `<dv> update`), **OTHER** is the incoming side.

## Before you start

- Run `<dv> help api`. If the command is unknown, give the user the merge link and suggest updating the CLI. If it does not list `--data-file`, you can only take sides: for a conflict that needs both sides, give the user the merge link instead.
- Write API paths without a leading `/` (`repos/...`): Git Bash on Windows rewrites arguments that start with `/`.
- Keep every file you download or write in a temporary folder outside the repository, such as one from `mktemp -d`, and delete it when you are done. A file written inside the workspace is synced and can be committed. On Windows, give your file edit tool the Windows form of that path (`cygpath -w <tmp>` in Git Bash).
- In Windows PowerShell, `>` re-encodes the bytes. Save a response with `cmd /c 'dv api "<path>" > "<file>"'` instead: keep the double quotes around the path, or `cmd` splits the command at each `&`.
- PowerShell before 7.3 strips the quotes from `-d` JSON, and `cmd` doesn't treat single quotes as quotes: there, take sides one conflict at a time, and leave out `-d` when you finalize (the server then uses a default message).
- Percent-encode every value you put in a URL, except letters, digits, `-._~` (and `/` inside a file path).

## 1. Try the automatic options first

- If `<dv> merge-tool` lists tools, run the same `<dv> merge` or `<dv> update` command again with `--conflict_resolution merge-tool`.
- Ask the user whether to try `--conflict_resolution ai` first: Diversion's AI resolves text conflicts and completes the merge only if it resolves all of them. If they don't want it, continue here.

## 2. Find the merge

Take the merge ID (`dv.merge.`) from the link that `<dv> merge` or `<dv> update` printed, or from `<dv> merge -l`, which lists your open merges as `base <- other`. Run `<dv> status` for the repo ID (`dv.repo.`).

```sh
<dv> api "repos/<repo>/merges/<merge>" > <tmp>/merge.json
```

Read it from that file; for a merge with many conflicts, read it in parts. The response has `ancestor_commit` and `conflicts`. Each conflict has a `conflict_id`, `is_resolved`, and the entries `base`, `other` and, when the server could prepare a merged draft, `result`. Each entry has `path`, `prev_path` (the path before a rename; missing, or the same as `path`, when the file was not renamed), `type` (1 unchanged, 2 added, 3 modified, 4 deleted), `file_mode`, `size`, `storage_backend` and `storage_uri`. Work on the conflicts with `is_resolved: false`.

## 3. Decide how to resolve each conflict

| Situation | Action |
|---|---|
| Both sides changed the same lines | Read the ancestor to see what each side meant, then combine them. If the intent is unclear, stop and ask the user. |
| One side deleted the file, the other changed it | Ask the user: the delete may be intended. |
| The sides have different paths (a rename) | Ask the user which path to keep. |
| Both sides have the same `path` but different `prev_path` values | They may be two unrelated files renamed to the same path. Don't combine them: ask the user which file to keep. |
| Binary file, or a file over 5 MB | Don't download it. Ask the user which side to keep, or give them the merge link. |
| Generated code or a lock file | Take one side. After finalizing, regenerate the file. For a branch merge, commit only the regenerated files, and only if `<dv> status` shows the workspace on the destination branch and at the merge commit; otherwise tell the user the file needs regenerating. For `<dv> update`, leave them uncommitted with the user's other changes. |
| Unity YAML: `.unity`, `.prefab`, `.asset`, `.mat`, `.meta`, `.controller`, `.lighting`, `.terrainlayer` | Don't combine by hand. If `<dv> merge-tool` lists a tool for these files (for example UnityYAMLMerge), resolve the merge with it; otherwise ask the user which side to keep. For a `.meta` file, the side to keep is usually the one whose GUID other assets reference. |
| Both sides added the same path | Read both, then combine them or take one. |

A wrong merge is worse than a slow one. Before you guess, look at what each side changed and why, for example with `<dv> log` and `<dv> annotate <file>`. If it is still unclear, show the user what each side changed and ask how to proceed.

## 4. Read the files of a conflict

Decide each conflict from the merge response with step 3 first, and download only the files you will combine. If you can't tell whether a file is binary, ask the user rather than download it. For a file you will combine, download its entries (`result`, `base`, `other`) from their storage locations:

```sh
<dv> api "repos/<repo>/blobs/download?storage_backend=<storage_backend>&storage_uri=<storage_uri>&force_blob_embedding=true" > <tmp>/result
```

- `result` is the server's merged draft, with `<<<<<<<`, `=======` and `>>>>>>>` around the lines that both sides changed. Start from it when it exists.
- An entry with type 4 was deleted and has no content.
- Check each download's size (`wc -c < <file> | tr -d ' '`) against the entry's `size`. If the file is a `"status":"fetching"` response, wait `retry_after_seconds` and download again. If the size still differs, give the user the merge link.

To see what each side changed, read the ancestor at the `prev_path` of a side whose `prev_path` is set and differs from its `path`, otherwise at `base.path`:

```sh
<dv> api "repos/<repo>/blobs/<ancestor_commit>/<path>?force_blob_embedding=true" > <tmp>/ancestor
```

HTTP 404 means the file did not exist there: both sides added it. Download it the same way; it has no `size` to check. There is no ancestor when `ancestor_commit` is `no-parent`.

## 5. Resolve each conflict

Take one side when it fully replaces the other:

```sh
<dv> api -X POST "repos/<repo>/merges/<merge>/conflicts/<conflict>/accept?index_id=OTHER"
```

Use `index_id=BASE` to keep the destination's version. To take the same side for many conflicts, send their IDs in one call (up to 10,000); if that call fails (older servers don't have it), take each side with the call above:

```sh
<dv> api -X POST "repos/<repo>/merges/<merge>/conflicts/accept" -d '{"conflict_ids":["<conflict>","<conflict>"],"side":"OTHER"}'
```

To combine both sides, edit with your file edit tool, so the file keeps its line endings and encoding:

1. If the conflict has a `result`, copy `<tmp>/result` to `<tmp>/merged` and edit only the lines between conflict markers. Remove every marker.
2. If it has no `result`, copy `<tmp>/base` to `<tmp>/merged` and apply every change that `<tmp>/other` made relative to `<tmp>/ancestor`, not only the overlapping ones. Without an ancestor, compare the two sides line by line, and ask the user when it is unclear which side a line comes from.
3. Compare `<tmp>/merged` with `<tmp>/base` and `<tmp>/other` to check that only the intended lines changed.
4. Upload it with its size in bytes, its SHA-1, and `mode`: use `result.file_mode` when it is set. Otherwise, use the mode that `base` and `other` share; if they differ, ask the user which to keep (one side may have made the file executable). For a rename, add `&path=<path to keep>`.

```sh
<dv> api -X POST "repos/<repo>/merges/<merge>/conflicts/<conflict>?size=<bytes>&sha1=<sha1>&mode=<mode>" --data-file <tmp>/merged
```

Get the SHA-1 with `shasum -a 1` or `sha1sum`. In PowerShell, use `(Get-Item <file>).Length` and `(Get-FileHash -Algorithm SHA1 <file>).Hash.ToLower()`.

## 6. Check and finalize

Before you finalize, check the merged files where you can: no conflict markers are left, and the files parse, build or pass their tests.

```sh
<dv> api -X POST "repos/<repo>/merges/<merge>" -d '{"commit_message":"Merge <other> into <base>"}'
```

- For a branch merge, the response holds the new commit ID, or is empty when the merge changed nothing. Then run `<dv> status`: if the workspace is on the destination branch but not at the new commit, run `<dv> update`; otherwise leave the workspace alone.
- For `<dv> update`, the response is empty. The merged files arrive in the workspace as uncommitted changes, together with the user's other changes.

To abandon the merge, ask the user first, then run `<dv> api -X POST "repos/<repo>/merges/<merge>/close"`.

## Errors

- **HTTP 404 for a conflict, or on finalize HTTP 409 or HTTP 400 "Cannot finalize merge with unresolved conflicts"**: a new commit changed a file and the merge was computed again, which can give a conflict a new ID or reopen it. Don't reuse what you made: read the merge again, download the files of each unresolved conflict again, and resolve them from those. If none is left unresolved, show the user the error and the merge link.
- **HTTP 405, "This merge is obsolete and can't be used. Please create a new one."**: run `<dv> merge` or `<dv> update` again.
- **Any other error**: show it to the user. Retry once on HTTP 503, and on HTTP 409 when you read the merge (it changed while it was computed again).
