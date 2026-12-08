# Step 3 commands: commit the known groups

The placeholders, including `<pf>`, are defined in SKILL.md. In PowerShell, write `@pf`, `@af`, `$repo` and `$worktree` where a command shows `<pf>`, `<af>`, `<repo>` or `<worktree>`. SKILL.md shows how to define them. When a group needs only some hunks of a file, `references/patch-editing.md` covers building its patch.

## Freshness check

Before the first commit of the job, check that nothing changed the tree after the inventory. Status alone can't see a second edit to a file that was already modified or already untracked, because that file's status line stays the same, so compare the diffs and the untracked-file hashes as well. Skip this check when resuming an earlier session, because the tree has legitimately changed since the inventory. A job is a resumed one if any group in `.git/triage/plan.md` already has a commit hash, or if `git log` shows commits after the plan's start hash. The hash check in step 5 below lists those commits. It catches a group that was committed but never recorded, which would otherwise look like a new job: this check would report STOP, and its start-over steps would move the plan aside.

Run the whole check as one block that ends in an explicit verdict, and act on the verdict. Don't judge it by eye, and don't rely on an exit status in PowerShell: `Compare-Object` returns difference objects and sets no exit status, so `$LASTEXITCODE` after it is stale and still holds the status of the last native command. The block reads each native command's status right after the command, and the comparisons fail closed: a missing patch or baseline file counts as a change, and in both shells so does a git command that failed or a hash list that doesn't cover every untracked file. Two empty lists would otherwise compare equal and report FRESH. The PowerShell block hashes through `Get-PathHashes` (SKILL.md) instead of piping paths to git, because Windows PowerShell 5.1 can put a BOM in front of the first piped path, which makes every file hash as `unreadable`, and an edited file would then still report FRESH (see "Record the state" in `references/inventory-and-plan.md`).

bash:

```
t="$(git rev-parse --absolute-git-dir)/triage"; stale=0
git -c core.quotepath=true status --short -uall | diff - "$t/status-before.txt" || stale=1
git -c core.quotepath=true ls-files -o --exclude-standard > "$t/now-all.txt" || stale=1
awk '!/\/$|^".*\/"$/' "$t/now-all.txt" > "$t/now-paths.txt"
git hash-object --no-filters --stdin-paths < "$t/now-paths.txt" > "$t/now-hashes.txt" ||
  while IFS= read -r p; do printf '%s\n' "$p" | git hash-object --no-filters --stdin-paths || echo unreadable; done < "$t/now-paths.txt" > "$t/now-hashes.txt"
[ "$(wc -l < "$t/now-hashes.txt")" -eq "$(wc -l < "$t/now-paths.txt")" ] || stale=1
awk 'NR==FNR { h[NR] = $0; next } { print h[FNR] "  " $0 }' "$t/now-hashes.txt" "$t/now-paths.txt" > "$t/now-untracked.txt"
diff "$t/now-untracked.txt" "$t/untracked-before.txt" || stale=1
git diff <pf> --output="$t/now-unstaged.patch" || stale=1
git diff <pf> --cached --output="$t/now-staged.patch" || stale=1
git diff --no-index --quiet "$t/original-unstaged.patch" "$t/now-unstaged.patch" || stale=1
git diff --no-index --quiet "$t/original-staged.patch" "$t/now-staged.patch" || stale=1
if [ "$stale" = 0 ]; then echo "FRESH: tree unchanged since the inventory"; else echo "STOP: tree changed after the inventory"; fi
```

PowerShell:

