# Git Practice Guide

Practice repo. Nothing here goes to production — break it freely.
Goal: intermediate. Enough to handle 95% of real-world situations.

**Rule while practicing:** after every command, run `git status` and `git log --oneline --graph --all`.
Git makes sense when you can *see* what moved.

---

## 0. Mental model (read this once)

Git has 4 places your code can live:

```
working dir  →  staging (index)  →  local repo  →  remote (origin)
             git add            git commit     git push
```

A **commit** is a snapshot + a pointer to its parent. That's it.
A **branch** is just a sticky note pointing at a commit. Moving a branch is cheap.
`HEAD` = "where am I right now".

Almost every confusing git command is just *moving one of these pointers*.

---

## 1. Setup & inspection

| Command | What it does |
|---|---|
| `git init` | Make current folder a repo |
| `git clone <url>` | Copy a remote repo + its history |
| `git status` | What's changed / staged / untracked |
| `git log --oneline --graph --all --decorate` | The one log command worth memorizing |
| `git show <commit>` | Full diff of one commit |
| `git diff` | Unstaged changes |
| `git diff --staged` | Staged changes (what commit would contain) |
| `git config --global user.name "x"` | Identity |

**Practice:**
```bash
git log --oneline --graph --all
git show HEAD
```

---

## 2. The daily loop

```bash
git status
git add src/app/app.ts        # stage one file
git add .                     # stage everything
git add -p                    # stage HUNK BY HUNK — learn this, it's the pro move
git commit -m "message"
git commit -am "message"      # add tracked files + commit in one shot
git push
```

**`git add -p`** asks per-chunk: `y` yes, `n` no, `s` split smaller, `q` quit.
Use it to split messy work into clean commits.

**Practice:** edit two unrelated things in one file, then `git add -p` and make two separate commits.

---

## 3. Branching

```bash
git branch                    # list local
git branch -a                 # list local + remote
git switch -c feature/login   # create + move to it   (old: checkout -b)
git switch main               # move to existing      (old: checkout)
git branch -d feature/login   # delete (safe, refuses if unmerged)
git branch -D feature/login   # delete (force)
git branch -m new-name        # rename current branch
```

`switch`/`restore` are the modern split of the overloaded `checkout`. Use them.

**Practice:** make 3 branches off `main`, commit different things on each, look at the graph.

---

## 4. Merging vs Rebasing

**Merge** — keeps history as it happened, creates a merge commit.
```bash
git switch main
git merge feature/login
```

**Rebase** — replays your commits on top of another branch. Linear history, rewritten hashes.
```bash
git switch feature/login
git rebase main
```

```
merge:                       rebase:
  A---B---C main               A---B---C main
       \       \                        \
        D---E---M               	      D'---E' feature
```

**The only rule you need:** rebase your *own* unpushed branch. Never rebase a branch other people are working on.

**Practice:** create the same conflict twice — resolve once with merge, once with rebase. Compare the graphs.

---

## 5. Conflicts (the situation everyone fears)

```
<<<<<<< HEAD
your version
=======
their version
>>>>>>> feature/login
```

Steps:
1. Open the file, delete the markers, keep the code you want (often *both* sides).
2. `git add <file>` — that's how you say "resolved".
3. `git commit` (merge) or `git rebase --continue` (rebase).

Escape hatches:
```bash
git merge --abort
git rebase --abort
git checkout --ours <file>     # keep my side wholesale
git checkout --theirs <file>   # keep their side wholesale
```

**Practice:** two branches editing the same line of `README.md`. Merge. Resolve. Repeat until it's boring.

---

## 6. Undo — the table you'll actually reach for

| Situation | Command |
|---|---|
| Unstage a file (keep changes) | `git restore --staged <file>` |
| Throw away file changes | `git restore <file>` |
| Fix last commit message | `git commit --amend` |
| Add forgotten file to last commit | `git add f && git commit --amend --no-edit` |
| Undo last commit, keep changes staged | `git reset --soft HEAD~1` |
| Undo last commit, keep changes unstaged | `git reset HEAD~1` |
| Undo last commit, nuke changes | `git reset --hard HEAD~1` |
| Undo a *pushed* commit safely | `git revert <commit>` |
| I destroyed something, help | `git reflog` |

**`reset` rewrites history. `revert` makes a new commit that cancels an old one.**
Pushed → use `revert`. Local only → `reset` is fine.

**`git reflog` is the undo button for git itself.** It logs every place HEAD has been, even
"lost" commits. `git reflog` → find the hash → `git reset --hard <hash>`. Nothing is truly gone
for ~90 days.

**Practice:** `git reset --hard HEAD~3`, panic, then recover it with `reflog`. Do this on purpose.

---

## 7. Stash — "I need to switch branches right now"

