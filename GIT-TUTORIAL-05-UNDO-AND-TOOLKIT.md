# Git Tutorial 05 — Undoing Things & Everyday Toolkit

Hands-on. Type every command yourself. Don't copy-paste blindly — read the output each time.

Time: ~30 minutes. Last one in the series. When you finish, you can undo almost any
mistake, tag a release, and dig through history to find what you need.

Same repo. Start clean.

---

## Before we start

```bash
git status
git log --oneline
```

---

## Step 1 — `reset`: move the branch pointer

Make three quick commits:

```bash
echo "1" > seq.txt && git add seq.txt && git commit -m "seq 1"
echo "2" >> seq.txt && git commit -am "seq 2"
echo "3" >> seq.txt && git commit -am "seq 3"
git log --oneline
```

`reset` moves your branch label to an earlier commit. Three flavors, from safest to most
destructive:

```bash
git reset --soft HEAD~1
git status
```

`--soft`: branch moves back one commit, but the change from "seq 3" is sitting **staged**,
ready to re-commit differently. Nothing lost.

```bash
git reset HEAD~1
git status
```

Wait — you're already one back. Let's redo the commit first so the demo makes sense:

```bash
git commit -am "seq 3"
git reset HEAD~1
git status
```

`--mixed` (the default, no flag needed): branch moves back, change is **unstaged** but
still on disk. This is the one you reach for most — "undo the commit, keep the edit,
let me redo it properly."

```bash
git reset --hard HEAD~1
git status
cat seq.txt
```

Wait — same issue, you already reset. To see `--hard` properly, commit again first:

```bash
git commit -am "seq 3"
git reset --hard HEAD~1
git status
cat seq.txt
```

`--hard`: branch moves back **and** the file on disk reverts too. The "seq 3" edit is
gone completely — not staged, not on disk, nowhere.

| Flag | Branch pointer | Staging area | Working files |
|---|---|---|---|
| `--soft` | moves | keeps old state (staged) | untouched |
| (default / `--mixed`) | moves | cleared | untouched (edit still there, unstaged) |
| `--hard` | moves | cleared | **reverted — edit is gone** |

> ⚠️ `--hard` is the most destructive command in this whole series. Double-check
> `git status` and `git log` before running it. Never `--hard` reset a branch
> that's already been pushed and pulled by someone else — see reflog below for
> your safety net if you do this to yourself.

---

## Step 2 — `revert`: undo by adding a new commit

`reset` rewrites history — fine for commits nobody else has seen. Once you've pushed
and shared a commit, don't rewrite it; add a commit that undoes it instead:

```bash
git commit -am "seq 3, for real this time"
git log --oneline
git revert HEAD
git log --oneline
cat seq.txt
```

`revert` made a **new** commit that undoes the previous one's changes. History stays
intact and honest — anyone who already pulled the bad commit just pulls the revert too,
no rewriting, no conflict with their copy.

**Rule of thumb:** not pushed yet → `reset` freely. Already pushed / shared → `revert`.

---

## Step 3 — `reflog`: your safety net

You just deleted "seq 3" with `--hard` back in Step 1. It feels gone. It isn't — git
keeps a private log of everywhere `HEAD` has pointed, even commits no branch points to
anymore:

```bash
git reflog
```

Every commit, checkout, reset, rebase, merge you've done in this repo, newest first,
each with its hash. Find the `commit: seq 3` entry from before you reset it away —
copy its hash:

```bash
git show <that-hash>
```

There it is — the "lost" commit, fully intact. Recover it:

```bash
git cherry-pick <that-hash>
```

(You already know `cherry-pick` from tutorial 04.) Or, to just move your branch back
to that point entirely: `git reset --hard <that-hash>`.

**This is the command to remember when you think you've destroyed something.**
`git reflog` almost always has it — entries expire after ~90 days by default, but
for "I just did something dumb 5 minutes ago," it's always there.

---

## Step 4 — Tags: marking a release

Branches move. Tags don't — a tag is a permanent name for one exact commit, typically
used for releases (`v1.0.0`).