```
$problems = @(); $d1 = @(); $d2 = @()
$status = @(git -c core.quotepath=true status --short -uall); if ($LASTEXITCODE -ne 0) { $problems += 'git status failed' }
$all = @(git -c core.quotepath=true ls-files -o --exclude-standard); if ($LASTEXITCODE -ne 0) { $problems += 'git ls-files failed' }
$paths = @($all | Where-Object { $_ -notmatch '/$|^".*/"$' })
$hashes = @(Get-PathHashes $repo $paths)
if ($hashes.Count -ne $paths.Count) { $problems += 'could not hash every untracked file' }
$now = @(for ($i = 0; $i -lt $hashes.Count; $i++) { "$($hashes[$i])  $($paths[$i])" })
try { $d1 = @(Compare-Object -CaseSensitive $status @(Get-Lines "$triage/status-before.txt")) } catch { $problems += "status-before.txt: $_" }
try { $d2 = @(Compare-Object -CaseSensitive $now @(Get-Lines "$triage/untracked-before.txt")) } catch { $problems += "untracked-before.txt: $_" }
git diff @pf "--output=$triage/now-unstaged.patch"; if ($LASTEXITCODE -ne 0) { $problems += 'git diff failed' }
git diff @pf --cached "--output=$triage/now-staged.patch"; if ($LASTEXITCODE -ne 0) { $problems += 'git diff --cached failed' }
git diff --no-index --quiet "$triage/original-unstaged.patch" "$triage/now-unstaged.patch"
$u = $LASTEXITCODE
git diff --no-index --quiet "$triage/original-staged.patch" "$triage/now-staged.patch"
$s = $LASTEXITCODE
if ($problems.Count -gt 0 -or $d1.Count -gt 0 -or $d2.Count -gt 0 -or $u -ne 0 -or $s -ne 0) {
  foreach ($p in $problems) { "problem: $p" }
  foreach ($d in $d1) { "status $($d.SideIndicator) $($d.InputObject)" }
  foreach ($d in $d2) { "untracked $($d.SideIndicator) $($d.InputObject)" }
  if ($u -ne 0) { "the unstaged diff no longer matches original-unstaged.patch" }
  if ($s -ne 0) { "the staged diff no longer matches original-staged.patch" }
  "STOP: tree changed after the inventory"
} else { "FRESH: tree unchanged since the inventory" }
```

The check covers tracked changes, staged and unstaged, and the untracked files that aren't ignored, which are the files a commit could pick up. It doesn't watch ignored files. `untracked-before.txt` is written with `--exclude-standard`, while the backup's content check hashes ignored files too, so an `.env` edited after the backup can differ from its backup copy and the check still prints FRESH. No group stages an ignored file, so this can't put the wrong hunk in a commit. Tell the user that the backup holds ignored files as they were when it was made.

When the status or hash comparison differs, its output lines name the files that changed: `status <= <line>` is a line the current tree has and the baseline didn't, `status => <line>` is a baseline line that is gone, and `untracked` lines carry the same two indicators with the file's hash and path. When only a patch comparison differs, the block says which pair, and `git diff --no-index "$t/original-unstaged.patch" "$t/now-unstaged.patch"` (or the `-staged` pair) shows what moved.

