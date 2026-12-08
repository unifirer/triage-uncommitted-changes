# Building a group's patch from part of a file

Use this when a group needs only some hunks of a text file, or only part of one hunk. A group made of whole files never needs it: stage those with `git add -- <paths>`. The placeholders, including `<pf>`, are defined in SKILL.md. In PowerShell, write `@pf` and `@af` where a command shows `<pf>` or `<af>`, `$repo` for `<repo>`, and `$triage` for the triage directory. SKILL.md shows how to define them.

## 1. Save the group's patch from the live diff

```
t="$(git rev-parse --absolute-git-dir)/triage"; mkdir -p "$t"
git diff <pf> --output="$t/<group>.patch" -- "<paths>"
```

`mkdir -p` is cheap insurance: `--output` fails with "could not open … for writing" when the triage folder doesn't exist yet, which happens if this step runs before Record-the-state created it.

Write patches with `--output`, not `>`, and put `--output` before the `--` separator, because anything after `--` is treated as a path. Always start from a fresh diff. A patch saved before an earlier commit describes changes that are already committed, so it usually won't apply.

## 2. Keep only this group's hunks

Edit the patch so it keeps only this group's hunks. Delete the other `@@` blocks and keep the header lines (`diff --git`, `index`, `---`, `+++`).

**Fix each kept hunk's `+` start number.** Leave its `-` start number as generated, and set its `+` start number to the `-` start plus the net line change (lines added minus lines removed) of the kept hunks above it in the same file. For example, after you delete a hunk that adds 7 lines, a kept hunk below it that read `@@ -18,7 +25,7 @@` becomes `@@ -18,7 +18,7 @@`. Git uses the `+` number as its first guess for where the hunk goes, and it doesn't reject a wrong guess. It searches outward from there for the hunk's context and takes the nearest match. When the same lines appear more than once, such as two similar functions or repeated config blocks, a stale `+` number can put the hunk on a copy that sits nearer to the number than the right one does, and `--check` passes. In testing this happened both ways: after dropping a hunk that had removed 8 lines, a stale number pointed up into an earlier copy 10 lines above the right one, and after dropping a hunk that had added 8 lines, it pointed down toward a later copy. It did not happen when the copies were far enough apart that the right one stayed nearest, so a test with widely spaced copies won't show it. Git prints an offset line (see the checks in section 5) whenever the hunk lands away from the number, so a stale number often announces itself. That line appears for a correct landing as well as a wrong one, and nothing is printed when the stale number points exactly at a wrong copy. Every deletion makes the numbers below it stale, so fix them after each one. The number after each comma is a line count, and it stays correct unless you edit that hunk's lines.

**Mode lines.** If the file's header has `old mode` and `new mode` lines, the mode change travels with the header. Delete those two lines from every patch except the one for the group that owns the mode change, or the first group to stage that file will commit it. A header with only the mode lines and no hunks stages the mode change by itself, and `git apply <af> --cached` does it under either `core.filemode` setting. With `core.filemode=false`, an unstaged mode change doesn't appear in `git diff` at all, so take the header from `original-staged.patch`, where a pre-staged one is recorded. Keeping only the `diff --git`, `old mode` and `new mode` lines of the file's header is enough. `git update-index --cacheinfo`, in `references/committing-groups.md`, does the same without a patch, and without staging any content.

**No-newline marker.** A line reading `\ No newline at end of file` belongs to the line above it. When you delete a `+` line, delete its marker too. When you turn a `-` line into context, keep its marker. If a hunk at the end of a file gets confusing, stage it whole or report it rather than guess. **The patch file itself must end with a newline.** When you write a hand-edited patch, make sure its last line ends in LF; without it `git apply` fails with "patch with only garbage" (exit 128) on a mode-only patch that has no hunks, and can misread the last line of a hunk patch. In PowerShell, join lines and add a trailing LF if one is missing, and in bash ensure the final line is terminated before applying. **And it must not end with a blank line.** A single empty line after the last hunk line makes `git apply` fail with "patch does not apply" (it reads the blank line as a context line the hunk did not declare) even though `git apply <af> --stat` parses the patch fine, and the error names the whole hunk context, so it looks like a context mismatch. Both shells can add one: an editor that appends a newline after the terminating LF adds a blank line, and so does `printf '\n' >> patch` used to add the terminating LF above. Trim trailing empty lines so the file ends with the last patch line plus exactly one LF; no `git apply` flag tolerates that blank line.

