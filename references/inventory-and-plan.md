# Steps 1 and 2: back up, inventory, classify, and plan

The placeholders, including `<pf>`, are defined in SKILL.md. In PowerShell, write `@pf`, `@af`, `$repo`, `$backup` and `$worktree` where a command shows `<pf>`, `<af>`, `<repo>`, `<backup>` or `<worktree>`. SKILL.md shows how to define them.

Contents: Step 1 (Back up first, Confirm the copy, Inventory, Record the state); Step 2 (Read before deciding, the three labels, special handling, Write the plan, Check the plan is complete, Get approval); Resuming an earlier session.

## Step 1: Back up and inventory

Nothing in this step commits, stages, reverts, or formats anything.

### Back up first

Copy the repository to a sibling folder in `<parent>`, with a timestamp in its name: `<parent>/<name>-backup-YYYYMMDD-HHMM`. Use the absolute path, and work out the timestamp once so every later command points at the same folder. In PowerShell:

```
$backup = Join-Path $parent "$name-backup-$(Get-Date -Format 'yyyyMMdd-HHmm')"
```

Include `.git` and every ignored file, such as `.env` files, local settings, and local data, because these often can't be regenerated. Leave out only dependency and build output that tools can recreate. Patches cover only tracked files, so this copy is the only safety net for untracked and ignored files. The three commands below leave out `node_modules`, `.venv` and `__pycache__` wherever they occur, and the checks below skip those same folders, so a backup made with the commands as written never holds them, and never claims to. If the project regenerates other folders, add excludes for them in the copy command and in check 3 in the same step, so check 3 still prints `match`.

If the repo holds large data such as audio, model weights, or datasets, check the size first and tell the user before copying:

bash: `du -sh <repo>`
PowerShell: `(Get-ChildItem $repo -Recurse -File -Force | Measure-Object Length -Sum).Sum`

`-Force` matters in PowerShell. Windows marks `.git` hidden, and without `-Force` the total leaves out the whole history.

The diffs written later (the backup check, the record, and the Step 3 freshness check) embed every changed binary file in full, because `<pf>` includes `--binary`, and each of those steps writes its own copy. If `git diff --stat` or `git diff --cached --stat` lists large binary files, tell the user and check free space before you go on.

bash:

```
rsync -a --exclude node_modules --exclude .venv --exclude __pycache__ "<repo>/" "<backup>/"
```

PowerShell:

```
robocopy $repo $backup /E /R:2 /W:2 /XD node_modules .venv __pycache__
```

`/R:2 /W:2` keeps robocopy from stalling. Its default is a million retries, 30 seconds apart, so a single file locked by an editor or dev server would hang the copy.

Robocopy can't copy a dangling symlink. It reports exit code 9 and leaves a 0-byte regular file where the link was, so check 3 below prints `MISMATCH` and running the copy again reproduces it. Recreate that entry in the backup by hand (`New-Item -ItemType SymbolicLink -Path "<backup>/<name>" -Target "<target>"`, where `<target>` is what `Get-Item "<repo>/<name>").Target` prints) and run the checks again, or take the tar route below.

If `rsync` isn't installed (common in Git Bash), use tar, which does the same copy with the same excludes:

```
mkdir -p "<backup>" && tar -C "<repo>" --exclude=node_modules --exclude=.venv --exclude=__pycache__ -cf - . | tar -C "<backup>" -xf -
```

A pipeline reports only the second `tar`'s status, so a copy whose first `tar` failed partway can still exit 0. The three checks below, not the exit status, are what confirm the copy.

If the project regenerates other folders, add excludes for them, but only after confirming they're generated (and add the same names to check 3's skip pattern, as above). Robocopy exit codes 0 through 7 mean success, so an exit code of 1 is a good result. In PowerShell, check `$LASTEXITCODE -lt 8` right after the command.

### Confirm the copy

Confirm the copy by content, not only by listing. Status and path lists can't see a file whose contents differ, such as an `.env` that exists on both sides with different values, and the backup is the only copy of the untracked and ignored files. Run all three checks in order. Each must print `match`. Check 1 and check 2 create the triage folder, and check 3 writes into it, so run check 3 after one of them (or create the folder yourself) or its first redirect fails and it prints `MISMATCH` for a sound copy.

**1. Status matches.** `-uall` lists every file inside untracked folders, which plain `status --short` folds into one line. The backup copy deliberately leaves out `node_modules`, `.venv` and `__pycache__`, so the blocks below drop status lines for those folders before comparing. A folder named here only produces a difference when it holds a file git reports, so the check passes on a repo without one and on a folder git ignores outright.

bash:

```
t="$(git -C "<repo>" rev-parse --absolute-git-dir)/triage"
mkdir -p "$t"
ok=1
git -C "<repo>" status --short -uall > "$t/check-repo-raw.txt" || ok=0
git -C "<backup>" status --short -uall > "$t/check-backup-raw.txt" || ok=0
grep -vE '(node_modules|\.venv|__pycache__)/' "$t/check-repo-raw.txt" > "$t/check-repo-status.txt"; g=$?; [ $g -eq 0 ] || [ $g -eq 1 ] || ok=0
grep -vE '(node_modules|\.venv|__pycache__)/' "$t/check-backup-raw.txt" > "$t/check-backup-status.txt"; g=$?; [ $g -eq 0 ] || [ $g -eq 1 ] || ok=0
{ [ "$ok" = 1 ] && diff "$t/check-repo-status.txt" "$t/check-backup-status.txt"; } && echo match || echo MISMATCH
```

