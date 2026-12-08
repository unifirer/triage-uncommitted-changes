# Step 4 commands: evidence and tests for unknown hunks

Ask the user first, as SKILL.md says. The placeholders, including `<pf>`, are defined there. In PowerShell, write `@pf`, `@af`, `$repo` and `$worktree` where a command shows `<pf>`, `<af>`, `<repo>` or `<worktree>`. SKILL.md shows how to define them.

## Gather evidence

If the user can't say, gather evidence, most reliable first:

- Beads tasks from around the time of the change, if the repo uses Beads.
- Agent session logs or chat transcripts from that period, if an agent edited the tree. They often record intent.
- Editor local history: VS Code's Timeline view, or JetBrains' Local History.
- Shell history from around the change. In PowerShell, `Get-History` covers only the current session, so read the file at the path returned by `(Get-PSReadLineOption).HistorySavePath`. Bash writes `~/.bash_history` only when the shell exits, so commands from a shell that's still open may be missing.
- `git log --all -S "<text>" --oneline`, to see whether the same change already exists in a commit on another branch.
- Repowise, if the repo is indexed. Ask its `get_why` tool (it may be listed as `repowise__get_why`) about the file or function around the hunk, and use a risk tool as well if your tool list has one, because the set of tools varies by version. They explain the committed code around the hunk, not the uncommitted change itself.
- File modification times, as a rough window. Checkouts, rebases, and stash pops rewrite them, so treat them as weak evidence.

## Test what the hunk does

Isolate the hunk the way `references/patch-editing.md` does: write a fresh `git diff <pf> --output=... -- <path>` and keep the header lines plus only the `@@` block under test, with its `+` number fixed as that file explains. Patches saved before the known commits no longer match the index, so always regenerate. Then test it in a scratch worktree at the current HEAD, created as in `references/committing-groups.md` but without applying anything:

1. Run the tests in the worktree for a baseline. Copy in any untracked or ignored files the tests need first. Delete any bytecode cache (`__pycache__` and similar) before this run and again before the patched run in step 2, or a stale cache can make the patched run report the baseline behavior. See `references/committing-groups.md`.
2. Apply the hunk with `git -C "<worktree>" apply <af> --recount "<absolute path to the patch>"` and run the tests again.
3. Revert the hunk with `git -C "<worktree>" apply <af> --recount -R "<absolute path to the patch>"` to return to baseline. Reverting leaves the copied-in files in place.

`--recount` belongs on both commands. Trimming a patch to one hunk, or splitting one hunk, leaves its `@@` counts describing the original diff. Without `--recount`, git applies only as many lines as the header claims, silently drops the rest of the hunk, and still exits 0, so the test measures something that was never in the tree: a dropped body line reads as a syntax error, and a dropped assertion reads as a passing test. It changes nothing on a patch whose counts are already right.

Don't run `git clean` in the scratch worktree. It deletes untracked and ignored files, including the ones you copied in. If you commit something during this step, move the worktree to the new HEAD before rerunning the baseline: `git -C "<worktree>" checkout --detach <commit>`, where `<commit>` is the output of `git rev-parse HEAD` in the main repo.

The baseline is the same for every unknown hunk, so run it once and reuse it, and run it again after any commit made in this step. If several unknown hunks belong together, test them as one patch.

A result that changes, or a behavior change you can name, shows what the hunk does. Remove the worktree with `--force` when you're done, as in `references/committing-groups.md`. A test shows what a hunk does, not why it was made, so SKILL.md's decision step still needs evidence of intent.

## Save a recovery copy, and discard on request

SKILL.md's decision step uses two folders: `.git/triage/unverified/` for a hunk that stays in the tree, and `.git/triage/discarded/` for one the user told you to discard. Both hold a patch, and an untracked file also gets an exact copy, and the commands below write them. Run them from the repo root once the known groups are committed, so a file holds only its unknown hunks and any noise. Give each recovery copy its own short name, written `<slug>` here. `<file>` is an untracked file's path from the repo root, and `<path>` a tracked file's. Write each patch with `--output`, not `>`, for the reason `references/patch-editing.md` gives. Each save block ends in a verdict, `SAVED` or `NOT SAVED`. Go by it, and don't go on after `NOT SAVED`.

**A hunk of a tracked file.** Write the file's live diff. If the file also holds noise or other unknown hunks that don't belong in this patch, trim it to the one hunk as `references/patch-editing.md` explains, with the `+` start number fixed.

bash:

```
t="$(git rev-parse --absolute-git-dir)/triage"; mkdir -p "$t/unverified" "$t/discarded"; p="$t/unverified/<slug>.patch"
git diff <pf> --output="$p" -- "<path>"
[ -s "$p" ] && git apply <af> -R --recount --check "$p" && echo "SAVED: $p" || echo "NOT SAVED: $p"
```

PowerShell:

