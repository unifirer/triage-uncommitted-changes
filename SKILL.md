---
name: triage-uncommitted-changes
description: Sort a large, tangled set of uncommitted git changes into clean commits, especially when the reason for some of them is lost. Backs up the repo first, groups changes by reason, commits the explained groups one at a time, and holds back anything it can't explain, leaving it uncommitted and reported. Use whenever a working tree has many unrelated changes, several unrelated changes inside one file, or a mix of staged, unstaged, and untracked files, including after an agent session left a large unreviewed diff. Trigger on "uncommitted changes," "dirty working tree," "messy diff," "forgot why I changed this," "I don't remember writing some of this," "split my changes into commits," "days of uncommitted work," "clean up my local changes," "my agent left a huge diff," "git status shows dozens of modified files," or "commit this in logical pieces," even when the user only says the diff is a mess. Do NOT use for a normal single-purpose commit, for resolving merge conflicts, or for rewriting commits already in history.
compatibility: Requires git 2.23 or newer (for git restore). Runs in bash (not plain sh) or in PowerShell on Windows (5.1 or 7). Beads and Repowise are optional.
---

# Triage Uncommitted Changes

This skill sorts a tangled working tree into logical commits and handles the changes whose purpose is unknown. Two rules govern everything:

1. An unexplained change never goes into a clean commit. It is either explained by evidence and committed alone, or left in the working tree and reported to the user, unless the user decides otherwise. A commit message that states a reason nobody established records a guess as fact.
2. Nothing is discarded without the user's explicit go-ahead and a saved copy. A change that looks pointless may still be someone's work.

The work runs in five steps and closes with a short report. The commands are plain git, with bash and PowerShell versions where they differ. Most of them live in reference files. Read each one when you reach its step, before you act on the step:

1. **Back up and inventory.** Copy the repo, list every kind of change, and record the starting state. This step commits, stages, and reverts nothing. Read `references/inventory-and-plan.md`.
2. **Classify and group.** Label every hunk, group by reason, write the plan, and get approval. Same file.
3. **Commit the known groups,** one at a time, each verified in a scratch worktree. Read `references/committing-groups.md`, and also `references/patch-editing.md` when a file or hunk mixes reasons.
4. **Resolve the unknown hunks.** Ask, gather evidence, test, then decide. Read `references/unknown-hunks.md`.
5. **Prevent recurrence.** Offer habits that stop it happening again.

Placeholders:

| Placeholder | Meaning |
| --- | --- |
| `<repo>` | The repository root path |
| `<name>` | The repo's folder name |
| `<parent>` | The folder that holds the repo |
| `<backup>` | The backup folder |
| `<worktree>` | The scratch worktree |
| `<group>` | A short slug for one commit's worth of changes |
| `<pf>` | The patch flags `--binary --unified=3 --no-ext-diff --no-textconv --src-prefix=a/ --dst-prefix=b/ --submodule=short`. Put them in every `git diff` that writes a patch file. In bash each block writes them out in full. A quoted `"$pf"` reaches git as one word and fails; a literal unquoted `<pf>` is worse, it parses as input redirection from a file named `pf` and the command never runs. |
| `<af>` | The apply flag `--whitespace=nowarn`. Put it in every `git apply`. |

Quote every path you substitute for a placeholder, and quote `<repo>`, `<backup>`, `<worktree>` and `$t` in bash: a path with a space otherwise splits into two arguments, and a redirect such as `> $t/status-before.txt` fails with "ambiguous redirect" before git runs. Never quote a flags block: in bash write the `<pf>` and `<af>` flags in full wherever a block shows them, and in PowerShell splat the arrays with `@pf` and `@af` as below.

A user's git config can otherwise change what these commands write or stage:

- With `diff.noprefix` set, a `git diff` that omits `<pf>` writes headers without the `a/` and `b/` prefixes, and `git apply` then strips the first real folder from every path and fails. The error is "does not exist in index" for a file inside a folder, and "git diff header lacks filename information" for a file at the repo root. Every patch this skill writes goes through `<pf>`, whose explicit `--src-prefix` and `--dst-prefix` override the setting, so a header without `a/` means a command ran without `<pf>`.
- With `diff.submodule=log`, a changed submodule pointer is written as a log summary that isn't a patch.
- With `apply.whitespace=fix`, git strips trailing whitespace from the lines it stages, prints one warning, and exits 0. The apply succeeds, no later check fails, and the commit no longer matches the working file.
- With `core.autocrlf` set to `true` or `input`, or `text` or `eol` rules in `.gitattributes`, a patch holds git's converted view of a file, not its raw bytes, and `git apply` converts again when it creates a file. A new-file patch alone can't restore an untracked file byte for byte, so Step 4 also keeps an exact copy of each regular file it saves.

Every command runs from the repo root.

**Paths and flags in PowerShell.** `<repo>`, `<backup>` and `<worktree>` are absolute paths, and the last two sit beside the repo in `<parent>`: `<backup>` is `<parent>/<name>-backup-YYYYMMDD-HHMM` and `<worktree>` is `<parent>/<name>-triage-check`. A relative `../` path points somewhere else as soon as a command runs from another directory, such as the scratch worktree, so work each path out once and use the absolute form. PowerShell also can't expand `<pf>` or `<af>` from a variable that holds one string: git receives a single argument and fails with `error: invalid option: --binary --unified=3 ...`. Define the flags as arrays and splat them with `@`:

```
$repo = (Resolve-Path -LiteralPath (git rev-parse --show-toplevel)).ProviderPath
$name = Split-Path $repo -Leaf
$parent = Split-Path $repo -Parent
$worktree = Join-Path $parent "$name-triage-check"
$triage = Join-Path (Resolve-Path -LiteralPath (git rev-parse --git-dir)).ProviderPath 'triage'
$pf = @('--binary', '--unified=3', '--no-ext-diff', '--no-textconv', '--src-prefix=a/', '--dst-prefix=b/', '--submodule=short')
$af = @('--whitespace=nowarn')
function Save-Lines($path, $lines) { $text = @($lines) -join "`n"; if ($text.Length) { $text += "`n" }; [IO.File]::WriteAllText($path, $text) }
function Get-Lines($path) { [IO.File]::ReadAllLines($path) }
function ConvertFrom-GitQuoted($q) {
  # Undoes git's C-style quoting: "caf\303\251.txt" becomes café.txt. A path that doesn't start with a double quote comes back unchanged.
  # With core.quotepath=true everything inside the quotes is ASCII, so no console code page is involved.
  if ($q.Length -lt 2 -or $q[0] -ne [char]34) { return $q }
  $s = $q.Substring(1, $q.Length - 2)
  $bytes = New-Object 'System.Collections.Generic.List[byte]'
  $i = 0
  while ($i -lt $s.Length) {
    if ($s[$i] -ne [char]92) { $bytes.AddRange([Text.Encoding]::UTF8.GetBytes([string]$s[$i])); $i++; continue }
    if ($s.Length - $i -ge 4 -and $s.Substring($i + 1, 3) -match '^[0-7]{3}$') { $bytes.Add([Convert]::ToByte($s.Substring($i + 1, 3), 8)); $i += 4; continue }
    if ($i + 1 -ge $s.Length) { throw "Bad git-quoted path: $q" }
    $e = switch -CaseSensitive ([string]$s[$i + 1]) { 'a' { 7 } 'b' { 8 } 't' { 9 } 'n' { 10 } 'v' { 11 } 'f' { 12 } 'r' { 13 } '"' { 34 } '\' { 92 } default { -1 } }
    if ($e -lt 0) { throw "Bad git-quoted path: $q" }
    $bytes.Add([byte]$e); $i += 2
  }
  [Text.Encoding]::UTF8.GetString($bytes.ToArray())
}
function Get-PathHashes($dir, $quoted) {
  # One hash per git-quoted path, in order, or 'unreadable' for a file git can't read. The names go to git as arguments, never through a pipe or a second shell.
  # Up to 100 names per call keeps it fast. git hash-object stops at the first file it can't read, so a call that fails is retried one name at a time.
  # Self-test first: the repository's HEAD file, which git always has, must hash. If git can't hash that, hashing itself is broken, and this returns nothing so the caller's length check stops.
  if (@($quoted).Count -eq 0) { return }
  $head = @(git -C $dir rev-parse --git-path HEAD)[0]
  if ($LASTEXITCODE -ne 0 -or -not $head) { Write-Host 'Hash self-test failed: git could not locate its HEAD file, so no untracked file can be hashed here.'; return }
  $h = @(git -C $dir hash-object --no-filters -- $head 2>$null)
  if ($LASTEXITCODE -ne 0 -or $h.Count -ne 1) { Write-Host 'Hash self-test failed: git could not hash its HEAD file, so no untracked file can be hashed here.'; return }
  $names = @($quoted | ForEach-Object { ConvertFrom-GitQuoted $_ })
  $i = 0
  while ($i -lt $names.Count) {
    $n = 0; $chars = 0
    while ($i + $n -lt $names.Count -and ($n -eq 0 -or ($n -lt 100 -and $chars -lt 16000))) { $chars += $names[$i + $n].Length + 3; $n++ }
    $batch = @($names[$i..($i + $n - 1)])
    $h = @(git -C $dir hash-object --no-filters -- @batch 2>$null)
    if ($LASTEXITCODE -eq 0 -and $h.Count -eq $n) { $h } else {
      foreach ($one in $batch) {
        $h = @(git -C $dir hash-object --no-filters -- $one 2>$null)
        if ($LASTEXITCODE -eq 0 -and $h.Count -eq 1) { $h[0] } else { 'unreadable' }
      }
    }
    $i += $n
  }
}
```