PowerShell:

```
$skipStatus = '(node_modules|\.venv|__pycache__)/'
$repoStatus = @(git -C $repo status --short -uall | Where-Object { $_ -notmatch $skipStatus })
$repoOk = ($LASTEXITCODE -eq 0)
$backupStatus = @(git -C $backup status --short -uall | Where-Object { $_ -notmatch $skipStatus })
$backupOk = ($LASTEXITCODE -eq 0)
if ($repoOk -and $backupOk -and -not (Compare-Object -CaseSensitive $repoStatus $backupStatus)) { "match" } else { "MISMATCH" }
```

**2. Tracked changes match.** Write the unstaged and staged diff of each tree into the triage directory (`.git/triage/` in a normal repo, and the blocks work it out from `git rev-parse --absolute-git-dir` because a linked worktree and a submodule have a `.git` file instead of a folder), then compare the pairs. The `--output` paths are absolute because `git -C` changes directory before git runs. The folder is created here, and the recording step below reuses it.

bash:

```
t="$(git -C "<repo>" rev-parse --absolute-git-dir)/triage"
mkdir -p "$t"
ok=1
git -C "<repo>" diff <pf> --output="$t/check-repo.patch" || ok=0
git -C "<backup>" diff <pf> --output="$t/check-backup.patch" || ok=0
git -C "<repo>" diff <pf> --cached --output="$t/check-repo-staged.patch" || ok=0
git -C "<backup>" diff <pf> --cached --output="$t/check-backup-staged.patch" || ok=0
{ [ "$ok" = 1 ] && git diff --no-index --quiet "$t/check-repo.patch" "$t/check-backup.patch" && git diff --no-index --quiet "$t/check-repo-staged.patch" "$t/check-backup-staged.patch"; } && echo match || echo MISMATCH
```

PowerShell:

```
New-Item -ItemType Directory -Force -Path "$triage" | Out-Null
$fail = $false
git -C "$repo" diff @pf "--output=$triage/check-repo.patch"; if ($LASTEXITCODE -ne 0) { $fail = $true }
git -C "$backup" diff @pf "--output=$triage/check-backup.patch"; if ($LASTEXITCODE -ne 0) { $fail = $true }
git -C "$repo" diff @pf --cached "--output=$triage/check-repo-staged.patch"; if ($LASTEXITCODE -ne 0) { $fail = $true }
git -C "$backup" diff @pf --cached "--output=$triage/check-backup-staged.patch"; if ($LASTEXITCODE -ne 0) { $fail = $true }
git diff --no-index --quiet "$triage/check-repo.patch" "$triage/check-backup.patch"
$u = $LASTEXITCODE
git diff --no-index --quiet "$triage/check-repo-staged.patch" "$triage/check-backup-staged.patch"
$s = $LASTEXITCODE
if (-not $fail -and $u -eq 0 -and $s -eq 0) { "match" } else { "MISMATCH" }
```

**3. Untracked and ignored files match by content.** `git ls-files -o` with no exclude option lists everything git doesn't track, ignored files included. Hash each file on both sides and compare the lists, skipping the folders left out of the copy.

bash:

```
t="$(git -C "<repo>" rev-parse --absolute-git-dir)/triage"
F='(^"?|/)(node_modules|\.venv|__pycache__)/'
sums() {
  git -C "$1" -c core.quotepath=true ls-files -o > "$t/check-all.txt" || return 1
  g=$(grep -vE "$F" "$t/check-all.txt" | awk '!/\/$|^".*\/"$/' > "$t/check-paths.txt"; printf '%s' "${PIPESTATUS[*]}")
  [ "$g" = "0 0" ] || [ "$g" = "1 0" ] || return 1
  git -C "$1" hash-object --no-filters --stdin-paths < "$t/check-paths.txt" > "$t/check-hashes.txt" ||
    while IFS= read -r p; do printf '%s\n' "$p" | git -C "$1" hash-object --no-filters --stdin-paths || echo unreadable; done < "$t/check-paths.txt" > "$t/check-hashes.txt"
  [ "$(wc -l < "$t/check-hashes.txt")" -eq "$(wc -l < "$t/check-paths.txt")" ] || return 1
  if [ -s "$t/check-paths.txt" ]; then
    h=$(git -C "$1" rev-parse --git-path HEAD) && printf '%s\n' "$h" | git -C "$1" hash-object --no-filters --stdin-paths > /dev/null 2>&1 || return 1
  fi
  awk 'NR==FNR { h[NR] = $0; next } { print h[FNR] "  " $0 }' "$t/check-hashes.txt" "$t/check-paths.txt"
}
if sums "<repo>" > "$t/check-repo-files.txt" && sums "<backup>" > "$t/check-backup-files.txt" && diff "$t/check-repo-files.txt" "$t/check-backup-files.txt"; then echo match; else echo MISMATCH; fi
```

`t` must point at a folder that exists before either `sums` call writes there, so create it first if check 2 has not run yet, for example with `mkdir -p "$t"`. Without it the first redirect fails, `sums` returns failure, and the block prints `MISMATCH` for a copy that is fine.

