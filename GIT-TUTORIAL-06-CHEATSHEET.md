# Git Cheatsheet

Quick reference for everything covered in tutorials 01–05. Not hands-on — look things up here,
go back to the matching tutorial if you need the "why" again.

---

## Setup

| Command | What it does | Use it when |
|---|---|---|
| `git config --global user.name "Name"` | Sets the name attached to your commits | Once per machine |
| `git config --global user.email "you@x.com"` | Sets the email attached to your commits | Once per machine |
| `git config --global --list` | Shows current config | Checking the above took effect |
| `git config --global alias.x "..."` | Makes `git x` a shortcut for a longer command | You type the same long command often |

---

## Checking state

| Command | What it does | Use it when |
|---|---|---|
| `git status` | Shows staged, unstaged, and untracked changes | Constantly. Your default "where am I" command |
| `git diff` | Shows unstaged changes, line by line | Before staging, to review what you're about to add |
| `git diff --staged` | Shows staged changes, line by line | Before committing, to review what you're about to commit |
| `git log --oneline` | One line per commit, newest first | Quick scan of history |
| `git log --oneline --graph --decorate --all` | Same, plus branch lines and labels | Understanding how branches relate |
| `git show <hash>` | Full details + diff of one commit | Inspecting a specific commit |
| `git show HEAD` / `HEAD~1` / `HEAD~2` | Same, using "commits back from here" instead of a hash | Don't have the hash handy |

---

## Staging & committing