```
New-Item -ItemType Directory -Force -Path "$triage/unverified", "$triage/discarded" | Out-Null
$p = "$triage/unverified/<slug>.patch"
git diff @pf "--output=$p" -- "<path>"
git apply @af -R --recount --check $p; $c = $LASTEXITCODE
if ($c -eq 0 -and (Test-Path -LiteralPath $p) -and (Get-Item -LiteralPath $p).Length -gt 0) { "SAVED: $p" } else { "NOT SAVED: $p" }
```

The reverse `--check` proves the patch is the exact inverse of what is in the tree now, so it is a true copy of the hunk.

**An untracked file.** No diff covers it, so build a new-file patch against the null device, and name the device the way the shell's git reads it: `/dev/null` in bash (Git Bash translates it) and `NUL` in PowerShell. PowerShell hands `git.exe` the text `/dev/null` as an ordinary path, so git appends the file name to it, fails with `Could not access '/dev/null/<file>'`, and leaves the patch path empty, so the block's size check ends it in `NOT SAVED`. `git diff --no-index` exits 1 when the files differ, which here means the patch was written, but it also exits 1 when it errors, such as on a path it can't read, so 0 and 1 together can't tell a written patch from a failed command. The blocks therefore delete any stale patch at that path first, then require the new patch to be non-empty and to reverse-check. A regular file also gets an exact copy, `<slug>.file`, beside the patch, and the block compares the copy's raw hash with the file's (`--no-filters`) before it prints `SAVED`. The reason is below the blocks.

bash:

```
t="$(git rev-parse --absolute-git-dir)/triage"; mkdir -p "$t/unverified" "$t/discarded"; p="$t/unverified/<slug>.patch"; c="$t/unverified/<slug>.file"
rm -f -- "$p"; git diff <pf> --no-index --output="$p" -- /dev/null "<file>"; rc=$?
k=0; if [ ! -L "<file>" ]; then cp -p -- "<file>" "$c"; w=$(git hash-object --no-filters -- "<file>"); [ -n "$w" ] && [ "$w" = "$(git hash-object --no-filters -- "$c")" ] || k=1; fi
[ "$rc" -le 1 ] && [ -s "$p" ] && [ "$k" = 0 ] && git apply <af> -R --recount --check "$p" && echo "SAVED: $p" || echo "NOT SAVED: $p"
```

PowerShell:

```
New-Item -ItemType Directory -Force -Path "$triage/unverified", "$triage/discarded" | Out-Null
$p = "$triage/unverified/<slug>.patch"; $c = "$triage/unverified/<slug>.file"; $f = "$repo/<file>"
Remove-Item -LiteralPath $p -ErrorAction SilentlyContinue; git diff @pf --no-index "--output=$p" -- NUL "<file>"; $rc = $LASTEXITCODE
git apply @af -R --recount --check $p; $a = $LASTEXITCODE
$k = $true
if (-not ([IO.File]::GetAttributes($f) -band [IO.FileAttributes]::ReparsePoint)) {
  Copy-Item -LiteralPath $f -Destination $c -Force
  $w = git hash-object --no-filters -- "<file>"
  $k = [bool]($w -and $w -eq (git hash-object --no-filters -- $c))
}
if ($rc -le 1 -and $a -eq 0 -and $k -and (Test-Path -LiteralPath $p) -and (Get-Item -LiteralPath $p).Length -gt 0) { "SAVED: $p" } else { "NOT SAVED: $p" }
```

The patch holds the whole file, including binary content, its executable bit, and a symlink's target in an environment that has true symlinks, and `git apply <af> <patch>` recreates the file, refusing if one is already there. It does not hold the raw bytes. It holds what git would store, which is the content after `core.autocrlf` and `.gitattributes` conversion, and `git apply` converts again when it creates the file. In testing, a file restored from its patch alone came back with different bytes for an LF file under `core.autocrlf=true`, a CRLF file under `core.autocrlf=input`, a mixed file under either setting, and an LF file under a `text eol=crlf` rule. Nothing warned, because git compares converted content. The exact copy closes that gap. A symlink gets no copy, because its patch holds the link target exactly. If the block prints `NOT SAVED`, git or the copy couldn't read the file, so don't discard it. Report it to the user instead. Test the result before discarding. On Windows Git Bash reports an ordinary file where a symlink was expected, and the bash block then treats that file as a regular file, so a patch that the prose calls a symlink patch can still discard the file behind a regular-file copy. Check the saved patch header and the file type after saving, and stop if they disagree.

On Windows, `git init` sets `core.symlinks=false` when the account can't create symlinks, and `git apply` then recreates a restored symlink as a regular file holding the target path. The restore block still prints `RESTORED`, because the content is right and only the type changed. Check the type after restoring (`(Get-Item -LiteralPath "<file>").LinkType` in PowerShell, `[ -L "<file>" ]` in bash) and rebuild the link with `New-Item -ItemType SymbolicLink` if it matters.

**Discarding.** Only on the user's explicit instruction, and only after the same commands have written the patch, and for a regular file the copy, into `.git/triage/discarded/` and printed `SAVED`. Then reverse the patch.

**A tracked hunk, or an untracked symlink.** Each ends in a verdict, `DISCARDED` or `NOT DISCARDED`:

bash:

```
t="$(git rev-parse --absolute-git-dir)/triage"; p="$t/discarded/<slug>.patch"
git apply <af> -R --recount --check "$p" && git apply <af> -R --recount "$p" && echo "DISCARDED: <path>" || echo "NOT DISCARDED: <path>"
```

PowerShell:

```
$p = "$triage/discarded/<slug>.patch"
git apply @af -R --recount --check $p; if ($LASTEXITCODE -eq 0) { git apply @af -R --recount $p }
if ($LASTEXITCODE -eq 0) { "DISCARDED: <path>" } else { "NOT DISCARDED: <path>" }
```

A failed `--check` leaves `$LASTEXITCODE` set and the second `git apply` never runs, so `NOT DISCARDED` is the verdict. Nothing is reverted when the check fails.

**An untracked regular file.** The patch check compares converted content, so it passes for a file whose only change since the save is its line endings. These blocks compare the file with its copy by raw hash first, and reverse the patch only if the two match. Each ends in a verdict, `DISCARDED` or `NOT DISCARDED`:

bash:

```
t="$(git rev-parse --absolute-git-dir)/triage"; p="$t/discarded/<slug>.patch"; c="$t/discarded/<slug>.file"
if { [ -f "$c" ] && [ "$(git hash-object --no-filters -- "<file>")" = "$(git hash-object --no-filters -- "$c")" ]; }; then
  git apply <af> -R --recount --check "$p" && git apply <af> -R --recount "$p" && echo "DISCARDED: <file>" || echo "NOT DISCARDED: <file>"
else echo "NOT DISCARDED: <file> no longer matches its saved copy, or the copy is missing"; fi
```

PowerShell:

```
$p = "$triage/discarded/<slug>.patch"; $c = "$triage/discarded/<slug>.file"
$w = git hash-object --no-filters -- "<file>"
if ((Test-Path -LiteralPath $c) -and $w -and $w -eq (git hash-object --no-filters -- $c)) {
  git apply @af -R --recount --check $p; if ($LASTEXITCODE -eq 0) { git apply @af -R --recount $p }
  if ($LASTEXITCODE -eq 0) { "DISCARDED: <file>" } else { "NOT DISCARDED: <file>" }
} else { "NOT DISCARDED: <file> no longer matches its saved copy, or the copy is missing" }
```

Reversing a new-file patch deletes the file and any folder that deletion leaves empty. Git refuses at the `--check` if the content changed since the patch was saved, and the raw comparison covers what that check can't see, so a discard can't take a newer edit with it. That is why an untracked file is never removed with `rm` or `Remove-Item`: those delete whatever is there, with no check.

**Undoing a discard.** The patch and the copy stay where they are until the user says otherwise. Each undo ends in a verdict, `RESTORED` or `NOT RESTORED`.

**A tracked hunk, or an untracked symlink:**

bash:

```
t="$(git rev-parse --absolute-git-dir)/triage"; p="$t/discarded/<slug>.patch"
git apply <af> --recount "$p" && echo "RESTORED: <path>" || echo "NOT RESTORED: <path>"
```

PowerShell:

```
$p = "$triage/discarded/<slug>.patch"
git apply @af --recount $p; if ($LASTEXITCODE -eq 0) { "RESTORED: <path>" } else { "NOT RESTORED: <path>" }
```

**An untracked regular file.** Run the block below. It recreates the file with `git apply`, which also rebuilds the folders and the executable bit, then puts the exact bytes back from the copy and compares the raw hashes. To bring back a lost file from `unverified/`, run the same block with that folder.

bash:

```
t="$(git rev-parse --absolute-git-dir)/triage"; p="$t/discarded/<slug>.patch"; c="$t/discarded/<slug>.file"
git apply <af> --recount "$p" && { [ ! -f "$c" ] || { cp -- "$c" "<file>" && [ "$(git hash-object --no-filters -- "<file>")" = "$(git hash-object --no-filters -- "$c")" ]; }; } && echo "RESTORED: <file>" || echo "NOT RESTORED: <file>"
```

PowerShell:

```
$p = "$triage/discarded/<slug>.patch"; $c = "$triage/discarded/<slug>.file"
git apply @af --recount $p; $ok = ($LASTEXITCODE -eq 0)
if ($ok -and (Test-Path -LiteralPath $c)) {
  Copy-Item -LiteralPath $c -Destination "$repo/<file>" -Force
  $w = git hash-object --no-filters -- "<file>"
  $ok = [bool]($w -and $w -eq (git hash-object --no-filters -- $c))
}
if ($ok) { "RESTORED: <file>" } else { "NOT RESTORED: <file>" }
```

On `NOT RESTORED`, read git's message first. If `git apply` refused because a file is already there, leave that file alone and ask the user, because it may be newer work. If git printed nothing, the file is back but its bytes may differ, so don't run the block again. Copy `<slug>.file` over the file by hand (`cp` in bash, `Copy-Item` in PowerShell), compare the two raw hashes yourself, and tell the user if they still differ.