Bash hashes each side's whole list with one `git hash-object --stdin-paths` call and reads git's quoted paths, and PowerShell passes the real names to git in batches (see "Record the state" for why). A side that git couldn't list, that hashed fewer files than it listed, where git can't hash the repository's HEAD file (the self-test described under "Record the state"), or where the skip filter itself fails (`grep` exits 2 on an unreadable list, so both sides would hash empty lists and compare equal) fails the whole check and prints `MISMATCH`, so two empty lists, or two lists of nothing but failures, can't compare equal. The filter line reads `PIPESTATUS` because a pipeline reports only its last command's status: `grep` may select nothing (exit 1, the normal case when no excluded folder is present) while `awk` still succeeds, and only an exit of 2 or more from either stage is a failure. A file git can't read, such as a dangling symlink, gets `unreadable` in place of its hash on each side, so it compares by name only. The skip pattern matches the excluded names at any depth, including inside a quoted path. The PowerShell block calls `Get-PathHashes` from SKILL.md, for the reason given under "Record the state".

PowerShell:

```
$skip = '(^"?|/)(node_modules|\.venv|__pycache__)/'
function Get-FileSums($dir) {
  $all = @(git -C "$dir" -c core.quotepath=true ls-files -o)
  if ($LASTEXITCODE -ne 0) { throw "git ls-files failed in $dir" }
  $paths = @($all | Where-Object { $_ -notmatch $skip -and $_ -notmatch '/$|^".*/"$' })
  $hashes = @(Get-PathHashes $dir $paths)
  if ($hashes.Count -ne $paths.Count) { throw "could not hash every file in $dir" }
  for ($i = 0; $i -lt $paths.Count; $i++) { "$($hashes[$i])  $($paths[$i])" }
}
try {
  $diff = @(Compare-Object -CaseSensitive @(Get-FileSums $repo) @(Get-FileSums $backup))
  if ($diff.Count -eq 0) { "match" } else { "MISMATCH: these files differ or are missing from one side"; $diff | Select-Object -First 20 }
} catch { "MISMATCH: $_" }
```

Hashing reads every untracked and ignored file. If the size check above showed large data, compare sizes instead (`wc -c` in bash, `.Length` from `Get-Item -LiteralPath` in PowerShell), taking the raw paths from `git -c core.quotepath=off ls-files -o`, and say in the report that the check was by size, not content.

A check that prints `MISMATCH` naming only live runtime files is often not a bad copy. Files that a running tool rewrites on its own (Beads/Dolt logs and lock state under `.beads/`, `.gc/` logs, dev-server output) differ between the copy and the repo because both sides kept being written after the copy. Ask any writer to pause (see "Before you start" in SKILL.md), and if it cannot, re-copy just the differing files or re-run the check; a five-minute-old copy of an actively written log will differ from the live one. Do not proceed on a `MISMATCH` that names an ordinary source, untracked, or ignored file: that is exactly what the check exists to catch, and the backup is the only copy of those files.

If any check fails, fix the copy before going on.

### Inventory

These commands only read:

```
git status --short -uall
git diff --stat
git diff --cached --stat
git ls-files --others --exclude-standard
git diff --ignore-cr-at-eol --stat
git diff --summary
git diff --cached --summary
git config --show-origin --get core.autocrlf
git stash list
git worktree list
git submodule status
```

Then list the files whose edits git hides. Unfiltered, `git ls-files -v` prints a line for every tracked file:

bash: `git ls-files -v | grep '^[a-zS]'`
PowerShell: `git ls-files -v | Select-String -CaseSensitive '^[a-zS]'`

Then list the paths that status reports as changed but that no diff shows. Each path the block lists is classified by its blobs: `stale entry` when the worktree, the index and HEAD all hold the same one, and `CHECK BY HAND` when they don't or the path can't be hashed:

bash:

```
t="$(git rev-parse --absolute-git-dir)/triage"; mkdir -p "$t"
git -c core.quotepath=true status --short -uall | awk '!/^(\?\?|!!)/ { sub(/^.../, ""); n = sp($0); for (i = 1; i <= n; i++) print a[i] } function sp(s,   j, c, r) { if (substr(s,1,1) == "\"") { j = 2; while (j <= length(s)) { c = substr(s,j,1); if (c == "\\") { j += 2; continue } if (c == "\"") break; j++ } if (j <= length(s)) { r = substr(s, j+1); if (r ~ /^ -> /) { a[1] = substr(s,1,j); a[2] = substr(r,5); return 2 } } a[1] = s; return 1 } j = index(s, " -> "); if (j > 0) { a[1] = substr(s,1,j-1); a[2] = substr(s,j+4); return 2 } a[1] = s; return 1 }' > "$t/stale-status-raw.txt"
{ git -c core.quotepath=true diff --no-renames --name-only; git -c core.quotepath=true diff --cached --no-renames --name-only; } > "$t/stale-diff-raw.txt"
unq() { case "$1" in '"'*) p=$(printf '%b' "${1:1:-1}");; *) p=$1;; esac; }
: > "$t/stale-status.txt"; while IFS= read -r q; do unq "$q"; printf '%s\n' "$p" >> "$t/stale-status.txt"; done < "$t/stale-status-raw.txt"
: > "$t/stale-diff.txt"; while IFS= read -r q; do unq "$q"; printf '%s\n' "$p" >> "$t/stale-diff.txt"; done < "$t/stale-diff-raw.txt"
grep -vxFf "$t/stale-diff.txt" "$t/stale-status.txt" > "$t/stale-entries.txt" || true
while IFS= read -r p; do
  w=$(git hash-object -- "$p" 2>/dev/null); i=$(git rev-parse -q --verify ":$p"); h=$(git rev-parse -q --verify "HEAD:$p")
  if [ -n "$w" ] && [ "$w" = "$i" ] && [ "$i" = "$h" ]; then echo "stale entry: $p"; else echo "CHECK BY HAND: $p"; fi
done < "$t/stale-entries.txt"
[ -s "$t/stale-entries.txt" ] || echo "none: every changed path in status has a diff"
```

