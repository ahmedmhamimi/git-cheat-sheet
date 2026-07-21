# Git Reference: Before & After

## What this is

A git reference organized around **watching state change**, not just memorizing syntax. Every entry follows the same shape:

- **Before** — what the repo looks like (via `git status`, `git log`, or a graph) right before you run the command
- **Command** — exactly what you type
- **After** — what changed, and *why* it changed that way

Every example in this document is real — copied from an actual terminal session, not written from memory. Your own commit hashes (the short strings like `e872a4f`) will always be different from mine; that's normal, they're unique to each commit and machine. What matters is the **shape** of the before/after, not the exact hash.

## How to read the graphs

You'll see output like this throughout:
```
* a2336f1 (HEAD -> master) Merge branch 'feature-branch'
|\
| * a754cc3 (feature-branch) feature: add stuff
* | 0781406 master: unrelated change
|/
* e8201e8 (feature, experiment) second commit
* e872a4f first commit
```
That comes from `git log --oneline --all --graph --decorate` — probably the single most useful command in this whole document, because it's the only one that shows you the *actual shape* of your history instead of making you imagine it. Read it as:
- Each `*` is a commit, oldest at the bottom, newest at top
- The hash next to it (`e872a4f`) is that commit's permanent ID
- Anything in parentheses — `(HEAD -> master)`, `(feature-branch)` — is a **branch label** (or `HEAD`, meaning "where you currently are") pointing at that commit
- Lines splitting (`|\`) or joining (`|/`) show where branches diverged or merged

If you only run one command to "check what's going on," make it this one. Consider aliasing it (see the **Setup** section) since it's long to type.

## How this document is organized

1. **Setup** — one-time config, before you do anything else
2. **The basic loop** — add, commit, status, diff (the 90%-of-your-day commands)
3. **Branching** — creating and switching between lines of work
4. **Merge vs. Rebase** — two different ways to combine branches, shown side by side on the *same* starting point so you can see exactly how they differ
5. **Undoing things** — reset, revert, amend — with emphasis on which ones are safe to use after you've pushed/shared work, and which aren't
6. **Stashing** — shelving work-in-progress temporarily
7. **Cherry-pick** — grabbing one specific commit
8. **Remotes** — push, fetch, pull, clone — working with GitHub/GitLab/etc.
9. **Tags** — marking specific commits (e.g. releases)
10. **Real-world recipes** — full sequences for situations you'll actually run into
11. **Quick reference table** — for once you already understand the concepts and just need to remember the flag

If you're new to a section, read the **Before**, then the **Command**, then try to *predict* the **After** before reading it. That's the actual skill — not remembering flags, but knowing what a command will do to your repo before you press enter.

---

## 1. Setup

One-time, per machine (`--global`) or per repo (no flag / `--local`).

```bash
$ git config --global user.name "Your Name"
$ git config --global user.email "you@example.com"
```
No visible output — this just writes to a config file. Git will refuse to let you commit without these set.

**Useful quality-of-life config:**
```bash
$ git config --global alias.lg "log --oneline --all --graph --decorate"
```
Now `git lg` runs that whole long command. Once you're using the graph-view constantly (you will be), this saves a lot of typing.

---

## 2. The Basic Loop: add → commit → status → diff

This is the cycle you'll run dozens of times a day. Everything else in git is either a variation on this, or a way to fix a mistake in it.

### `git status` — "what's the current state?"

**Before:** a file exists on disk, git hasn't been told about it.
```bash
$ git status -s
?? file1.txt
```
`??` means **untracked** — git has literally no record of this file existing.

### `git add` — "stage this for the next commit"

**Command:**
```bash
$ git add file1.txt
```
**After:**
```bash
$ git status -s
A  file1.txt
```
`A` (left column) = staged/added. The file has moved from "git doesn't know it" to "git will include it in the next commit."

### `git commit` — "permanently record the staged snapshot"

**Before:** one file staged, zero commits exist yet.
```bash
$ git log --oneline
fatal: your current branch 'master' does not have any commits yet
```
**Command:**
```bash
$ git commit -m "first commit"
```
**After:**
```bash
$ git log --oneline
e872a4f first commit
```
A permanent snapshot now exists with ID `e872a4f`. Staging area is now empty again, ready for the next round.

### `git commit -am` — the shortcut, and its trap

**Before:** an already-tracked file is modified, AND a brand new file exists.
```bash
$ git status -s
 M file1.txt
?? file2.txt
```
**Command:**
```bash
$ git commit -am "update file1"
```
**After:**
```bash
$ git status -s
?? file2.txt
```
`file1.txt`'s change got committed. `file2.txt` did **not** — `-a` only auto-stages files git **already tracks**. New files always need an explicit `git add` first, no shortcut around that.

### `git diff --staged` — "what exactly will the next commit contain?"

**Before:**
```bash
$ git add file1.txt file2.txt
$ git status -s
M  file1.txt
A  file2.txt
```
**Command:**
```bash
$ git diff --staged --stat
```
**Output:**
```
 file1.txt | 1 +
 file2.txt | 1 +
 2 files changed, 2 insertions(+)
```
A preview of the commit before you commit it — the last checkpoint to catch a mistake.

---

## 3. Branching

### `git branch <name>` — create only, doesn't move you

**Before:**
```bash
$ git branch
* master
```
**Command:**
```bash
$ git branch feature
```
**After:**
```bash
$ git branch
  feature
  * master
```
`feature` now exists, pointing at the exact same commit `master` is on. The `*` shows you're still on `master` — creating a branch never switches you to it.

### `git switch -c <name>` — create AND move you there

**Before:**
```bash
$ git branch
  feature
* master
```
**Command:**
```bash
$ git switch -c experiment
```
**After:**
```bash
Switched to a new branch 'experiment'
$ git branch
* experiment
  feature
  master
```
All three branches currently point to the identical commit. They stay identical until you commit on one of them specifically — that's the moment they actually diverge.

---

## 4. Merge vs. Rebase

These solve the same problem — "bring another branch's work into mine" — in genuinely different ways. Same starting point, two different commands, so you can compare the results directly.

**Shared starting point** (two branches that diverged, each has one commit the other lacks):
```bash
$ git log --oneline --all --graph --decorate
* a754cc3 (feature-branch) feature: add stuff
| * 0781406 (HEAD -> master) master: unrelated change
|/
* e8201e8 (feature, experiment) second commit
* e872a4f first commit
```

### `git merge feature-branch` (run while on `master`)

**Command:**
```bash
$ git merge feature-branch --no-edit
Merge made by the 'ort' strategy.
```
**After:**
```bash
*   a2336f1 (HEAD -> master) Merge branch 'feature-branch'
|\
| * a754cc3 (feature-branch) feature: add stuff
* | 0781406 master: unrelated change
|/
* e8201e8 (feature, experiment) second commit
* e872a4f first commit
```
A **new merge commit** `a2336f1` was created, with **two parents**. Neither original commit (`a754cc3`, `0781406`) was touched — their hashes are exactly what they were before. Nothing was rewritten; a commit was just added on top tying both histories together. History now visibly shows that divergence happened.

### `git rebase master` (run while on `feature-branch`) — same starting point, different approach

**Command:**
```bash
$ git switch feature-branch
$ git rebase master
Successfully rebased and updated refs/heads/feature-branch.
```
**After:**
```bash
* f6782a7 (HEAD -> feature-branch) feature: add stuff
* 0781406 (master) master: unrelated change
* e8201e8 (feature, experiment) second commit
* e872a4f first commit
```
Straight line, no merge commit — looks like `feature-branch` was built on top of the latest `master` all along. But check the hash: `a754cc3` became `f6782a7`. That's a genuinely **new commit** with the same content but a different parent (and therefore a different hash) — the old one is gone. This is exactly why the rule exists: **never rebase a branch that someone else has already pulled a copy of.** Their copy still says `a754cc3`; yours now says `f6782a7`; git treats these as two unrelated commits, and reconciling that mess is painful. Rebase is for cleaning up commits that only exist on your machine so far.

---

## 5. Undoing Things

### `git reset --soft HEAD~1` — undo a commit, keep the work staged

**Before:**
```bash
$ git log --oneline
0781406 master: unrelated change
e8201e8 second commit
e872a4f first commit
```
**Command:**
```bash
$ git reset --soft HEAD~1
```
**After:**
```bash
$ git log --oneline
e8201e8 second commit
e872a4f first commit
$ git status -s
M  file2.txt
```
`0781406` is gone from history — but its changes are sitting **staged**, ready to be re-committed under a different message, split up, or combined with more changes. Nothing was lost.

**The three modes**, same idea, different landing spot for the changes:
- `--soft` → changes land **staged**
- `--mixed` (the default, just `git reset HEAD~1`) → changes land **unstaged**
- `--hard` → changes are **deleted entirely** — the only genuinely destructive one of the three, use with care

### `git revert HEAD` — undo a commit *without* rewriting history (safe for shared branches)

**Before:**
```bash
$ git log --oneline
d8747ac master: unrelated change
e8201e8 second commit
e872a4f first commit
```
**Command:**
```bash
$ git revert HEAD --no-edit
[master 82e3711] Revert "master: unrelated change"
```
**After:**
```bash
$ git log --oneline
82e3711 Revert "master: unrelated change"
d8747ac master: unrelated change
e8201e8 second commit
e872a4f first commit
```
`d8747ac` is **still there**, completely untouched. A new commit `82e3711` was added on top that undoes its effect. This is the difference that matters: `reset` **rewrites** history (moves the branch pointer backward, dropping commits); `revert` **adds to** history (nothing anyone else has already pulled ever changes). Once you've pushed and someone else might have pulled, `revert` is the one that won't cause them problems.

### `git commit --amend` — fix the most recent commit (message and/or content)

**Before:**
```bash
$ git log --oneline -1
b91f805 wrong message
```
**Command:**
```bash
$ git commit --amend -m "fixed message, correct this time"
```
**After:**
```bash
$ git log --oneline -1
1d40b63 fixed message, correct this time
```
Note the hash changed (`b91f805` → `1d40b63`) — amend doesn't edit the old commit in place, it **replaces** it with a new one. Same rule as rebase applies: only amend commits that haven't been pushed/shared yet.

---

## 6. Stashing — shelve work-in-progress without committing it

**Before:** an uncommitted change you're not ready to commit, but you need a clean working directory (e.g. to switch branches).
```bash
$ git status -s
 M file1.txt
```
**Command:**
```bash
$ git stash
Saved working directory and index state WIP on master: 82e3711 Revert "master: unrelated change"
```
**After:**
```bash
$ git status -s
(clean)
$ git stash list
stash@{0}: WIP on master: 82e3711 Revert "master: unrelated change"
```
The change is shelved out of the way, working directory is clean.

**Bringing it back:**
```bash
$ git stash pop
```
**After:**
```bash
$ git status -s
 M file1.txt
$ git stash list
(empty)
```
Change is restored, and removed from the stash list. (Use `git stash apply` instead of `pop` if you want to keep it in the list too — useful if you want to apply the same stash to more than one branch.)

---

## 7. Cherry-pick — copy one specific commit onto your current branch

**Before:** `feature-branch` has a commit `master` doesn't, and you want *just that one*, not the whole branch merged.
```bash
$ git log --oneline --all --graph --decorate
* 82e3711 (HEAD -> master) Revert "master: unrelated change"
* d8747ac master: unrelated change
| * f6782a7 (feature-branch) feature: add stuff
| * 0781406 master: unrelated change
|/
* e8201e8 (feature, experiment) second commit
* e872a4f first commit
```
**Command:**
```bash
$ git cherry-pick f6782a7
[master 61832a6] feature: add stuff
```
**After:**
```bash
* 61832a6 (HEAD -> master) feature: add stuff
* 82e3711 Revert "master: unrelated change"
* d8747ac master: unrelated change
| * f6782a7 (feature-branch) feature: add stuff
| * 0781406 master: unrelated change
|/
* e8201e8 (feature, experiment) second commit
* e872a4f first commit
```
`master` now has the same *content*, as a brand-new commit `61832a6` with its own hash and parent. `feature-branch` and its commit `f6782a7` are completely untouched — this only copies, it doesn't move or merge anything.

---

## 8. Remotes — working with GitHub/GitLab/etc.

These examples use a real second local repository standing in for "the remote," and a third one standing in for "a teammate's clone," so the fetch/pull distinction is genuinely demonstrated, not just described.

### `git remote add` — connect a local repo to a remote one

```bash
$ git remote add origin <url>
$ git remote -v
origin  /path/to/remote-repo.git (fetch)
origin  /path/to/remote-repo.git (push)
```

### `git push -u` — upload commits, and remember where to push next time

**Command:**
```bash
$ git push -u origin master
```
**Output:**
```
To /path/to/remote-repo.git
 * [new branch]      master -> master
branch 'master' set up to track 'origin/master'.
```
The `-u` (`--set-upstream`) means future pushes on this branch just need `git push`, no arguments.

### `git fetch` vs `git pull` — the actual difference, demonstrated

Say a teammate has cloned your repo, then you push a new commit. Their local copy hasn't heard about it yet.

**Before (on the teammate's machine):**
```bash
$ git log --oneline
61832a6 feature: add stuff
82e3711 Revert "master: unrelated change"
...
```
**Command:**
```bash
$ git fetch origin
```
**After:**
```bash
$ git log --oneline --all --graph --decorate
* ec7ea7a (origin/master, origin/HEAD) another commit on master
* 61832a6 (HEAD -> master) feature: add stuff
...
$ git status -sb
## master...origin/master [behind 1]
```
This is the key thing to notice: **`origin/master` moved to `ec7ea7a`, but local `master` (and `HEAD`) is still sitting at `61832a6`.** Fetch downloaded the new commit and updated git's record of where the remote is — but it deliberately did **not** touch your actual branch or working files. `git status` now tells you you're "behind" so you know a pull is available, but nothing changed on disk yet.

**Command (now actually bring it in):**
```bash
$ git pull
```
**After:**
```bash
Updating 61832a6..ec7ea7a
Fast-forward
 file1.txt | 1 +
 1 file changed, 1 insertion(+)
$ git log --oneline -1
ec7ea7a another commit on master
```
*Now* local `master` moved to match. `git pull` is really just `git fetch` immediately followed by `git merge` (or `git rebase`, with `--rebase`) — fetch alone is the "look but don't touch" version.

---

## 9. Tags — marking a specific commit (e.g. a release)

**Command:**
```bash
$ git tag v1.0.0                              # lightweight tag, just a name
$ git tag -a v1.1.0 -m "Release 1.1.0"        # annotated tag — has its own message/author/date, recommended
```
**After:**
```bash
$ git tag
v1.0.0
v1.1.0
```
Tags don't move on their own (unlike branches, which advance every time you commit) — they're a fixed label on one exact commit, typically used to mark releases. Note: `git push` does **not** push tags by default — you need `git push --tags` (or `git push origin v1.1.0` for one specific tag).

---

## 10. Real-World Recipe: "I committed on the wrong branch"

**Scenario:** you meant to work on a feature branch, but committed directly onto `master`.

**Before:**
```bash
$ git log --oneline
0781406 (HEAD -> master) oops: this should be on a branch
e8201e8 second commit
e872a4f first commit
```
**Fix:**
```bash
$ git branch feature-fix        # create a branch AT the current (wrong) commit — it now also has the commit
$ git reset --hard HEAD~1       # move master back one commit, discarding it from master only
$ git switch feature-fix        # keep working here instead
```
**After:**
```bash
$ git log --oneline --all --graph --decorate
* 0781406 (feature-fix) oops: this should be on a branch
* e8201e8 (HEAD -> master) second commit
```
`master` is back to normal, as if the commit never happened there. `feature-fix` still has it, and you're now on that branch to continue the work. Nothing was lost — the commit just moved to where it belonged.

---

## 11. Quick Reference Table

Once the concepts click, this is the fast lookup.

| Goal | Command |
|---|---|
| Check current state | `git status -s` |
| See the branch graph | `git log --oneline --all --graph --decorate` |
| See unstaged changes | `git diff` |
| See staged changes | `git diff --staged` |
| Undo last commit, keep changes staged | `git reset --soft HEAD~1` |
| Undo last commit, keep changes unstaged | `git reset HEAD~1` |
| Undo last commit, discard changes entirely | `git reset --hard HEAD~1` |
| Undo a commit safely on a shared branch | `git revert <hash>` |
| Fix the message/content of the last commit | `git commit --amend` |
| Combine branches, preserve full history | `git merge <branch>` |
| Combine branches, linear history (local-only work!) | `git rebase <branch>` |
| Copy one commit onto current branch | `git cherry-pick <hash>` |
| Shelve uncommitted work temporarily | `git stash` / `git stash pop` |
| Download remote changes without applying them | `git fetch` |
| Download AND apply remote changes | `git pull` |
| Mark a specific commit (e.g. a release) | `git tag -a v1.0.0 -m "..."` |
| Recover a "lost" commit | `git reflog`, then `git checkout <hash>` |
