# Git Tutorial 03 — Remotes

Hands-on. Type every command yourself. Don't copy-paste blindly — read the output each time.

Time: ~30 minutes. When you finish, you can push, pull, clone, and handle a rejected push.

No GitHub account needed — we'll fake a "remote" using a second folder on your own machine.
Git doesn't care whether a remote is on GitHub or next door; it's just another repo it can
talk to over a path or URL.

---

## Before we start

```bash
git status
git remote -v
```

Clean, and `git remote -v` prints nothing — this repo has no remote yet.

---

## Step 1 — Make a fake "GitHub"

A **bare repo** has no working files, just the `.git` history — exactly what a server like
GitHub hosts. Create one next to your project:

```bash
cd ..
git clone --bare git-practice git-practice-remote.git
cd git-practice
```

`git-practice-remote.git` is now standing in for "GitHub". Point your repo at it:

```bash
git remote add origin ../git-practice-remote.git
git remote -v
```

`origin` is just a nickname — the conventional one for "the main remote". You could call
it anything.

---

## Step 2 — Push

```bash
git push -u origin master
```

`-u` (`--set-upstream`) links your local `master` to `origin/master`, so future
`git push`/`git pull` on this branch don't need the remote and branch spelled out.

```bash
git branch -vv
```

Shows `master` tracking `origin/master`, in sync.

---

## Step 3 — Simulate a teammate

Clone the "remote" into a separate folder — this is what a teammate does to start working:

```bash
cd ..
git clone git-practice-remote.git teammate-clone
cd teammate-clone
git log --oneline
```

Same history. Make a change as the teammate:

```bash
echo "teammate was here" > teammate.txt
git add teammate.txt
git commit -m "add teammate note"
git push
```

No `-u` needed this time — `clone` already set up tracking automatically.

---

## Step 4 — Fetch vs. pull

Back in your original folder:

```bash
cd ../git-practice
git log --oneline
```

You don't see `teammate.txt` yet — your repo doesn't know anything happened until you ask.

```bash
git fetch
git log --oneline --all --graph
```

`fetch` downloads the teammate's commit and updates `origin/master`, but your local
`master` hasn't moved — look:

```bash
git log --oneline master
git log --oneline origin/master
```

Different. `fetch` is "check what's new" without touching your files. `origin/master`
is a **read-only bookmark** for "where the remote's master was, last time you checked".

Now actually bring it in:

```bash
git merge origin/master
git log --oneline
```

`teammate.txt` shows up. In practice you'll skip the two-step:

```bash
git pull
```

`pull` = `fetch` + `merge` in one command. You just did it manually so you'd know what
it's actually doing.

---

## Step 5 — A rejected push

Make a local commit *without* pulling first:

```bash
echo "my change" > mine.txt
git add mine.txt
git commit -m "add mine.txt"
```

Meanwhile, the teammate also commits and pushes:

```bash
cd ../teammate-clone
echo "another teammate change" > teammate2.txt
git add teammate2.txt
git commit -m "add second teammate file"
git push
```

Back in your folder, try to push:

```bash
cd ../git-practice
git push
```

Rejected — `origin` has commits you don't have. Git refuses to overwrite them.
This is the whole point of the check: it stops you from silently erasing someone
else's work.

Fix it the normal way:

```bash
git pull
git log --oneline --graph --all
```

Since both sides changed *different* files, git merges automatically — no conflict,
same as tutorial 02's fast-forward/merge cases. Now push:

```bash
git push
```

Goes through.

> If it *had* been the same lines of the same file, `git pull` would land you in the
> exact conflict-resolution flow from tutorial 02 — fix the file, `git add`, `git commit`.
> Remotes don't change how conflicts are resolved, only how you end up in one.

---

## Step 6 — Look at remote branches

```bash
git branch -a
```

Local branches in plain text, remote-tracking branches prefixed `remotes/origin/...`.
You can't `switch` directly onto one and start committing — checking one out gives you
a detached, read-only view. To work on it, branch off it:

```bash
git switch -c try-remote origin/master
git branch -vv
```

Tracks `origin/master` automatically since you branched straight off it.

---

## What you learned

| Command | Meaning |
|---|---|
| `git clone --bare <dir> <name>.git` | Make a server-style repo (no working files) |
| `git remote add origin <url>` | Register a remote named `origin` |
| `git push -u origin <branch>` | Push + set up tracking |
| `git clone <url>` | Copy a remote repo, tracking set up automatically |
| `git fetch` | Download new commits, don't touch your branches |
| `git pull` | `fetch` + `merge` |
| `git push` (rejected) | Remote has commits you don't — pull first |
| `git branch -vv` | Show tracking status per branch |
| `git branch -a` | List local + remote-tracking branches |

---

## Do it again without the tutorial

1. Make a bare repo, add it as `origin`, push `master`.
2. Clone it into a second folder to act as a teammate.
3. Commit on the teammate clone, push.
4. Back in the original, `fetch` and inspect `origin/master` before merging.
5. Commit locally without pulling, have the teammate push first, get a rejected push,
   resolve it, push successfully.

If you got through without looking anything up — you've got remotes.

---

## Clean up (optional)

These fake remotes are just folders — delete them when you're done:

```bash
cd ..
rm -rf git-practice-remote.git teammate-clone
cd git-practice
git remote remove origin
```

---

**Next:** rebasing and rewriting history — cleaning up commits before you share them.