PowerShell:

```
$st = @(git -c core.quotepath=true status --short -uall | Where-Object { $_ -notmatch '^(\?\?|!!)' } | ForEach-Object { $line = $_.Substring(3); if ($line -match '^("(?:\\.|[^"\\])*") -> (.+)$') { $matches[1]; $matches[2] } elseif ($line -match '^([^\s"]\S*) -> (.+)$') { $matches[1]; $matches[2] } else { $line } } | ForEach-Object { ConvertFrom-GitQuoted $_ })
$df = @(@(git -c core.quotepath=true diff --no-renames --name-only) + @(git -c core.quotepath=true diff --cached --no-renames --name-only) | ForEach-Object { ConvertFrom-GitQuoted $_ })
$none = $true
foreach ($p in @($st | Where-Object { $_ -cnotin $df })) {
  $none = $false
  $w = git hash-object -- $p 2>$null; $i = git rev-parse -q --verify ":$p"; $h = git rev-parse -q --verify "HEAD:$p"
  if ($w -and $w -eq $i -and $i -eq $h) { "stale entry: $p" } else { "CHECK BY HAND: $p" }
}
if ($none) { "none: every changed path in status has a diff" }
```

The block compares names in unquoted form on both sides: status quotes a name with a space and escapes non-ASCII bytes as octal (`"caf\303\251.txt"`), while `diff --name-only` quotes only where needed, so both lists are unquoted first (bash `printf '%b'` on the quoted form, PowerShell `ConvertFrom-GitQuoted` from SKILL.md) and the unquoted name is what `hash-object` and `rev-parse` receive. Stripping the outer quotes alone would leave the octal escapes as literal backslashes, `hash-object` would fail to open the file, and every stale non-ASCII path would print `CHECK BY HAND`. It uses `--no-renames` so that both halves of a staged rename appear on the diff side, and it skips untracked and ignored entries, which have no diff by nature. Both shells read `git status` live rather than `status-before.txt`, because the inventory runs before "Record the state" writes that file, and a check that read it here would find nothing and report every path as checked. Splitting a status line into paths is quote-aware: when the first half is quoted, the splitter scans to its closing quote (honouring `\` escapes) and then expects ` -> `, so a mixed pair such as `R  "a b.txt" -> plain.txt`, where only one half needs quotes, still gives two paths; an unquoted pair splits on the first ` -> `; anything else is one path, because a path that itself contains ` -> ` is quoted by status and must stay one path, not two phantom ones.

Each one covers something the others miss:

- `git diff` shows unstaged changes only, so `git diff --cached` covers the staged ones.
- `-uall` makes status list every untracked file. Without it a new folder is one `?? dir/` line, so a file added inside it later changes nothing in the output. It also overrides `status.showUntrackedFiles=no`, which hides untracked files from status altogether.
- `git ls-files --others --exclude-standard` lists untracked files, which `git diff` never shows. Treat each one as a whole-file group.
- An untracked folder with its own `.git` is listed as a single `dir/` entry. It is a nested repository, and git doesn't track its contents. Report it to the user instead of grouping it. In the plan, name it with the trailing slash exactly as status shows it (for example `dir/` inside backticks), or the completeness check reports it missing even though it is named.
- A status line of ` A` (a space, then `A`) is an intent-to-add file (`git add -N`). Its content shows in `git diff` as a new file, and the untracked listing omits it. Treat it as an untracked file. `git restore --staged -- <file>` turns it back into one.
- A file that appears in the plain `--stat` output but not in the `--ignore-cr-at-eol` output has only line-ending changes. This is common on Windows, where `core.autocrlf` can rewrite line endings.
- `git diff --summary` and `git diff --cached --summary` list mode changes (`mode change 100644 => 100755`) and file creations and deletions. A file can show a mode change with no content change, which is common when a repo moves between Windows and WSL and `core.filemode` disagrees with the filesystem.
- The stash and worktree lists matter because a change may already be parked somewhere else.
- `git submodule status` prints nothing when the repo has no submodules, and the `core.autocrlf` check prints nothing when the setting is unset.
- `git ls-files -v` marks each tracked file with a flag letter. Files flagged `h` (assume-unchanged) or `S` (skip-worktree) have edits that git hides from every other command here, and the filter above lists only those. Report them and leave the flags alone. In a sparse checkout, many `S` files are normal.
- A path that status lists as changed but that appears in neither `git diff` nor `git diff --cached` has no change to show. When its worktree, index and HEAD blobs are all the same, the block above prints `stale entry`: the status line is stale and nothing differs, so label the path Noise, stage nothing for it, and expect it to still be in `git status` at the end. It was seen on Git for Windows with `core.fscache=true`, and `git update-index --really-refresh` and touching the file did not clear it, so don't try to clear it. `CHECK BY HAND` means something else is going on, so look before labeling it. A submodule with untracked content is listed that way, because status flags it and a diff doesn't.

### Record the state

Write patches under the triage directory, `.git/triage/` in a normal repo. Git never reports anything inside the git directory as a change, while scratch files in the working tree would become new untracked files in the very mess you're sorting. The block below sets `t` from `git rev-parse --absolute-git-dir` rather than writing `.git/triage`, because in a linked worktree or a submodule `.git` is a file and that folder can't be created.

bash:

```
t="$(git rev-parse --absolute-git-dir)/triage"; mkdir -p "$t/unverified" "$t/discarded"; ok=1
git -c core.quotepath=true status --short -uall > "$t/status-before.txt" || ok=0
git -c core.quotepath=true ls-files -o --exclude-standard > "$t/now-all.txt" || ok=0
awk '!/\/$|^".*\/"$/' "$t/now-all.txt" > "$t/now-paths.txt"
git hash-object --no-filters --stdin-paths < "$t/now-paths.txt" > "$t/now-hashes.txt" ||
  while IFS= read -r p; do printf '%s\n' "$p" | git hash-object --no-filters --stdin-paths || echo unreadable; done < "$t/now-paths.txt" > "$t/now-hashes.txt"
[ "$(wc -l < "$t/now-hashes.txt")" -eq "$(wc -l < "$t/now-paths.txt")" ] || ok=0
if [ -s "$t/now-paths.txt" ]; then
  h=$(git rev-parse --git-path HEAD) && printf '%s\n' "$h" | git hash-object --no-filters --stdin-paths > /dev/null 2>&1 || { echo "Hash self-test failed: git can't hash its own HEAD file here, so no untracked file can be hashed."; ok=0; }
fi
awk 'NR==FNR { h[NR] = $0; next } { print h[FNR] "  " $0 }' "$t/now-hashes.txt" "$t/now-paths.txt" > "$t/untracked-before.txt"
if [ "$ok" = 1 ]; then
  git diff <pf> --output="$t/original-unstaged.patch" && git diff <pf> --cached --output="$t/original-staged.patch" || ok=0
fi
if [ "$ok" = 1 ]; then
  echo "RECORDED: the starting state is saved under $t"
  if grep '^unreadable ' "$t/untracked-before.txt"; then echo "NOTE: git couldn't read the files above, so later edits to them won't be noticed. Tell the user."; fi
else echo "STOP: the record is incomplete. Do not go on. Fix the cause and run this block again."; fi
```

PowerShell:

```
New-Item -ItemType Directory -Force -Path "$triage/unverified", "$triage/discarded" | Out-Null
$ok = $true
$status = @(git -c core.quotepath=true status --short -uall); if ($LASTEXITCODE -ne 0) { $ok = $false }
$all = @(git -c core.quotepath=true ls-files -o --exclude-standard); if ($LASTEXITCODE -ne 0) { $ok = $false }
$paths = @($all | Where-Object { $_ -notmatch '/$|^".*/"$' })
$hashes = @(Get-PathHashes $repo $paths)
if ($hashes.Count -ne $paths.Count) { $ok = $false }
$lines = @(for ($i = 0; $i -lt $hashes.Count; $i++) { "$($hashes[$i])  $($paths[$i])" })
if ($ok) {
  Save-Lines "$triage/status-before.txt" $status
  Save-Lines "$triage/untracked-before.txt" $lines
  git diff @pf "--output=$triage/original-unstaged.patch"; if ($LASTEXITCODE -ne 0) { $ok = $false }
  git diff @pf --cached "--output=$triage/original-staged.patch"; if ($LASTEXITCODE -ne 0) { $ok = $false }
}
if ($ok) {
  "RECORDED: the starting state is saved under $triage"
  $unread = @($lines | Where-Object { $_ -like 'unreadable  *' })
  if ($unread.Count -gt 0) { $unread; "NOTE: git couldn't read the files above, so later edits to them won't be noticed. Tell the user." }
} else { "STOP: the record is incomplete. Do not go on. Fix the cause and run this block again." }
```

`untracked-before.txt` holds one line per untracked file: its hash, two spaces, then its path in git's quoted form. Status shows an untracked file as `??` whatever it contains, and no patch covers it, so these hashes are the only way the freshness check can notice a second edit to one, and the path on each line names the file that changed.

The list uses `--exclude-standard`, so it leaves out ignored files, while the backup's content check (`ls-files -o` with no exclude option) hashes them. The two checks therefore don't cover the same files. The freshness check watches what a commit could pick up, and nothing in this job stages an ignored file. An `.env` edited after the backup still differs from its backup copy, and the freshness check will print FRESH. The backup holds ignored files as they were when it was made, and the report says so.

Bash hashes the whole list with a single `git hash-object --stdin-paths` call. Git quotes any path with non-ASCII or unusual characters, so the list is plain ASCII, and `--stdin-paths` unquotes every line that starts with a double quote. Names with spaces, quotes, backslashes, tabs, newlines and non-ASCII characters all read back correctly in testing. Nothing then depends on the console's code page. That matters in Windows PowerShell 5.1, which decodes git's output with the OEM code page: an unquoted `café.txt` would reach `git hash-object` as `caf├⌐.txt` and fail to open. PowerShell reads the same quoted list but doesn't hand it to git as text. `Get-PathHashes` turns each quoted name back into the real one with `ConvertFrom-GitQuoted` and passes the names as arguments. Windows hands a new process its command line as Unicode text, so the console's code page doesn't matter there either.

Only a line whose first byte is the double quote gets unquoted, so a BOM in front of the first path makes git read `<BOM>"caf\303\251.txt"` as a literal file name. Windows PowerShell 5.1 can put a BOM in front of the first line it pipes to a native program, and setting `$OutputEncoding` to UTF-8 without a BOM did not stop it in testing. Git then exits 128 and prints no hashes, and the one-at-a-time retry fails the same way for every file, plain ASCII names included, so every readable file would be recorded as `unreadable`, and the backup and freshness checks would compare those as equal. That is why the PowerShell blocks never pipe the list. `Get-PathHashes` (SKILL.md) passes the real names to git as arguments, in batches, so no pipe, BOM or `cmd.exe` is involved.

The filters (`awk` in bash, `Where-Object` in PowerShell) drop nested-repository entries, which `git hash-object` can't hash. A folder entry is written `dir/`, or `"dir/"` when quoted, so the filter matches the slash before the closing quote; matching a bare final quote instead would also drop a file whose own name ends in a quote, and its later edits would go unseen. Hashing reads every untracked file, which takes a while on large data. `git hash-object` stops at the first file it can't read, such as a dangling symlink, a symlink to a folder, or a file another program has locked. When that happens the block hashes the paths one at a time (in PowerShell, the paths of the failed call) and writes `unreadable` in place of the hash of each file git can't read, instead of recording an empty hash or refusing to go on. Git prints a `fatal:` line for each file it can't read on the way. Those lines are expected, and what counts is that the block ends in `RECORDED`. After `RECORDED` it lists those files and a NOTE, because the freshness check can't see later edits to them: tell the user, and mention them in the report.

Before it trusts the hashes, the block runs a self-test: it hashes the repository's HEAD file, located with `git rev-parse --git-path HEAD`, which is `.git/HEAD` in a normal repo and a path inside the git directory in a linked worktree. That file always exists, and hashing it proves that git can be handed paths here at all. If the self-test fails, the hashing itself is broken, and without this check every file would be recorded as `unreadable`, which looks like a baseline and isn't one. Once it passes, `unreadable` can only mean that git couldn't read that file. PowerShell runs the self-test inside `Get-PathHashes`. If it fails, the function prints why and returns nothing, so the length check stops the block. A list with no untracked files skips it, because nothing needs hashing.

The block ends in `STOP` when a git command failed, when the self-test failed, or when the hash list is not as long as the path list. The baseline patches are written only when none of these happened. On `STOP`, don't go on: fix the cause and run the whole block again, which rewrites every file it creates.

`<pf>` includes `--binary` so changed binary files are recorded in full. Without it a patch says only "Binary files differ" and can't be applied. Always write patches with `--output`, not `>`. In Windows PowerShell 5.1, `>` writes UTF-16, and `git apply` then fails with "No valid patches in input." Put `--output` before the `--` separator, because anything after `--` is treated as a path.

The `original-*.patch` files are a record, and the baseline for the freshness check in Step 3. After the first commit they no longer match the index, so later steps regenerate patches from the live diff.

## Step 2: Classify and group

**Read before deciding.** Read the full diff before classifying anything. On a large tree, read one file at a time with `git diff -- <path>` and `git diff --cached -- <path>`. Skim generated files (lockfiles, snapshots, compiled output) by checking that their source changed, and don't read them line by line. Count the distinct logical changes, which usually outnumber the files. If the diff is too large to read in full, say so and propose a slice, such as one directory at a time, instead of skimming and guessing. A hunk you didn't read can't be labeled.

Watch the added lines for anything that looks like a credential, such as a key, token, password, or connection string. A hunk that adds one stays out of every commit until the user has seen it, because a secret that reaches history is hard to scrub, especially once pushed. Report it, and keep the value itself out of the plan and the commit messages.

Label each hunk as one of three kinds:

- **Known:** the user stated the reason, the repo records it (in a task, a note, or a commit message), or the change is mechanical and its purpose is plain from the diff alone, such as a rename applied at every call site.
- **Unknown:** neither of the above. A plausible guess from reading the code is still unknown. Step 4 checks it.
- **Noise:** whitespace, line-ending, or file-mode-only changes. Find candidates with `git diff --ignore-cr-at-eol --stat` for line endings and `git diff -w --stat` for whitespace. Read each candidate before labeling it. `-w` also hides a change inside a string literal, and in Python that can change behavior. Leave noise unstaged, and don't commit it unless the user asks. Repeated line-ending churn usually points to a config problem, such as a missing `.gitattributes` or a `core.autocrlf` setting that doesn't match the team's. Mode-only flips on many files usually mean `core.filemode` disagrees with the filesystem. Report either one. A mode change on a single script that the user deliberately made executable is a real change, so label it Known or Unknown like any other. A stale status entry (see the inventory above) is Noise as well, with nothing to stage.

If a file mixes real changes with line-ending churn, the churn is spread across its hunks. Don't normalize the line endings to clean that up, because normalizing rewrites every line and hides the real change. Report the file and ask the user how to proceed.

Group hunks by reason, not by file, because two hunks in one file often belong to different commits. Each group must build and pass tests on its own. If two groups only work together, merge them. Keep a lockfile or generated file in the group of the change that produced it, and keep tests with the code they cover. A single `@@` block can also mix two reasons (changes fewer than six unchanged lines apart merge into one hunk, so counting `@@` blocks undercounts logical changes): label each `-`/`+` pair inside it separately, and `references/patch-editing.md` explains how to split it. Never stage such a mixed hunk whole under one group's reason: the staged diff and the scratch-worktree check both compare the patch against itself, so an unknown change inside a kept hunk passes every check and lands in the known group's commit.

Some changes need special handling:

- A rename appears as a deleted tracked file plus an untracked new file. Put both halves in the same group and stage them together with `git add -- <old> <new>`. Git lists the staged pair as a rename when the two files are similar enough (50% by default), and as a deletion plus a new file when they aren't, as after a rewrite. The staged content is the same either way.
- Binary files and submodule pointers can't be split by hunk, so treat each one as a whole-file group. Commit a submodule's own changes inside the submodule first, then commit the pointer in the parent.
- A mode change is a whole-file group with no hunks. With `core.filemode=false`, git ignores a file's mode on disk, so an unstaged mode change is invisible to every command here, and only a staged one appears, in `git diff --cached --summary`. Step 3 stages it again by setting the mode on the index blob with `git update-index --cacheinfo`, not with `git add`, which can't see it once it has been unstaged, and not with `git update-index --chmod`, which would also copy in the file's current content.
- Pre-staged changes are the user's earlier choice. If they form one logical change, keep them as a group, and put it first in the plan if dependencies allow, since it's already in the index. Anything staged that doesn't belong to the first group is saved in `original-staged.patch`. Step 3 unstages it with `git restore --staged -- <paths>` after its freshness check, and stages it again when its group's turn comes.

**Write the plan** to `.git/triage/plan.md` in this shape:

```
# Triage plan, <date>
Branch: <branch> at <start-hash>
Approval: pending
## Groups, in commit order
1. <group>: `<path>`, `<path>` (<hunks, if only some>) | reason: <reason> | evidence: <user, task, commit, or mechanical> | commit: <short hash, added once made>
## Unknown hunks (unresolved)
- `<path>` @@ <hunk header>: what it does, in one line
## Noise (left unstaged)
- `<path>`: line endings, whitespace, mode only, or a stale status entry
## Untracked files to check
- `<path>`: looks like a secret, generated output, or belongs to <group>
```

Write each group's hash after `commit:` (`git rev-parse --short HEAD` prints it). The hash check in `references/committing-groups.md` reads that form.

Name every changed path in the plan, file by file, and put each path inside backticks. Don't use a glob or a folder name to stand for several files, because the check below looks each path up by name. The backticks mark where a name starts and ends. Without them a path counts as named whenever it appears inside a longer one, so `app.py` would pass because the plan names `app.py.bak`, `src/app.py` or `my app.py`, and a changed file left out of every group would go unnoticed. Write a name as it really is or as git escapes it in `status-before.txt`. The check accepts both.

**Check the plan is complete.** Nothing else compares the plan with the tree until the final report, so a file left out of the plan can slip past every commit. This block reads every path in `git status`, looks each one up in `plan.md` between backticks, and ends in a verdict: `COMPLETE`, or `INCOMPLETE` after listing the paths the plan doesn't name. It checks files, not hunks, so a file whose hunks are only partly planned still passes. The final report's `git diff HEAD` comparison covers that.

bash:

```
t="$(git rev-parse --absolute-git-dir)/triage"; gaps=0; bt='`'
[ -s "$t/plan.md" ] || { echo "plan.md is missing or empty"; gaps=1; }
for k in true off; do
  git -c core.quotepath=$k status --short -uall > "$t/plan-check-status-$k.txt" || gaps=1
  awk '{ sub(/^.../, ""); n = sp($0); for (i = 1; i <= n; i++) print a[i] } function sp(s,   j, c, r) { if (substr(s,1,1) == "\"") { j = 2; while (j <= length(s)) { c = substr(s,j,1); if (c == "\\") { j += 2; continue } if (c == "\"") break; j++ } if (j <= length(s)) { r = substr(s, j+1); if (r ~ /^ -> /) { a[1] = substr(s,1,j); a[2] = substr(r,5); return 2 } } a[1] = s; return 1 } j = index(s, " -> "); if (j > 0) { a[1] = substr(s,1,j-1); a[2] = substr(s,j+4); return 2 } a[1] = s; return 1 }' "$t/plan-check-status-$k.txt" > "$t/plan-check-paths-$k.txt"
done
[ "$(wc -l < "$t/plan-check-paths-true.txt")" -eq "$(wc -l < "$t/plan-check-paths-off.txt")" ] || gaps=1
while IFS= read -r e <&3 && IFS= read -r r <&4; do
  case $e in \"*\") e=${e#\"}; e=${e%\"} ;; esac
  case $r in \"*\") r=${r#\"}; r=${r%\"} ;; esac
  grep -qF -- "$bt$e$bt" "$t/plan.md" 2>/dev/null || grep -qF -- "$bt\"$e\"$bt" "$t/plan.md" 2>/dev/null || grep -qF -- "$bt$r$bt" "$t/plan.md" 2>/dev/null || { echo "not in plan.md: $r"; gaps=1; }
done 3< "$t/plan-check-paths-true.txt" 4< "$t/plan-check-paths-off.txt"
if [ "$gaps" = 0 ]; then echo "COMPLETE: every changed path is named in plan.md"; else echo "INCOMPLETE: name the paths above in plan.md, each in backticks, then run this block again"; fi
```

PowerShell:

```
$gaps = @(); $bt = '`'
try { $plan = [IO.File]::ReadAllText("$triage/plan.md", [Text.Encoding]::UTF8) } catch { $plan = ''; $gaps += "plan.md: $_" }
$status = @(git -c core.quotepath=true status --short -uall); if ($LASTEXITCODE -ne 0) { $gaps += 'git status failed' }
foreach ($line in $status) {
  foreach ($q in @($(if ($line.Substring(3) -match '^("(?:\\.|[^"\\])*") -> (.+)$') { $matches[1]; $matches[2] } elseif ($line.Substring(3) -match '^([^\s"]\S*) -> (.+)$') { $matches[1]; $matches[2] } else { $line.Substring(3) }))) {
    $p = ConvertFrom-GitQuoted $q
    $e = if ($q.Length -ge 2 -and $q[0] -eq [char]34) { $q.Substring(1, $q.Length - 2) } else { $q }
    if (-not ($plan.Contains($bt + $p + $bt) -or $plan.Contains($bt + $e + $bt) -or $plan.Contains($bt + '"' + $e + '"' + $bt))) { $gaps += "not in plan.md: $p" }
  }
}
if ($gaps.Count -eq 0) { "COMPLETE: every changed path is named in plan.md" } else { $gaps; "INCOMPLETE: name the paths above in plan.md, each in backticks, then run this block again" }
```

A name can appear in two forms, and the block accepts either in the plan. Status puts a name in quotes when it has a space, a quote, a backslash, or a control character such as a tab. With `core.quotepath=true`, which every other file here uses, it also escapes each non-ASCII byte as an octal sequence, so `café.txt` becomes `"caf\303\251.txt"`. With `core.quotepath=off` non-ASCII characters stay as they are. The bash block reads status once each way and pairs the two outputs line by line, which works because quoting changes how a path is written and not which paths are listed or in what order. It strips the surrounding quotes from each form and passes a path if the plan holds either one between backticks, so the plan can use real names, the bare escaped name, or the whole quoted form copied from `status-before.txt` (quotes included). A path the plan names without backticks is reported as missing, so add them. The PowerShell block gets both forms from one status call, by unquoting the escaped name with `ConvertFrom-GitQuoted`. A name with a tab or another control character reads as the same escape in both forms (`\t`), so the plan must hold that escape and not the character itself, or the name is reported as missing and you check it by hand. A name that itself contains a backtick can't be wrapped this way, so it is reported as missing too, and you check it by hand. Splitting a status line into paths is quote-aware: when the first half is quoted, the splitter scans to its closing quote (honouring `\` escapes) and then expects ` -> `, so a mixed pair such as `R  "a b.txt" -> plain.txt`, where only one half needs quotes, still gives two paths; an unquoted pair splits on the first ` -> `; anything else is one path, because a path that itself contains ` -> ` is quoted by status and must stay one path: with a plain split it becomes two phantom paths, the plan check reports it missing even when it is named (`a -> b.txt` would need `a` and `b.txt` in backticks), and a file with that name left out of the plan goes unnoticed. The block also reports `INCOMPLETE` when git fails or when the two bash lists differ in length. On `INCOMPLETE`, add the missing paths to the right section of the plan (a group, Noise, or Untracked files), each in backticks, and run the block again before you ask for approval.

**Get approval.** Once the plan is complete, show it before the first commit. List the unknown hunks in the same message, marked as unresolved, so the user answers once. Skip this only if the user has already approved the grouping. If you can't get approval in this session, stop here and leave `.git/triage/plan.md` for the user. Once the grouping is approved, change the plan's `Approval:` line to `approved`. The grouping is the user's call. The commits themselves are easy to undo, and the report says how.

## Resuming an earlier session

If `.git/triage/plan.md` already exists, an earlier session started a job here.

**Run the hash check first.** It is the block under "Record the commit" in `references/committing-groups.md`. A group that was committed in the earlier session, but whose hash never reached the plan, would otherwise look pending and be committed again, and if no hash was written at all the job would look new. On `UNLOGGED`, match each commit it lists to its group with `git show --stat <hash>`, add the hash to that group's line, and run the block again.

**Then check that this is a resumed job and not a finished one.** If every group in the plan has a commit hash that the hash check confirms, that job's grouping is complete, and what is in the tree now is either its leftovers (unknown hunks, noise, untracked files it held back) or a new mess. Don't guess which. Tell the user the plan's date and start hash, and ask. For a new mess, move the old folder aside and start at Step 1, because resuming would skip the backup and compare the tree against baselines that are out of date:

bash: `t="$(git rev-parse --absolute-git-dir)/triage"; mv "$t" "$t-done-$(date +%Y%m%d-%H%M)"`
PowerShell: `Move-Item $triage "$triage-done-$(Get-Date -Format 'yyyyMMdd-HHmm')"`

To settle the old job's leftovers, go to Step 4 with the existing plan. If some group has no hash yet, the job is unfinished, so carry on below.

Read the plan. A group with a commit hash is done, which the hash check confirms. If the `Approval:` line still says pending, go back to the approval step in Step 2. Otherwise re-read the live diff for the paths in the groups not yet committed, and confirm that the planned hunks are still there and unchanged. If something differs, update the plan and tell the user before you commit. Skip the backup and the freshness check in Step 3, because the tree has legitimately changed since the inventory. That check compares the tree with the first session's `original-*.patch` files, so on a resumed job it would report STOP, and its start-over instruction would move aside the plan and the commit hashes of the finished groups. Leave the existing `original-*.patch`, `status-before.txt`, and `untracked-before.txt` files alone, because they record the tree as it was before any triage commit.