Wherever a command in these files shows `<pf>`, `<af>`, `<repo>`, `<backup>` or `<worktree>`, PowerShell uses `@pf`, `@af`, `$repo`, `$backup` or `$worktree`, and `$triage` stands for the triage directory, `<git-dir>/triage`, which is `<repo>/.git/triage` in a normal repo. Use `$triage` in every PowerShell command that reads or writes a working file, because .NET methods resolve a relative path against the process's start directory, not PowerShell's current location. `Save-Lines` and `Get-Lines` are the only way PowerShell writes or reads a baseline file. In Windows PowerShell 5.1, `Out-File -Encoding utf8` adds a byte-order mark (BOM) and CRLF endings, `>` writes UTF-16, and `Get-Content` reads a file without a BOM as the ANSI code page, so none of them can exchange baselines with bash. `Get-Lines` accepts a BOM and CRLF endings, and it throws when the file is missing, so a missing baseline can't pass as an empty one.

**Don't pipe text to git from PowerShell, and don't route it through `cmd.exe`.** Windows PowerShell 5.1 can put a BOM in front of the first line it pipes to a native program, and setting `$OutputEncoding` to UTF-8 without a BOM did not stop it in testing. For `git hash-object --stdin-paths` that is fatal: git looks for a file whose name starts with the BOM and exits 128, and retrying through the pipe one path at a time fails the same way for every file. A `cmd.exe` detour that feeds the list with `<` avoids the pipe, but some agent shells refuse any command whose text contains `cmd /c`, and a block that merely contains that text is refused whole, so nothing that hashes can run there. `Get-PathHashes` therefore uses neither. It turns each git-quoted path back into its real name with `ConvertFrom-GitQuoted` and passes the names to `git hash-object` as arguments, up to 100 names and 16,000 characters per call, which stays well under the Windows command-line limit of 32,767 characters. If a call fails because one file can't be read, it retries that call's names one at a time and marks only the unreadable ones. A tree with a thousand untracked files takes about ten git calls. The PowerShell path is for Windows, and Linux or macOS should use bash.

Variables and functions last only as long as the shell session, so if each command starts a fresh shell, repeat these lines at the top of every command. `$backup` is set in the backup step, not here, because its name carries a timestamp and a second definition would point at a different folder.