| Command | What it does | Use it when |
|---|---|---|
| `git add <file>` | Stages a file (puts it in the "basket") | Ready to include this change in the next commit |
| `git add .` | Stages everything changed | Everything in the working dir is meant for this commit |
| `git commit -m "msg"` | Snapshots staged changes permanently | You've staged what you want and are ready to save it |
| `git commit -am "msg"` | Stages all *tracked, modified* files + commits, in one step | Skipping `add` for files git already tracks (won't pick up new files) |
| `git commit --amend -m "msg"` | Replaces the last commit's message | You made a typo in the last commit message |
| `git commit --amend --no-edit` | Adds currently staged changes to the last commit, message unchanged | Forgot a file in the last commit |
| `git rm <file>` | Deletes a file and stages the deletion | Removing a tracked file from the repo |

---

## Undoing (uncommitted work)

| Command | What it does | Use it when |
|---|---|---|
| `git restore <file>` | **Discards** unstaged edits, back to last commit | You want an edit gone, permanently |
| `git restore --staged <file>` | Unstages a file, keeps the edit | Staged something by mistake but still want the edit |
| `git stash` | Shelves all uncommitted changes, tree goes clean | Need a clean tree right now but aren't ready to commit |
| `git stash list` | Shows shelved stashes | Checking what you've stashed |
| `git stash pop` | Re-applies the most recent stash and removes it from the list | Ready to continue what you stashed |
| `git stash apply` | Re-applies the most recent stash, keeps it in the list | Want to apply the same stash more than once |

---

## Undoing (committed work)

| Command | What it does | Use it when |
|---|---|---|
| `git reset --soft HEAD~1` | Uncommits, keeps changes **staged** | Want to redo the commit immediately, message and all |
| `git reset HEAD~1` (default `--mixed`) | Uncommits, keeps changes **unstaged** | Want to undo the commit but keep editing before re-committing |
| `git reset --hard HEAD~1` | Uncommits **and discards the changes entirely** | Certain you want that commit's changes gone. ⚠️ Destructive |
| `git revert <hash>` | Adds a **new** commit that undoes an old one | Undoing something already pushed/shared — doesn't rewrite history |
| `git reflog` | Log of everywhere `HEAD` has pointed, even "lost" commits | Recovering from a bad `reset --hard` or anything that seems gone |

**Not pushed yet → `reset` freely. Already shared → `revert`.**

---

## Branching & merging

| Command | What it does | Use it when |
|---|---|---|
| `git branch` | Lists local branches | Checking what exists / which one you're on |
| `git branch <name>` | Creates a branch, doesn't switch to it | Setting up a branch to switch to later |
| `git switch <name>` | Switches to an existing branch | Moving your working files to another branch's state |
| `git switch -c <name>` | Creates + switches in one step | Starting new work on its own branch (the common case) |
| `git merge <name>` | Merges another branch into your current one | Bringing finished work from a branch into `master`/`main` |
| `git branch --merged` | Lists branches already merged into current | Finding branches safe to delete |
| `git branch -d <name>` | Deletes a branch (refuses if unmerged) | Cleaning up after a merge |
| `git branch -D <name>` | Force-deletes a branch, merged or not | Certain you don't need its commits. ⚠️ Destructive |

**Conflict markers**, seen after a conflicted `merge`, `rebase`, or `pull`:

```
<<<<<<< HEAD
your current branch's version
=======
the incoming version
>>>>>>> other-branch
```
Edit by hand, delete the markers, `git add` the file, then continue (`git commit` for a
merge, `git rebase --continue` for a rebase).

| Command | What it does | Use it when |
|---|---|---|
| `git merge --abort` | Cancels a conflicted merge, back to before | Mid-conflict, want out |

---

## Rebase & cherry-pick

| Command | What it does | Use it when |
|---|---|---|
| `git rebase <branch>` | Replays your commits on top of another branch | Want a straight-line history instead of a merge commit |
| `git rebase --abort` | Cancels a rebase, back to before | Mid-rebase, want out |
| `git rebase -i HEAD~N` | Interactively edit/squash/reorder/drop the last N commits | Cleaning up messy commits before sharing |
| `git rebase --continue` | Resumes a rebase after resolving a conflict | Just fixed a conflict mid-rebase |
| `git cherry-pick <hash>` | Copies one commit onto your current branch | Want a single commit from another branch, not the whole thing |

⚠️ Only rebase (or `--amend`, or `push --force`) commits nobody else has pulled yet.
Rewriting shared history breaks everyone else's copy.

Interactive rebase verbs:

| Word | Effect |
|---|---|
| `pick` | Keep commit as-is |
| `reword` | Keep commit, change its message |
| `squash` | Combine into the previous commit, keep both messages |
| `fixup` | Combine into the previous commit, discard this message |
| `drop` | Delete the commit entirely |

---

## Remotes

| Command | What it does | Use it when |
|---|---|---|
| `git remote add origin <url>` | Registers a remote named `origin` | Connecting a local repo to a server |
| `git remote -v` | Lists configured remotes | Checking what's connected |
| `git clone <url>` | Copies a remote repo locally, tracking set up automatically | Starting fresh from an existing remote |
| `git clone --bare <dir> <name>.git` | Makes a server-style repo (no working files) | Practicing remotes locally, no real server needed |
| `git push -u origin <branch>` | Pushes + links local branch to remote branch | First push of a new branch |
| `git push` | Pushes commits to the tracked remote branch | After committing, sharing your work |
| `git push origin --tags` | Pushes all tags | Tags don't push automatically — needed after tagging a release |
| `git fetch` | Downloads new commits, doesn't touch your branches | Checking what's new without merging it in yet |
| `git pull` | `fetch` + `merge` in one step | The normal way to catch up with a remote |
| `git branch -vv` | Shows tracking status per branch | Checking what each local branch is tracking, ahead/behind |
| `git branch -a` | Lists local + remote-tracking branches | Seeing everything, including branches you haven't checked out |

A **rejected push** means the remote has commits you don't have locally — `git pull`
first, resolve any conflict, then push again.

---

## Tags

| Command | What it does | Use it when |
|---|---|---|
| `git tag <name>` | Tags the current commit (`HEAD`) | Marking a release point |
| `git tag <name> <hash>` | Tags a specific older commit | Tagging something after the fact |
| `git tag` | Lists tags | Checking what's tagged |
| `git show <tag>` | Shows the tagged commit | Inspecting a release point |

---

## Searching history

| Command | What it does | Use it when |
|---|---|---|
| `git log -p -- <file>` | Shows the diff for each commit touching a file | Understanding how a file evolved |
| `git log --author="Name"` | Filters commits by author | Repo has multiple contributors, looking for one person's work |
| `git log --since="1 week ago"` | Filters commits by date | Looking for recent history |
| `git log --grep="text"` | Searches commit messages | Looking for the commit that did/mentioned something |
| `git blame <file>` | Shows which commit last touched each line | Finding out why a specific line exists |

---

## Ignoring files

| Thing | What it does | Use it when |
|---|---|---|
| `.gitignore` | Lists patterns git should never track | Build output, `node_modules/`, `.env` secrets, anything generated |

Only affects **untracked** files — adding a pattern after a file is already committed
does nothing. Removing an already-committed secret is a bigger job than `.gitignore`
alone; ask before it happens, not after.

---

## Decision cheatsheet

| I want to... | Use |
|---|---|
| See what's changed | `git status`, `git diff` |
| Save a snapshot | `git add` + `git commit` |
| Undo an edit I haven't committed | `git restore <file>` |
| Undo a commit, keep the work | `git reset HEAD~1` |
| Undo a commit, keep the work, staged | `git reset --soft HEAD~1` |
| Undo a commit completely | `git reset --hard HEAD~1` (careful) |
| Undo a commit that's already pushed | `git revert <hash>` |
| Get back something I "lost" | `git reflog` |
| Work on something without disturbing `master` | `git switch -c <name>` |
| Bring finished branch work into `master` | `git merge <name>` |
| Get a straight-line history instead of merge commits | `git rebase <branch>` |
| Clean up messy commits before sharing | `git rebase -i HEAD~N` |
| Grab just one commit from another branch | `git cherry-pick <hash>` |
| Pause uncommitted work to switch branches | `git stash` |
| Share my work | `git push` |
| Get others' work | `git pull` |
| Mark a release | `git tag` |
| Find out who wrote a line and why | `git blame` |

---

Back to the series: [01 Basics](GIT-TUTORIAL-01-BASICS.md) ·
[02 Branches](GIT-TUTORIAL-02-BRANCHES.md) ·
[03 Remotes](GIT-TUTORIAL-03-REMOTES.md) ·
[04 Rebase](GIT-TUTORIAL-04-REBASE.md) ·
[05 Undo & Toolkit](GIT-TUTORIAL-05-UNDO-AND-TOOLKIT.md)
