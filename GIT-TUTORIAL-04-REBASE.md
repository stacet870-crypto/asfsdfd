# Git Tutorial 04 — Rebase, Cherry-pick & Stash

Hands-on. Type every command yourself. Don't copy-paste blindly — read the output each time.

Time: ~30 minutes. When you finish, you can clean up commits before sharing them, grab a
single commit from another branch, and shelve work without committing it.

Same repo. Start clean.

---

## Before we start

```bash
git status
git log --oneline --all --graph
```

If you did tutorial 03, you may still have a `try-remote` branch or an `origin` remote
lying around — doesn't matter, ignore them.

---

## Step 1 — Rebase vs. merge

Set up two diverging branches like in tutorial 02:

```bash
git switch -c rebase-demo
echo "line A" > demo.txt
git add demo.txt
git commit -m "add line A"

git switch master
echo "unrelated master work" > master-work.txt
git add master-work.txt
git commit -m "master moves on"
```

`master` and `rebase-demo` have each gained a commit the other doesn't have.
Merging (tutorial 02) would make a merge commit joining them. Rebase instead
**replays** your branch's commits on top of the other:

```bash
git switch rebase-demo
git rebase master
git log --oneline --graph --all
```

No merge commit. `rebase-demo`'s commit now sits directly on top of `master`'s,
as if you'd branched off *after* master's latest work all along. History reads
as one straight line.

**Rule of thumb:** merge preserves what actually happened (two lines joining).
Rebase rewrites your branch to look like it happened later, for a cleaner line.
Both are correct — teams pick one convention, ask what yours uses.

> ⚠️ Never rebase a branch other people have already pulled — it rewrites commit
> hashes, so their history and yours will no longer match. Only rebase your own
> unpushed / not-yet-shared work.

Merge it in (fast-forward now, since it's a straight line):

```bash
git switch master
git merge rebase-demo
```

---

## Step 2 — Interactive rebase: clean up before sharing

Make three messy commits:

```bash
git switch -c cleanup-demo
echo "a" >> demo.txt && git commit -am "wip"
echo "b" >> demo.txt && git commit -am "wip again"
echo "c" >> demo.txt && git commit -am "actually finish the feature"
```

Three sloppy commits that should be one. Rewrite the last 3:

```bash
git rebase -i HEAD~3
```

An editor opens listing the 3 commits, oldest first, each prefixed `pick`. Change the
last two from `pick` to `squash` (or `s`):

```
pick <hash1> wip
squash <hash2> wip again
squash <hash3> actually finish the feature
```

Save and close. A second editor screen appears to write the combined commit message —
clear it out and write one clean message, e.g. `add demo feature`, save and close.

```bash
git log --oneline
```

Three commits became one. This is exactly why `wip` / `fix typo` / `oops` commits are
fine while you work — clean them up with `rebase -i` before anyone else sees them.

Other things you can do in that same editor screen:

| Word | Effect |
|---|---|
| `pick` | Keep commit as-is |
| `reword` | Keep commit, change its message |
| `squash` | Combine into the previous commit, keep both messages |
| `fixup` | Combine into the previous commit, discard this message |
| `drop` | Delete the commit entirely |

You can also reorder commits by reordering the lines.

> Mid-rebase and it's a mess? `git rebase --abort` puts everything back to before
> you started.

Merge it in:

```bash
git switch master
git merge cleanup-demo
```

---

## Step 3 — Cherry-pick: grab one commit

Sometimes you want a single commit from another branch, not the whole thing.

```bash
git switch -c bugfix-branch
echo "important fix" > fix.txt
git add fix.txt
git commit -m "fix critical bug"
echo "unrelated experiment" > experiment.txt
git add experiment.txt
git commit -m "try something risky"
```

You want the fix on `master` *without* the risky experiment:

```bash
git switch master
git log --oneline bugfix-branch
```

Copy the short hash next to `fix critical bug`, then:

```bash
git cherry-pick <that-hash>
git log --oneline
```

Just that one commit landed on `master`, as a brand-new commit with the same changes
and message. The risky experiment stayed behind on `bugfix-branch`.

---

## Step 4 — Stash: shelve work-in-progress

You're mid-edit and need to switch branches *right now* — but you're not ready to commit.

```bash
echo "half-finished thought" >> demo.txt
git status
```

Modified, uncommitted. Shelve it:

```bash
git stash
git status
```

Clean again — `demo.txt` is back to its last commit. The edit isn't gone, it's parked:

```bash
git stash list
```

Do whatever you needed to do on a clean tree, then bring it back:

```bash
git stash pop
git status
```

Your edit is back, unstaged, exactly where you left it. `pop` = apply the stash
and remove it from the list. Use `git stash apply` instead if you want to apply
it without removing it from the list (e.g. to apply the same stash to two branches).

Multiple things stashed at once are fine — `git stash list` shows them all,
newest first, and `git stash pop` always takes the most recent.

---

## What you learned

| Command | Meaning |
|---|---|
| `git rebase <branch>` | Replay your commits on top of another branch |
| `git rebase --abort` | Bail out of a rebase |
| `git rebase -i HEAD~N` | Edit/squash/reorder/drop the last N commits |
| `git cherry-pick <hash>` | Copy one commit onto your current branch |
| `git stash` | Shelve uncommitted changes |
| `git stash list` | See what's shelved |
| `git stash pop` | Restore the most recent stash and remove it |
| `git stash apply` | Restore without removing from the list |

---

## Do it again without the tutorial

1. Make two branches that diverge, rebase one onto the other, confirm a straight line.
2. Make 3 sloppy commits, squash them into 1 with `rebase -i`.
3. On a side branch, make 2 commits; cherry-pick just one onto `master`.
4. Start editing a file, stash it, switch branches, switch back, pop the stash.

If you got through without looking anything up — you've got rebase, cherry-pick, and stash.

---

**Next:** undoing things and the everyday toolkit — the last stop for 95% of what you'll
actually use.