Working files all go under the triage directory, `.git/triage/` in a normal repo, where git never reports them as changes (the backup and the scratch worktree sit beside the repo instead): `plan.md` (the grouping, whether the user approved it, and the commit hash of each finished group); `status-before.txt`, `untracked-before.txt` (a hash and path for each untracked file, with `unreadable` in place of the hash for a file git can't read), `original-staged.patch`, and `original-unstaged.patch` (the tree before any triage commit, and the baseline for the freshness check); `<group>.patch`, `staged.patch`, `now-*`, `check-*`, `stale-*` and `plan-check-*` (working files, regenerated as needed; the `check-*` ones come from the backup check, the `stale-*` ones from the stale-entry check in the inventory, and the `plan-check-*` ones from the plan check and the hash check); `msg-<group>.txt` (commit messages); `unverified/` and `discarded/` (recovery copies of hunks or untracked files that were left in the tree or discarded: a patch for each, plus an exact `<slug>.file` copy of each untracked regular file).

The bash blocks derive that directory with `t=$(git rev-parse --absolute-git-dir)` joined to `/triage`, and `$triage` does the same in PowerShell, where `Resolve-Path` turns `--git-dir`'s possibly relative answer into an absolute one. Use those, not a literal `.git/triage`: in a linked worktree and in a submodule `.git` is a file that points at the real git directory, so `.git/triage` cannot be created there and every later write fails. Elsewhere in these files `.git/triage/` names that same directory in a normal repo.

Every text file there that either shell reads back is UTF-8 with no BOM and LF line endings, and the paths in `status-before.txt` and `untracked-before.txt` are in git's quoted form. The commands pass `-c core.quotepath=true`, so a user's setting can't change it: a name with non-ASCII or unusual characters appears as an escape such as `"caf\303\251.txt"`. Both shells then write the same bytes for the baseline files (`status-before.txt`, `untracked-before.txt`, the `original-*.patch` files), so a job can start in one shell and finish in the other for those files, and no step depends on the console's code page. Hand-edited patches and `plan.md` are different: an editor can save them with CRLF endings or a BOM (see `references/patch-editing.md`), so check their endings before applying, whichever shell wrote them. In PowerShell, write these files with `Save-Lines`, never `Out-File` or `>`, and never `[IO.File]::WriteAllLines`, which writes CRLF endings on Windows. A `.ps1` file saved without a BOM is read by Windows PowerShell 5.1 as the ANSI code page, so a literal `café.txt` typed into it arrives as mojibake. Name non-ASCII paths in a script by code point (`'caf' + [char]0xE9 + '.txt'`), or name them as git escapes them, and read `plan.md` back with `[IO.File]::ReadAllText(..., [Text.Encoding]::UTF8)` to confirm the name survived.

**Act on the verdict.** The check blocks end by printing a one-line verdict: `match` or `MISMATCH` for each backup check, `FRESH` or `STOP` for the freshness check, `RECORDED` or `STOP` for the inventory record, `COMPLETE` or `INCOMPLETE` for the plan check, `STAGED` or `NOT STAGED` for a hand-built patch, `SAME` or `DIFFERENT` for the scratch-worktree check in Step 3, `COMMITTED` or `NOT COMMITTED` for each commit, `LOGGED` or `UNLOGGED` for the hash check after each commit, and `SAVED` or `NOT SAVED`, `DISCARDED` or `NOT DISCARDED`, and `RESTORED` or `NOT RESTORED` for the recovery commands in Step 4. Read that line before doing anything else, and go by it, not by the block's exit status: the bash blocks end in an `if` or an `&& … || …` that exits 0 whichever verdict it prints, and the PowerShell blocks print their verdict as output instead of throwing it. On `STOP`, `MISMATCH`, `INCOMPLETE`, `UNLOGGED`, `DIFFERENT`, `NOT STAGED`, `NOT COMMITTED`, `NOT SAVED` or `NOT DISCARDED`, don't go on: fix the cause and run the whole block again. `NOT RESTORED` is the exception, because the file may already be back: follow `references/unknown-hunks.md` and don't run the block again. A check that should print a verdict and didn't has not passed, because quiet output can mean the commands failed.

## Before you start

Move to the repo root first (`cd "$(git rev-parse --show-toplevel)"` in bash, `Set-Location $repo` in PowerShell, after defining the variables above). Every relative path in these files is relative to it, and the `.git` test below gives the wrong answer from a subdirectory.

In bash, `echo "$BASH_VERSION"` must print a version. Agent shells are often plain `sh` (dash), which rejects the `<( )` in the backup check. If it prints nothing, run the bash commands through `bash`. The hashing blocks use only standard `grep`, `awk` and `wc` options and no `read -d`, so they also run on BusyBox tools, as in Alpine. They compare the length of the hash list with the length of the path list, and print `STOP` when git failed partway or the two disagree, so a short list can't pass as a baseline. They also stop when git can't hash the repository's HEAD file, found with `git rev-parse --git-path HEAD`. That file always exists, and a literal `.git/HEAD` won't do, because in a linked worktree and in a submodule `.git` is a file rather than a folder. A failure there means the hashing itself is broken, and a baseline made only of `unreadable` entries would let any later edit go unnoticed.

Stop and report if any of these hold:

- `git --version` is older than 2.23.
- A merge, rebase, cherry-pick, revert, or bisect is in progress, or `git status` lists unmerged paths. Resolving conflicts is a different job.
- `.git` is a file rather than a folder (`test -d .git` in bash, `Test-Path .git -PathType Container` in PowerShell), which means a linked worktree or a submodule. A copied `.git` file points at the original repository's git data, so commands run against the backup could act on the original. Ask the user how to proceed.
- The repo has no commits yet (`git rev-parse --verify HEAD` fails). The scratch worktree and `git restore --staged` both need a HEAD. Ask the user how to proceed.

Ask the user to pause anything else that writes to the repo: other agent sessions (a second Claude Code or OpenCode session on the same repo), file watchers, format-on-save, and dev servers. They can change the diff while you work and make the plan stale. You can't see most of them, so Step 3 re-checks the tree before the first commit.

Then settle what the commits will need:

- **Branch.** `git branch --show-current` names where the commits will land, so put it in the plan for the user to check. If it prints nothing, HEAD is detached. Ask the user to create a branch first, because commits there are easy to lose once you switch branches. Note `git rev-parse HEAD` too, the starting point for undoing the job.
- **Tests.** Find the project's test command, such as `pytest -q`. With no tests, say so and rely on careful diff review. Don't claim verification you didn't do.
- **Commit identity.** `git var GIT_AUTHOR_IDENT` and `git var GIT_COMMITTER_IDENT` must both print an identity. They fail when git can't determine one, as `git commit` would, and they count config files, `includeIf` rules, and environment variables. Read the printed identity, and show it to the user if it isn't one they set on purpose, such as a name built from the account and host name. If `git config commit.gpgsign` prints `true`, a signing prompt can hang an agent shell, so ask the user how to handle it.
- **Message style.** Skim `git log --oneline -10` and match the repo's convention.

Beads (`bd`) and Repowise are optional. Use them where the repo has them, and skip the steps that mention them where it doesn't.

If `.git/triage/plan.md` already exists, an earlier session started a job here. Follow "Resuming an earlier session" in `references/inventory-and-plan.md` instead of starting over. It starts with the hash check, so a group that was committed but never recorded isn't committed twice. It then checks whether that job is already finished and the tree holds a new mess, and for a job that really is being resumed it skips the backup and the Step 3 freshness check.

## Step 1: Back up and inventory

Back up before anything else. The copy includes `.git` and every ignored file, because patches cover tracked files only and this copy is the only safety net for untracked and ignored ones. Verify it by content, not only by status: `git status` can't see a missing `.env` file, and neither status nor a list of file paths can see an `.env` whose contents differ. Then inventory every kind of change with read-only commands, and record the starting state under `.git/triage/` (patches for tracked changes, a hash and path for each untracked file), because scratch files in the working tree would become new untracked files in the very mess you're sorting. The commands are in `references/inventory-and-plan.md`.

## Step 2: Classify and group

Read the full diff before classifying anything, then label every hunk. **Known:** the user stated the reason, the repo records it, or the change is mechanical and plain from the diff alone. **Unknown:** anything else, because a plausible guess from reading the code is still unknown. **Noise:** whitespace, line-ending, or mode-only changes, which stay unstaged, and stale status entries (a path that status lists as changed but that no diff shows), which have nothing to stage. Group hunks by reason, not by file, and make each group build and pass tests on its own. A hunk that adds a credential-looking value stays out of every commit until the user has seen it, because a secret that reaches history is hard to scrub. Write the plan to `.git/triage/plan.md`, run its completeness check (every changed path must be named in it, inside backticks), and get the user's approval before the first commit. `references/inventory-and-plan.md` covers how to read a large diff, noise, renames, binary files, pre-staged changes, the plan format and its completeness check, and the approval step.

## Step 3: Commit the known groups

Read `references/committing-groups.md` first. It opens with a freshness check before the first commit, because another process may have edited the tree since the inventory. If that check reports STOP, the file says how to start over. If you are resuming an earlier session, skip the check, as "Resuming an earlier session" in `references/inventory-and-plan.md` explains: it would compare against the first session's baseline, report STOP, and its start-over steps would discard the approved plan and the hashes of the groups already committed. Then, for each group in dependency order, so each commit builds on the one before it:

1. Check that the index holds only this group, then stage the group. Whole files go in by name with `git add -- <paths>`, except a mode-only change: `git add` can't stage it under `core.filemode=false`, and `git update-index --chmod` stages it wrongly, because `--chmod` also copies the file's current content into the index, so unrelated hunks in that file would ride along. Set the mode on the blob already in the index instead: `b=$(git rev-parse --verify ":<path>")` then `git update-index --cacheinfo "100755,$b,<path>"`, or `100644` for `-x`. In PowerShell the same two commands are `$b = git rev-parse --verify ":$p"` and `git update-index --cacheinfo "100755,$b,$p"`. A new file that must be executable is the opposite case, because its content is the group: stage it with `git add --chmod=+x -- <path>`, which records `create mode 100755` in one step, and check `git diff --cached --summary`. Hunks of a text file that mixes reasons need a hand-built patch (`references/patch-editing.md`).
2. Verify the staged group alone in a scratch worktree at HEAD. Applied with `--index`, it must rebuild the same tree as the index, and the block prints `SAME` or `DIFFERENT`. Then run the tests there.
3. Commit from a message file, check with `git show --stat HEAD` that only this group landed, add the hash to the group's line in `plan.md`, and run the hash check, which prints `LOGGED` only when every commit since the plan's start is named there. A hash nobody wrote down makes a later session treat the group as unfinished. Start the next group from a fresh `git diff`, because patches saved before a commit no longer match.

A commit message says why, not only what. If the reason is known, state it and point to the evidence. If it isn't, say it's unrecorded. Never write a reason you haven't established. Match the repo's message style, and link the commit to its task ID if Beads is in use. If a hook rejects the commit, report its message to the user, and don't skip it with `--no-verify`.

## Step 4: Resolve the unknown hunks

Run this step after the known commits. The test baseline then matches the HEAD where each unknown hunk would land, so failures from known groups aren't blamed on the hunk under test.

**Ask the user first**, unless they already answered in the plan. They may recognize the change in seconds, and no other source is as reliable. If they can't say, `references/unknown-hunks.md` lists the evidence sources, most reliable first, and shows how to test what a hunk does in a scratch worktree. A test shows what a hunk does, not why it was made, so test results alone never establish a reason. With no tests, the decision rests on evidence alone.

**Then decide:**

- **Reason established** by a task, a commit message, an agent transcript, or the user's confirmation. Commit the hunk alone with the Step 3 steps, and put the evidence in the message. For example: `Retry requests on timeout (reason: confirmed by user; test_retry_timeout fails without this hunk)`.
- **Behavior known, reason unknown.** Don't commit it on test results alone. Report it with the test result, the patch path, and what it changes. Commit it only if the user says to, with a message that says the reason is unrecorded.
- **No evidence and no test difference.** Leave the hunk unstaged, and save its patch to `.git/triage/unverified/` as a recovery copy, with the commands in `references/unknown-hunks.md` (they cover a tracked hunk and an untracked file). Tell the user that `git add -A` or `git add .` would sweep it into a commit, and that `git commit -a` would do the same to a hunk in a tracked file, though not to an untracked one.

**Discard only on the user's explicit instruction.** Save the hunk, or the whole file if it is untracked, to `.git/triage/discarded/` first, with the commands in `references/unknown-hunks.md`, and go on only after they print `SAVED`. The same file has the commands for the discard itself, which check before they revert, and for the undo. For an untracked file the saved patch is a new-file patch, so reversing it deletes the file, and it refuses if the file changed after it was saved. The patch holds git's line-ending-converted view of the file, not its raw bytes, so a regular file is also saved as an exact copy, and the discard and the undo check that copy by hash. Tell the user where the patch and the copy are. They stay where they are until the user says otherwise. Discarding is never the default: an unverified change may still be someone's work, and reporting it lets the user decide, while restoring it later takes one command.

## Step 5: Prevent recurrence

A change with no task or commit attached lost its reason along with it. Smaller commits prevent the problem, and better archaeology only recovers from it. Offer these to the user, and don't apply them unasked:

- Commit in smaller, more frequent units so unrelated changes don't pile up, and link each commit to a task ID.
- Add a `.gitattributes` file or fix `core.autocrlf` if Step 2 found line-ending churn, and fix `core.filemode` if it found mode flips.
- Remove `assume-unchanged` or `skip-worktree` flags that Step 1 found and nobody needs.

## Report at the end

Finish with `git status --short -uall`, and run `git diff HEAD` to check the result against the plan. What's still in the status and that diff must be unknown hunks, noise, untracked files the plan holds back, or something the user told you to leave. A stale status entry stays in the status and never shows in the diff. Anything else means a hunk was dropped or staged out of order, so find it before you report. Then tell the user, in this order:

1. The commits made, with hash and subject, and how each was verified: the full test suite, only the tests that cover its code, or diff review alone.
2. The unverified hunks left in the working tree, each with its patch path and what it touches.
3. Hunks waiting on the user's decision, with the test result for each.
4. Noise (stale status entries included) and config problems found, and whether any noise was committed.
5. Untracked files that look like secrets or generated output, added lines that look like credentials, and any file marked `unreadable` in `untracked-before.txt`, whose later edits the freshness check can't see.
6. Where the backup and saved patches are, and how to undo the job. `git reset <start-hash>` moves HEAD back and leaves every change in the working tree, unstaged, and `git apply --cached --recount --whitespace=nowarn .git/triage/original-staged.patch` re-stages what was staged before. An intent-to-add entry (` A` in status, from `git add -N`) is the exception: `git reset` drops the index entry and no patch holds it, so the file comes back as a plain untracked one (`??`), and `git add -N -- <path>` restores that state. A hunk the user approved discarding comes back with `git apply --whitespace=nowarn .git/triage/discarded/<patch>`, and a discarded untracked file with the restore block in `references/unknown-hunks.md`, which also puts back its exact bytes. The backup folder stays where it is until the user deletes it. It holds ignored files as they were when it was made, and the freshness check doesn't watch them, so say so.
7. Anything still open, such as a scratch worktree that wasn't removed.

Keep the report short enough to act on.

## Anti-patterns

- Running `git add -A`, `git add .`, or `git commit -a`. Each sweeps unexplained hunks into a commit along with everything else.
- Interactive staging (`git add -p`, `git checkout -p`). It needs answers in exactly the right order, and one miscount stages the wrong hunk with no error. A patch file can be checked before it touches the index.
- Destructive cleanup: `git checkout -- .`, `git restore` without `--staged`, `git reset --hard`, `git clean -f`, `git stash drop`, or deleting untracked files. Each can erase the only copy of a change. The only sanctioned destructive steps are the approved discard in Step 4, which has a saved patch, and removing the scratch worktree.
- Stashing the tree, or one path, to get a clean slate. It hides the mess instead of sorting it, a failed `git stash pop` can leave conflict markers behind, and `git stash push -- <path>` takes every hunk in that file, unrelated ones included.
- Running formatters or auto-fixers across the tree, or normalizing line endings to make the diff look cleaner. They add changes to the mess and hide the real ones.
- Using `--no-verify` to get past a failing hook, or writing scratch files into the working tree.
- Pushing, amending commits, or rebasing. The job adds local commits, and what happens to them next is the user's call.
- Committing the whole tree as one commit "to be safe," or staging a whole file that holds several unrelated changes.
- Committing a hunk because its tests pass, or committing an unexplained one to tidy the tree. "I can't remember why" means leave it unstaged and report it.
- Skipping the backup, or trusting a backup that passed only the status check or a list of file paths. Neither sees a file whose contents differ.
- Treating an unchanged `git status --short` as proof that the tree is unchanged. A file that was already modified, or already untracked, can change again with no new status line, and a new file inside an untracked folder is invisible without `-uall`.
