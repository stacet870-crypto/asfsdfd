# Git Tutorial 02 — Branches & Merging

Hands-on. Type every command yourself. Don't copy-paste blindly — read the output each time.

Time: ~30 minutes. When you finish, you can branch, merge, and resolve a conflict without panicking.

Same repo as before. Start from a clean `git status`.

---

## Before we start

```bash
git status
git log --oneline
```

Should be clean, sitting on `master`.

---

## Step 1 — What's a branch, really?

```bash
git branch
```

One branch, `master`, marked with `*` — you're on it.

A branch is just a movable label pointing at a commit. `HEAD` points at the branch you're on.
That's it — no copying, no folders. This is why git branches are instant and cheap.

---

## Step 2 — Make a branch

```bash
git branch feature-login
git branch
```

Two branches now, still `*` on `master` — creating a branch doesn't switch to it.

Switch:

```bash
git switch feature-login
git branch
```

`*` moved. Same files on disk (you haven't diverged yet), different label.

> Older tutorials use `git checkout feature-login` for this. `git switch` is the
> newer, clearer command — `checkout` also does other things (restoring files),
> which made it confusing. Both work; use `switch` for branches.

Shortcut for "create and switch" in one step:

```bash
git switch -c feature-signup
git branch
```

---

## Step 3 — Diverge

You're on `feature-signup`. Make a commit:

```bash
echo "signup form" > signup.txt
git add signup.txt
git commit -m "add signup form"
git log --oneline --graph --decorate --all
```

`--all` shows every branch, not just the current one. `feature-signup` is one commit
ahead of `master` and `feature-login`.

Go back:

```bash
git switch master
ls
```

`signup.txt` is gone from disk. Not deleted — it only exists on `feature-signup`.
Switch back and it reappears:

```bash
git switch feature-signup
ls
```

**This is the whole point of branches**: isolated work, switch between them freely,
nothing leaks until you merge.

---

## Step 4 — Merge (fast-forward)

`master` hasn't moved since you branched off it. Merge is trivial here:

```bash
git switch master
git merge feature-signup
git log --oneline --graph --decorate --all
```

Git says `Fast-forward`. No new commit was made — `master`'s label just slid forward
to match `feature-signup`. This only works when there's nothing on `master` to
combine with.

---

## Step 5 — Merge (real merge commit)

Now diverge both branches at once. On `master`:

```bash
echo "readme stuff" > readme-notes.txt
git add readme-notes.txt
git commit -m "add readme notes"
```

On `feature-login`:

```bash
git switch feature-login
echo "login form" > login.txt
git add login.txt
git commit -m "add login form"
```

Both branches now have a commit the other doesn't. Merge:

```bash
git switch master
git merge feature-login
git log --oneline --graph --decorate --all
```

This time git made a real **merge commit** — one commit with two parents, joining
both histories. The graph shows the branches coming back together.

```bash
ls
```

Both `readme-notes.txt` and `login.txt` are here. Merge combines file changes, not
just history.

---

## Step 6 — A conflict, on purpose

Conflicts happen when both branches changed the *same lines* of the *same file*.
Set one up:

```bash
git switch master
echo "master version" > shared.txt
git add shared.txt
git commit -m "shared.txt from master"

git switch -c feature-conflict
echo "feature version" > shared.txt
git add shared.txt
git commit -m "shared.txt from feature-conflict"
```

Now edit `shared.txt` differently back on `master` too, so both branches have changed
the same line since they split:

```bash
git switch master
echo "master version, edited again" > shared.txt
git commit -am "edit shared.txt on master"
```

Now merge:

```bash
git merge feature-conflict
git status
```

Git stops and tells you `shared.txt` is in conflict. Open it:

```bash
cat shared.txt
```

You'll see markers:

```
<<<<<<< HEAD
master version, edited again
=======
feature version
>>>>>>> feature-conflict
```

- Everything between `<<<<<<< HEAD` and `=======` is **your current branch's** version.
- Everything between `=======` and `>>>>>>> feature-conflict` is the **incoming** version.

---

## Step 7 — Resolve it

Edit the file by hand. Delete the markers, keep whatever content is correct
(one side, the other, both, or something new). For example, replace the whole
file with:

```bash
echo "resolved: combined content" > shared.txt
```

Tell git you're done:

```bash
git add shared.txt
git status
```

Staged and ready. Finish the merge like a normal commit:

```bash
git commit -m "merge feature-conflict, resolve shared.txt"
git log --oneline --graph --decorate --all
```

> Mid-conflict and want out? `git merge --abort` cancels the merge and puts
> everything back to how it was before you ran `git merge`.

---

## Step 8 — Delete a branch

Once merged, a branch's commits live on in history — the label is disposable:

```bash
git branch --merged
```

Lists branches already fully merged into your current branch — safe to delete:

```bash
git branch -d feature-login
git branch -d feature-signup
git branch -d feature-conflict
git branch
```

`-d` refuses to delete a branch with unmerged work (protects you from losing
commits). Force it with `-D` — only when you're sure you don't need those commits.

---

## What you learned

| Command | Meaning |
|---|---|
| `git branch` | List branches |
| `git branch <name>` | Create a branch (doesn't switch) |
| `git switch <name>` | Switch to a branch |
| `git switch -c <name>` | Create + switch in one step |
| `git merge <name>` | Merge a branch into the current one |
| `git branch --merged` | Branches safe to delete |
| `git branch -d <name>` | Delete a merged branch |
| `git merge --abort` | Bail out of a conflicted merge |
| `<<<<<<< ======= >>>>>>>` | Conflict markers: yours vs. incoming |

---

## Do it again without the tutorial

From a clean repo:

1. Create two branches off `master`, commit different files on each.
2. Merge the first one into `master` (should fast-forward).
3. Merge the second one into `master` (should make a merge commit).
4. Create a third branch, edit the same line of the same file on both it and `master`.
5. Merge, get a conflict, resolve it by hand, commit.
6. Delete all the merged branches.

If you got through without looking anything up — you've got branching and merging.

---

**Next:** remotes — pushing your history somewhere else, and pulling other people's.