## 3. Split a single hunk that mixes two reasons

Edit its lines:

- To drop an added line with no `-` partner, delete the `+` line.
- To drop a removed line with no `+` partner, change its leading `-` to a space. The line stays in the file.
- To drop one change from a `-`/`+` pair, delete the `+` line and change the `-` line's leading `-` to a space. The original line stays in the file. This is safe only when the pair stands alone, with unchanged lines on both sides.
- Leave context lines alone.

Git lists a run of adjacent changed lines as all the `-` lines first, then all the `+` lines. If two reasons share one run, don't convert lines in place. That leaves the converted line between the `-` and `+` lines, and git stages the lines in the wrong order without any error. Rewrite the run in file order instead. For each old line, write `-old` followed by its `+new` line if the group keeps that change, or write the old line as context (a leading space) if it doesn't. This works only when the old and new lines pair up one to one. If they don't, stage the hunk whole or report it. For example, when only the `b` change belongs to the group, this run:

```
 a
-b
-c
+b2
+c2
 d
```

becomes:

```
 a
-b
+b2
 c
 d
```

Use `--recount` on every `git apply <af>` call for a hand-edited patch, including `--check`. A `-`/`+` pair edit leaves the line counts alone, but deleting a lone `+` or `-` line changes them, and without `--recount` git stops with "corrupt patch." Run `git apply <af> --cached --recount --check` after every edit, so a mangled patch fails before anything is staged.

## 4. Save the patch with the right line endings

First check which kind of file you're patching: `git ls-files --eol -- <path>`.

**`i/lf`, the usual case.** Save the patch with LF line endings. A patch with CRLF endings fails with "patch does not apply," which reads like a context mismatch but isn't one. Some Windows editors save CRLF, so check the line endings after editing. In Git Bash, convert with `sed -i -e '1s/^\xEF\xBB\xBF//' -e 's/\r$//' <patch>` (BSD or macOS sed needs `-i ''`), which also strips a UTF-8 byte-order mark. In PowerShell, use:

```
$p = "$triage/<group>.patch"
[IO.File]::WriteAllText($p, ([IO.File]::ReadAllText($p) -replace "`r`n", "`n"))
```

The path is built from `$triage` because .NET resolves a relative path against the process's start directory, not PowerShell's current location, and `$PWD` follows any `Set-Location` into the scratch worktree, while `$triage` stays fixed.

Strip the byte-order mark too. A patch with hunks still applies with one, but git rejects a mode-only patch that starts with one ("No valid patches in input"). The PowerShell command above writes none.

**`i/crlf` or `i/mixed`.** The file itself uses CRLF, so every content line in its patch legitimately ends in CR. Stripping those CRs breaks the patch with the same "patch does not apply," so don't run either conversion above on it. Edit such a patch with a method that leaves other bytes alone, and don't open it in an editor that rewrites line endings. If an editor already changed it, regenerate the patch and redo the edit instead of repairing it. In an untouched patch for a CRLF file, only the structural lines (`diff`, `index`, `---`, `+++`, `@@`) end in a bare LF, so a CR on one of those lines means an editor rewrote it.

## 5. Stage and check

```
t="$(git rev-parse --absolute-git-dir)/triage"
if git apply <af> --cached --recount --check --verbose "$t/<group>.patch" && git apply <af> --cached --recount "$t/<group>.patch"; then echo "STAGED: the stat and the diff below must show only this group"; else echo "NOT STAGED: the patch did not apply. Read git's message above, fix the patch, and run this block again."; fi
git diff --cached --stat
git diff --cached
```

`--cached` changes only the index, so a bad patch can't touch the working files. Both the stat and the full diff must show only this group.

A hand-edited patch gets two more checks, which catch a hunk that landed on the wrong copy of repeated lines:

1. The `--verbose` on the `--check`. Git prints `Hunk #N succeeded at ... (offset N lines)` when a hunk landed away from where its `+` number said, and a patch whose `+` numbers are all right prints no offset. An offset line means a `+` number is stale, so fix the number and run the check again. The line doesn't say whether the hunk is on the right copy, and a missing line doesn't prove it is, as check 2 explains. Note the offset in `--verbose --check` is measured against the *index* the patch is checked against: for a `--cached` check after an earlier group in the same file was already staged, the index no longer matches HEAD, so a correct `+` number can still report an offset. Clear the index for that file first, or treat the offset as a prompt to run check 2, not proof of staleness by itself.
2. Every change you kept must sit on the same old-file line in `git diff --cached` as in the patch you edited, which still carries the numbers from the live diff. This is the check that catches a wrong copy. A stale `+` number can send the hunk to the wrong copy with no offset line at all, when the number points exactly at that copy, and when it does print an offset the hunk may still be right or wrong. The staged diff is the only thing that settles it, because a hunk on the wrong copy puts its changes on different lines than the patch you edited.

   A change's old-file line is its hunk's `-` start plus the number of context and `-` lines above it. Checking the first change in each staged hunk is enough: find the same change in your edited patch and compare the two numbers. Compare those line numbers, not the `@@` headers. Only the old side can match at all, because the `+` numbers legitimately differ when earlier hunks stay unstaged. And even the old side's header changes when you trimmed a hunk (section 3), because git builds the staged hunk again with three lines of context around the changes that remain, so the header can differ while every change stays where it was:

   - Dropped a change at the bottom: the start stays and the count after the comma shrinks, as when `@@ -1,19 +1,19 @@` becomes `@@ -1,13 +1,13 @@`. That is a good stage.
   - Dropped a change at the top: the start moves later, as when it becomes `@@ -7,13 +7,13 @@` because the first change you kept is on line 10, which is 7 plus three context lines. Also a good stage.
   - Dropped a change in the middle: if more than six unchanged lines now separate the changes you kept, one hunk in your patch comes back as two staged hunks. Check the first change in each.

If something unrelated is staged, unstage it with `git restore --staged -- <file>`, then stage the group again.

## Mistakes that pass the checks or fail confusingly

- Trusting `git apply --check` to prove a hand-edited hunk landed in the right place. It only proves the hunk applies somewhere.
- Ending a hand-edited patch with a blank line (an editor newline after the terminating LF, or a `printf` used to add that LF). `git apply <af>` then fails with "patch does not apply" naming the whole hunk, `git apply <af> --stat` still parses, and no flag tolerates it. End the file with the last patch line plus exactly one LF.
- Leaving a kept hunk's `+` start number stale after deleting hunks above it. On repeated lines the hunk can land on the wrong copy, and `--check` passes, with or without an offset line.
- Converting one change of an adjacent run in place. Git stages the lines in the wrong order without any error.
- Leaving `old mode` and `new mode` lines in every patch for a file, so the first group to touch it commits the mode change.
- Saving an LF file's patch with CRLF endings, or stripping the CRs from a CRLF file's patch. Both fail as "patch does not apply."
- Applying a patch saved before an earlier commit. It describes changes that are already committed, so it usually won't apply cleanly.
- Running `git apply` without `<af>`. With `apply.whitespace=fix` configured, git strips trailing whitespace from the staged lines, prints one warning, and exits 0, so no check fails.
- Saving a patch that may hold binary files without `--binary` (`<pf>` includes it). The apply then fails with an error about a missing full index line.