**If it reports STOP,** something wrote to the tree after the inventory, and committing from the stale plan could commit the wrong hunks. Nothing is committed yet, so nothing is lost. (If a group in `plan.md` already has a commit hash, or the hash check lists commits since the plan's start, this is a resumed job and the check shouldn't have run. Don't move anything. Go back to "Resuming an earlier session" in `references/inventory-and-plan.md`.) Move the old working folder aside, so the next Step 1 doesn't find a `plan.md` and treat the job as one to resume:

bash: `t="$(git rev-parse --absolute-git-dir)/triage"; mv "$t" "$t-stale-$(date +%Y%m%d-%H%M)"`
PowerShell: `Move-Item $triage "$triage-stale-$(Get-Date -Format 'yyyyMMdd-HHmm')"`

Then go back to Step 1 with a new backup, read the changed files again, and write a new plan. Tell the user what changed, and ask for approval again on any group the change touches.

**Once the check passes,** unstage anything pre-staged that doesn't belong to the plan's first group, with `git restore --staged -- <paths>`. Three cases need more than the plain command:

- A staged rename (`R  old -> new` in status) is two paths. Unstage both, because unstaging only `new` leaves the deletion of `old` staged and `new` untracked.
- A file that was staged and then edited again (`MM`) merges both sets of changes into one unstaged diff once it is unstaged, so its hunks and line numbers no longer match the ones in the plan. Read its diff again before building any patch for it.
- A staged mode change (`mode change 100644 => 100755` in `git diff --cached --summary`) can be lost by unstaging it. With `core.filemode=false`, the default on Windows, git ignores the file's mode on disk, so once the change is out of the index nothing in `git status` or `git diff` shows it, and `git add` exits 0 and stages nothing. Only `original-staged.patch` still records it. Stage it again as the table below says.

`original-staged.patch` keeps a copy, and each change gets staged again when its group's turn comes. Unstaging changes what a later `git add` stages: `git add -- <path>` stages the working file whole, so if that file was edited after its hunks were classified (a hand-edited patch that was applied to the index only, or any other edit), staging it whole would commit that edit too. Before staging any file whole, confirm its working content still matches the diff you classified: run a fresh `git diff -- <path>` (and `git diff --cached -- <path>` for a partially staged file) and read it, rather than trusting the plan's hunk list. If the content differs from what you classified, re-classify the difference before staging.

## For each group

Commit in dependency order, so each commit builds on the one before it. Repeat these steps for each group.

### 1. Check the index

It should hold only this group. Run `git diff --cached --stat`. If it shows anything unrelated, unstage that first with `git restore --staged -- <file>`.

### 2. Stage the group

How a group gets staged depends on what it holds:

| What the group holds | How to stage it |
| --- | --- |
| Some hunks of a text file, split by reason | A patch file, built and checked as in `references/patch-editing.md`, which ends with the staging commands |
| Whole files: modified, deleted, binary, a rename pair, or a submodule pointer | `git add -- <paths>`. A deleted path stages its deletion. None of these has hunks to split. **Mode trap:** with `core.filemode=true` (the default on Linux/macOS), `git add` also stages any on-disk mode change on those files, even one Step 2 labeled Noise (for example a file mounted `0777` from Windows, or an editor chmod). The scratch-worktree check cannot catch it, because the patch is built from the index that already carries the mode. Before committing, `git diff --cached --summary` must show no `mode change` line unless the plan's mode group owns it; if it does, unstage the file, reset its index mode to HEAD's (`git update-index --cacheinfo` with HEAD's mode and blob, as in the mode-only row), then re-stage only the content by patch, or fix the on-disk mode and re-add. |
| A mode change only (`old mode` and `new mode` lines, no hunks) | Set the mode on the blob already in the index: `b=$(git rev-parse --verify ":<path>")` then `git update-index --cacheinfo "100755,$b,<path>"`, or `100644` for `-x`. PowerShell spells these `$b = git rev-parse --verify ":$p"` and `git update-index --cacheinfo "100755,$b,$p"`. Don't use `git add`: with `core.filemode=false` it ignores the mode on disk, exits 0, and stages nothing. Don't use `git update-index --chmod` either: it also copies the file's current content into the index, so any unrelated hunks in that file would be staged with the mode. `--cacheinfo` changes the mode and nothing else, under either setting. A header-only patch from `original-staged.patch` works too, as `references/patch-editing.md` describes. Check with `git diff --cached --summary`, which must show the `mode change` line. |
| Untracked files | `git add -- <file>` after the check below. A file that must be executable is staged with `git add --chmod=+x -- <file>` instead (see below). |

Before staging an untracked file, check it for secrets (`.env`, keys, credentials), caches, and generated output. Report those, and don't add them to `.gitignore` without asking. Once a file is confirmed to belong to a group, stage it.

**A new file that must be executable.** With `core.filemode=false`, the default on Windows, plain `git add` records a new file as `100644` whatever its mode on disk, and the scratch-worktree check can't catch it because both sides read the index. When a new file's first line is a shebang (`#!`), or the user says it runs directly, stage it with `git add --chmod=+x -- <path>` instead, and confirm `git diff --cached --summary` shows `create mode 100755`. Don't follow a plain `git add` with `git update-index --chmod=+x`: that copies the file's current content into the index a second time. A file meant to stay non-executable needs nothing.

However the group was staged, `git diff --cached --stat` and `git diff --cached` must show only this group. A mode-only group has no hunks, so `git diff --cached --summary` is the check that shows it. If something unrelated is staged, unstage it with `git restore --staged -- <file>`, then stage the group again.

### 3. Verify in a scratch worktree

A scratch worktree leaves the main working tree untouched.

bash:

```
t="$(git rev-parse --absolute-git-dir)/triage"
ok=1
git diff <pf> --cached --output="$t/staged.patch" || ok=0
git worktree add --detach "<worktree>" HEAD || ok=0
if [ "$ok" = 1 ] && git -C "<worktree>" apply <af> --index "$t/staged.patch" &&
  a=$(git write-tree) && b=$(git -C "<worktree>" write-tree) && [ -n "$a" ] && [ "$a" = "$b" ]; then
  echo "SAME: the patch rebuilds exactly what will be committed"
else echo "DIFFERENT: do not commit this group"; fi
```

PowerShell:

```
$ok = $true
git diff @pf --cached "--output=$triage/staged.patch"; if ($LASTEXITCODE -ne 0) { $ok = $false }
git worktree add --detach "$worktree" HEAD; if ($LASTEXITCODE -ne 0) { $ok = $false }
if ($ok) { git -C "$worktree" apply @af --index "$triage/staged.patch"; $a = $LASTEXITCODE } else { $a = 1 }
$main = git write-tree; $m = $LASTEXITCODE
$wt = git -C "$worktree" write-tree; $w = $LASTEXITCODE
if ($ok -and $a -eq 0 -and $m -eq 0 -and $w -eq 0 -and $main -and $main -eq $wt) { "SAME: the patch rebuilds exactly what will be committed" } else { "DIFFERENT: do not commit this group" }
```

`<worktree>` is an absolute path beside the repo, set up in SKILL.md. Read the verdict before running the tests, and don't go on after DIFFERENT.

Apply with `--index`, not plain `git apply`. A plain apply changes only the files in the worktree and never the index, and it prints "Applied patch cleanly" and exits 0 whatever the index would have held. A mode-only group shows the gap: where the filesystem keeps an executable bit the file's mode changes on disk, but the index stays at the old mode, and with `core.filemode=false`, which the worktree shares with the repo, `git status` there shows nothing either way. On Windows that bit usually doesn't change on disk at all, so no git command can confirm that anything happened. With `--index` the worktree's index ends up as HEAD plus the patch. `git write-tree` turns an index into a tree hash, so equal hashes mean the patch rebuilds the staged content, modes, renames and deletions exactly. Both `write-tree` calls must succeed, because two empty answers would compare equal.

`<pf>` includes `--binary`, and it stays even when you think the group has no binary files. Without it, any binary file in the staged diff makes the apply fail with "cannot apply binary patch ... without full index line."

Use absolute paths for both the worktree and the patch, and derive `$t` from `--absolute-git-dir` in the same block (never a literal `.git/triage` or a relative `$t` such as `.git/triage` assigned by hand). `git -C` changes directory before git runs, so a relative path to the patch resolves inside the worktree, where the patch doesn't exist, and the apply fails with `can't open patch` and the block prints `DIFFERENT` for a sound group. A relative worktree path such as `../<name>-triage-check` is only right while the current directory is the repo root, so it breaks as soon as something changes directory. In testing, setting `t=.git/triage` in this block reproduced exactly that failure while the `--absolute-git-dir` form printed `SAME`.

Run the project's tests inside the worktree. It lacks the untracked and ignored files the project needs, such as virtual environments and local config, so copy in whatever the tests require, or the results may mislead. If the project has no tests, review the staged diff instead. If the full suite is too slow to run for every group, run the tests that cover the group's code and say so in the report, rather than presenting a subset as the full suite. A copied-in or leftover `__pycache__` (or any other bytecode cache) can mask the patch: Python may keep running stale bytecode whose timestamp still matches, so the test reports the old behavior. Delete bytecode caches in the worktree before the baseline run and again before the patched run, or run the interpreter with `-B` or `PYTHONDONTWRITEBYTECODE=1`. The same applies to any build cache the test command reuses without checking source timestamps.

If the tests fail, revert the patch in the worktree with `git -C "<worktree>" apply <af> --index -R "$t/staged.patch"` and run them again. A failure that also appears without the group predates it, so report it and go on. A failure that appears only with the group means the group depends on a change outside it. Merge it with the group that holds that change, update the plan, and tell the user.

Then remove the worktree. Check the path first, because `--force` deletes the directory. A plain `remove` refuses to delete a worktree with changes in it, and the applied patch and test artifacts count as changes, so `--force` is needed:

```
git worktree remove --force "<worktree>"
```

If `git worktree list` still shows an earlier check worktree, remove it before creating another. If its folder is already gone, `git worktree prune` clears the entry.

### 4. Commit and check what landed

Write the message to `msg-<group>.txt` in the triage directory (`.git/triage/` in a normal repo) and commit with `-F`. Multi-line messages with `-m` break on quoting in both shells. SKILL.md has the rules for what the message says.

In PowerShell, don't write the file with `Out-File` or `Set-Content -Encoding utf8`. Windows PowerShell 5.1 adds a byte-order mark, which becomes an invisible first character of the commit subject. Use .NET instead, and convert the line endings, because here-strings on Windows are CRLF:

```
[IO.File]::WriteAllText("$triage/msg-<group>.txt", ($msg -replace "`r`n", "`n"))
```

`$msg` holds the message. Build the path from `$triage`. A relative path would resolve against the process's start directory, which `Set-Location` doesn't change, and `$PWD` follows any `Set-Location` into the scratch worktree, while `$triage` stays fixed.

bash:

```
t="$(git rev-parse --absolute-git-dir)/triage"
if git commit -F "$t/msg-<group>.txt"; then git show --stat HEAD; echo "COMMITTED: $(git rev-parse --short HEAD)"; else echo "NOT COMMITTED: nothing was committed. Read git's message, fix the cause, and run this block again."; fi
```

PowerShell:

```
git commit -F "$triage/msg-<group>.txt"
if ($LASTEXITCODE -eq 0) { git show --stat HEAD; "COMMITTED: $(git rev-parse --short HEAD)" } else { "NOT COMMITTED: nothing was committed. Read git's message, fix the cause, and run this block again." }
```

`git show --stat HEAD` runs only when the commit succeeded. On its own it would print the previous commit after a failed one, and that reads like a group that landed.

A pre-commit hook that formats files can change them or re-stage them, which can pull unrelated hunks into the commit. If `git show --stat HEAD` lists anything you didn't stage, run `git reset --soft HEAD~1`. That undoes the commit and keeps its changes staged, so you can unstage the extra files and redo the group. If a hook rejects the commit, nothing is committed. Report the hook's message to the user. Don't skip the hook with `--no-verify`. A hook that edits files and then rejects the commit leaves those edits in the working tree as new unstaged changes, and one that stashes unstaged changes while it runs (the pre-commit framework does) can disturb the hunks you're holding back. Compare the tree with the plan before the next group, and treat any new edit as another hunk to classify, not something to stage on reflex.

### 5. Record the commit and regenerate patches

Add the commit's short hash (`git rev-parse --short HEAD` prints it) to its group's line in `.git/triage/plan.md`, as `commit: <hash>`, so a resumed session knows the group is done. Then run the hash check. Nothing reads the plan back after the commit, so a forgotten or mistyped hash would surface only in a later session, where the group looks unfinished and is committed again, or where the job looks new and the freshness check reports STOP.

The check compares the plan with `git log` in both directions. Every commit since the plan's start hash (the `Branch: <branch> at <start-hash>` line) must have a `commit:` entry, and every `commit:` entry must be one of those commits. It ends in a verdict, `LOGGED` or `UNLOGGED`. A commit that isn't part of the job, such as one the user made meanwhile, passes once the plan names it on a line of its own, as `commit: <hash> (not from this job)`.

bash:

```
t="$(git rev-parse --absolute-git-dir)/triage"; bad=0; : > "$t/plan-check-gaps.txt"
s=$(sed -n 's/^Branch: .* at \([0-9a-f]\{4,40\}\).*$/\1/p' "$t/plan.md" | head -n 1)
{ [ -n "$s" ] && git merge-base --is-ancestor "$s" HEAD; } || { echo "plan.md has no start hash that is an ancestor of HEAD"; bad=1; }
[ "$bad" = 1 ] || git log --format='%H %h %s' "$s..HEAD" > "$t/plan-check-commits.txt" || bad=1
grep -oE 'commit: [0-9a-f]{4,40}' "$t/plan.md" | awk '{ print $2 }' > "$t/plan-check-hashes.txt"
[ "$bad" = 1 ] || awk 'FILENAME == ARGV[1] { h[++n] = $0; next }
  { c[++m] = $1; sub(/^[^ ]* /, ""); l[m] = $0 }
  END {
    for (i = 1; i <= m; i++) { ok = 0; for (j = 1; j <= n; j++) if (index(c[i], h[j]) == 1) ok = 1; if (!ok) print "commit not in plan.md: " l[i] }
    for (j = 1; j <= n; j++) { ok = 0; for (i = 1; i <= m; i++) if (index(c[i], h[j]) == 1) ok = 1; if (!ok) print "hash in plan.md is not a commit since the start: " h[j] }
  }' "$t/plan-check-hashes.txt" "$t/plan-check-commits.txt" > "$t/plan-check-gaps.txt" || bad=1
if [ "$bad" = 0 ] && [ ! -s "$t/plan-check-gaps.txt" ]; then echo "LOGGED: every commit since the plan's start is named in plan.md"; else cat "$t/plan-check-gaps.txt"; echo "UNLOGGED: fix plan.md as the lines above say, then run this block again"; fi
```

PowerShell:

```
$gaps = @(); $log = @()
try { $plan = [IO.File]::ReadAllText("$triage/plan.md", [Text.Encoding]::UTF8) } catch { $plan = ''; $gaps += "plan.md: $_" }
$start = [regex]::Match($plan, '(?m)^Branch: .* at ([0-9a-f]{4,40})').Groups[1].Value
if (-not $start) { $gaps += 'plan.md has no start hash' }
else {
  git merge-base --is-ancestor $start HEAD
  if ($LASTEXITCODE -ne 0) { $gaps += "the plan's start hash $start is not an ancestor of HEAD" }
  else { $log = @(git log --format='%H %h %s' "$start..HEAD"); if ($LASTEXITCODE -ne 0) { $gaps += 'git log failed' } }
}
if ($gaps.Count -eq 0) {
  $hashes = @([regex]::Matches($plan, 'commit: ([0-9a-f]{4,40})') | ForEach-Object { $_.Groups[1].Value })
  foreach ($l in $log) {
    $full = $l.Split(' ')[0]
    if (-not @($hashes | Where-Object { $full.StartsWith($_) })) { $gaps += 'commit not in plan.md: ' + $l.Substring($l.IndexOf(' ') + 1) }
  }
  foreach ($h in $hashes) {
    if (-not @($log | Where-Object { $_.StartsWith($h) })) { $gaps += "hash in plan.md is not a commit since the start: $h" }
  }
}
if ($gaps.Count -eq 0) { "LOGGED: every commit since the plan's start is named in plan.md" } else { $gaps; "UNLOGGED: fix plan.md as the lines above say, then run this block again" }
```

On `UNLOGGED`, fix `plan.md` as the lines say and run the block again before the next group. A commit that is listed without a group means the hash was never written down or was mistyped: match it to its group with `git show --stat <hash>`.

Patches saved before a commit no longer match the index, so start each group from a fresh `git diff`.