```bash
git tag v1.0.0
git tag
git show v1.0.0
```

Points at your current `HEAD`. Tag an older commit by hash:

```bash
git log --oneline
git tag v0.9.0 <some-earlier-hash>
```

Tags don't push automatically — say so explicitly:

```bash
git push origin v1.0.0
# or push all tags at once:
git push origin --tags
```

(Skip the push if you don't have a remote configured — see tutorial 03 to set one up.)

---

## Step 5 — Finding things in history

You've been reading `git log --oneline` all series. A few more that earn their keep:

```bash
git log --oneline -p -- seq.txt
```

`-p` shows the actual diff for each commit, `-- <path>` restricts to one file.
Press `q` to quit the pager.

```bash
git log --oneline --author="$(git config user.name)"
```

Filter by author — useful on a repo with more than one contributor.

```bash
git log --oneline --since="1 week ago"
```

Filter by date. `--since` and `--until` both take human phrases like this.

```bash
git blame seq.txt
```

Line-by-line: which commit last touched each line, and who. The first place to look
when you find a weird line and want to know why it's there.

```bash
git log --all --oneline --grep="seq"
```

Search commit *messages* for a string.

---

## Step 6 — Two habits worth building now

**Write good `.gitignore` entries before you need them**, not after you accidentally
commit a secret. If you ever do commit something sensitive: changing `.gitignore`
afterward does nothing (tutorial 01) — the file's already in history, and getting it
out cleanly is a bigger topic than this series covers. Ask before it happens, not after.

**A short alias pays for itself fast.** Optional, but common:

```bash
git config --global alias.st status
git config --global alias.co switch
git config --global alias.lg "log --oneline --graph --decorate --all"
git st
git lg
```

Now `git lg` is the "show me everything" command from tutorials 02–04 in three letters.

---

## What you learned

| Command | Meaning |
|---|---|
| `git reset --soft HEAD~1` | Undo commit, keep changes staged |
| `git reset HEAD~1` | Undo commit, keep changes unstaged (default) |
| `git reset --hard HEAD~1` | Undo commit, **discard changes entirely** |
| `git revert <hash>` | Undo a commit by adding a new one (safe for shared history) |
| `git reflog` | Every place `HEAD` has been — recovers "lost" commits |
| `git tag <name>` | Permanent name for one commit |
| `git push origin --tags` | Push tags (not automatic) |
| `git log -p -- <file>` | Show diffs per commit for one file |
| `git log --author=... / --since=...` | Filter history |
| `git blame <file>` | Who last touched each line, and in what commit |
| `git config --global alias.x "..."` | Shortcut for a long command |

---

## Do it again without the tutorial

1. Make 3 commits, undo the last one 3 ways (`--soft`, default, `--hard`), understand
   the difference each time by checking `git status` and the file contents.
2. Commit something, `revert` it, confirm history has both commits.
3. `--hard` reset away a commit, find it again with `reflog`, bring it back.
4. Tag a commit, list tags, show one.
5. Use `git blame` on a file you've edited across this series to see the trail.

If you got through without looking anything up — you're done with this series.

---

## Where this leaves you

Series recap:

1. **Basics** — status, add, commit, diff, log, restore, amend, `.gitignore`
2. **Branches** — branch, switch, merge, conflicts
3. **Remotes** — push, pull, fetch, clone, rejected pushes
4. **Rebase & toolkit** — rebase, interactive rebase, cherry-pick, stash
5. **Undo & everyday tools** — reset, revert, reflog, tags, log/blame, aliases

That's genuinely most of what comes up day to day. What's deliberately **not** covered,
because you'll rarely need it and can look it up the one time you do: submodules,
worktrees, hooks, bisect, filter-branch/history-rewriting-at-scale, and GUI clients.
If one of those shows up, you now have enough fundamentals to understand its docs.

**Reference:** [GIT-TUTORIAL-06-CHEATSHEET.md](GIT-TUTORIAL-06-CHEATSHEET.md) — every
command from this series in one place, grouped by topic, for when you just need to
look something up.