```bash
git stash                  # shelve changes
git stash -u               # include untracked files
git stash list
git stash pop              # restore + remove from stash
git stash apply            # restore + keep in stash
git stash drop
```

**Practice:** start editing, get "urgent bug on main", stash, fix, come back, pop.

---

## 8. Remotes & GitHub

```bash
git remote -v
git remote add origin <url>
git push -u origin main            # -u links the branch, then plain `git push` works
git fetch                          # download remote changes, DON'T touch my files
git pull                           # fetch + merge
git pull --rebase                  # fetch + rebase (cleaner history)
git push --force-with-lease        # safe force push, aborts if someone else pushed
```

`fetch` = look. `pull` = look + apply. When confused, `fetch` first and inspect
`origin/main` before merging.

**Never `git push --force`. Always `--force-with-lease`** — it refuses if someone else pushed
in the meantime.

---

## 9. Pull Request flow (the actual job)

```bash
git switch main
git pull
git switch -c feature/thing
# ...work, commit...
git push -u origin feature/thing
gh pr create --fill                # or open the GitHub link it prints
# review comments come in
# ...more commits...
git push
gh pr merge --squash --delete-branch
git switch main && git pull
```

Squash vs merge commit: squash keeps `main` history clean (1 commit per PR). Most teams do this.

`gh` = GitHub CLI. Handy: `gh pr list`, `gh pr checkout 42`, `gh pr view --web`, `gh repo view`.

---

## 10. Surgical tools (intermediate badge)

```bash
git cherry-pick <commit>       # copy ONE commit onto current branch
git rebase -i HEAD~5           # rewrite last 5 commits interactively
git bisect start               # binary-search for the commit that broke it
git blame <file>               # who wrote each line, and in what commit
git tag -a v1.0 -m "release"   # mark a release
git clean -fd                  # delete untracked files/dirs (careful)
```

**Interactive rebase** (`rebase -i`) menu:
- `pick` keep it
- `reword` change the message
- `squash` fold into previous commit, combine messages
- `fixup` fold into previous, discard message
- `drop` delete the commit
- reorder the lines to reorder commits

This is how you turn 8 messy WIP commits into 2 clean ones before opening a PR.

**Bisect:**
```bash
git bisect start
git bisect bad                 # current is broken
git bisect good <old-hash>     # this one worked
# git checks out midpoints; you test and say `git bisect good` or `git bisect bad`
git bisect reset
```

---

## 11. Situations to practice on this repo

Run each one. Break things — it's a scratch repo.

1. **Clean commit split** — make 3 unrelated edits, use `git add -p` to ship 3 commits.
2. **Bad commit message** — commit, then `--amend` it.
3. **Forgot a file** — commit, then amend it in with `--no-edit`.
4. **Merge conflict** — two branches, same line, merge, resolve.
5. **Same conflict via rebase** — compare the resulting graph.
6. **Undo a pushed commit** — `revert` it, see the new commit.
7. **Nuke and recover** — `reset --hard HEAD~3`, then `reflog` your way back.
8. **Urgent switch** — mid-edit, `stash`, fix main, `pop`.
9. **Clean up before PR** — 5 junk commits → `rebase -i` → 1 commit.
10. **Cherry-pick** — commit on branch A, pull just that commit into branch B.
11. **Find the bug** — commit a break somewhere in the middle, find it with `bisect`.
12. **Full PR round-trip** — branch, push, `gh pr create`, squash-merge, delete branch, pull main.
13. **Force push safely** — rebase a pushed branch, `push --force-with-lease`.
14. **Detached HEAD** — `git checkout <old-hash>`, commit there, then recover it into a branch.

---

## 12. Cheat sheet — "what do I type?"

| I want to... | Command |
|---|---|
| See what's going on | `git status` |
| See history visually | `git log --oneline --graph --all` |
| Start work | `git switch -c feature/x` |
| Save work | `git add -p && git commit` |
| Share work | `git push -u origin feature/x` |
| Get others' work | `git pull --rebase` |
| Move one commit | `git cherry-pick <hash>` |
| Clean up my commits | `git rebase -i HEAD~N` |
| Undo local mistake | `git reset --soft HEAD~1` |
| Undo public mistake | `git revert <hash>` |
| I broke everything | `git reflog` |
| Park work temporarily | `git stash` |

---

## Aliases worth setting

```bash
git config --global alias.lg "log --oneline --graph --all --decorate"
git config --global alias.st status
git config --global alias.co switch
git config --global alias.last "log -1 --stat"
git config --global alias.unstage "restore --staged"
```

---

## Skipped on purpose

`submodules`, `worktree`, `filter-repo`, `sparse-checkout`, `hooks`, `LFS`.
Not intermediate-level. Add them when a real project forces you to.
