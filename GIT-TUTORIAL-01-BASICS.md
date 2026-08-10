# Git Tutorial 01 — Basics

Hands-on. Type every command yourself. Don't copy-paste blindly — read the output each time.

Time: ~30 minutes. When you finish, you can commit, look at history, and undo small mistakes.

Work in this repo (`github-commands`). Nothing here matters, break it freely.

---

## Before we start

Tell git who you are (once per machine):

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Check it worked:

```bash
git config --global --list
```

---

## Step 1 — Where am I?

```bash
git status
```

You should see something like `On branch master` and `nothing to commit, working tree clean`.

**Clean** means: what's on disk matches the last commit. Nothing pending.

Now look at history:

```bash
git log --oneline
```

One commit — `initial commit`. That's the whole story so far.

> **Remember these two.** You will run `git status` more than any other git command,
> probably a hundred times a day. When you're lost, run it.

---

## Step 2 — Make a change

Create a file:

```bash
echo "hello git" > notes.txt
```

Now:

```bash
git status
```

Git says `notes.txt` is **untracked** — it sees the file but isn't watching it yet.

Git ignores new files until you explicitly tell it to care. That's on purpose.

---

## Step 3 — Stage it

```bash
git add notes.txt
git status
```

Now it's under `Changes to be committed`. The file moved to the **staging area**.

**What is staging?** It's a shopping basket. You put things in the basket (`add`),
then you pay for the whole basket at once (`commit`). It lets you commit *some* of your
changes and leave the rest for later.

```
working dir  --git add-->  staging  --git commit-->  history
 (your edits)              (basket)                  (permanent)
```

---

## Step 4 — Commit it

```bash
git commit -m "add notes file"
```

Output tells you the branch, the short hash, and how many files changed.

```bash
git status     # clean again
git log --oneline
```

Two commits now. You just made a permanent snapshot.

**A commit is a snapshot of your whole project**, not just the file you changed.
Plus a message, an author, and a timestamp.

### Commit messages

Short, present tense, says *what changed*:

- ✅ `add notes file`
- ✅ `fix login redirect`
- ❌ `stuff`
- ❌ `asdf`

You will read your own messages in 6 months. Be kind to future you.

---

## Step 5 — Change an existing file

```bash
echo "second line" >> notes.txt
git status
```

Different wording this time: `modified: notes.txt` under **Changes not staged for commit**.

Git now tracks this file, so it reports edits instead of calling it untracked.

See exactly what changed:

```bash
git diff
```

`-` lines were removed, `+` lines were added. Press `q` to quit the viewer.

Commit it:

```bash
git add notes.txt
git commit -m "add second line to notes"
```

---

## Step 6 — The shortcut

For files git already tracks, you can skip `add`:

```bash
echo "third line" >> notes.txt
git commit -am "add third line"
```

`-a` = "stage all tracked files". It does **not** pick up new/untracked files —
those still need `git add`.

```bash
git log --oneline
```

Four commits.

---

## Step 7 — Look at history properly

```bash
git log --oneline --graph --decorate
```

- `--oneline` one commit per line
- `--graph` draws the branch lines
- `--decorate` shows branch names and tags

Newest is on top. `HEAD -> master` means "you are currently on master, at this commit".

Inspect a single commit:

```bash
git show HEAD
```

`HEAD` = the commit you're sitting on right now. `HEAD~1` = one before it. `HEAD~2` = two before.

```bash
git show HEAD~1
```

You can also use the short hash you saw in the log:

```bash
git show a1b2c3d      # use a real hash from YOUR log
```

---

## Step 8 — Undo #1: throw away an edit

Make a mess:

```bash
echo "OOPS I DID NOT MEAN THIS" >> notes.txt
git status
```

You haven't staged it. Throw it away:

```bash
git restore notes.txt
git status
```

Clean. The file is back to its last committed state.

> ⚠️ `git restore` **deletes your edit permanently**. It was never committed, so git
> can't get it back. Only use it when you're sure.

---

## Step 9 — Undo #2: unstage something

Stage a file by accident:

```bash
echo "oops" >> notes.txt
git add notes.txt
git status          # it's staged
```

Take it out of the basket, but keep the edit:

```bash
git restore --staged notes.txt
git status          # modified, but not staged
```

Now throw the edit away too:

```bash
git restore notes.txt
```

**The two undos:**

| Command | Effect |
|---|---|
| `git restore --staged <file>` | Unstage. Keeps your changes. Safe. |
| `git restore <file>` | Discard changes. **Destructive.** |

---

## Step 10 — Undo #3: fix the last commit

Commit something with a typo in the message:

```bash
echo "line four" >> notes.txt
git commit -am "add lien four"
```

Fix it:

```bash
git commit --amend -m "add line four"
git log --oneline
```

Still four... five commits — but the message is fixed. `--amend` *replaces* the last commit
instead of adding a new one.

Forgot to include a file? Same trick:

```bash
echo "extra" > extra.txt
git add extra.txt
git commit --amend --no-edit
```

`--no-edit` = keep the existing message.

> ⚠️ Only amend commits you haven't pushed yet. Amending rewrites history, and rewriting
> history that others already pulled causes trouble. We'll cover that later.

---

## Step 11 — Ignoring files

Some files should never be committed — `node_modules/`, build output, `.env` secrets.

Look at the existing ignore list:

```bash
cat .gitignore
```

Test it:

```bash
mkdir -p dist && echo "junk" > dist/build.js
git status
```

`dist/` doesn't appear — `.gitignore` already covers it. That's why `node_modules/`
(hundreds of megabytes) never shows up in `git status`.

Add your own rule:

```bash
echo "scratch.txt" >> .gitignore
echo "temp stuff" > scratch.txt
git status
```

`scratch.txt` is invisible to git now, but `.gitignore` itself shows as modified — commit that:

```bash
git commit -am "ignore scratch.txt"
```

> `.gitignore` only works on files git isn't tracking yet. If a file is already
> committed, adding it to `.gitignore` does nothing.

---

## Step 12 — Clean up

```bash
git rm notes.txt extra.txt
git status
git commit -m "remove practice files"
rm -f scratch.txt dist/build.js
```

`git rm` deletes the file *and* stages the deletion. (Plain `rm` works too — git notices,
you just have to `git add` the deletion yourself.)

---

## What you learned

| Command | Meaning |
|---|---|
| `git status` | What's going on right now |
| `git add <file>` | Stage a change |
| `git commit -m "msg"` | Snapshot the staged changes |
| `git commit -am "msg"` | Stage tracked files + commit |
| `git diff` | What changed but isn't staged |
| `git log --oneline --graph --decorate` | History |
| `git show HEAD` | Details of one commit |
| `git restore --staged <f>` | Unstage (safe) |
| `git restore <f>` | Discard edit (destructive) |
| `git commit --amend` | Fix the last commit |
| `git rm <f>` | Delete + stage the deletion |
| `.gitignore` | Files git should never track |

---

## Do it again without the tutorial

Prove it stuck. From a clean repo:

1. Create `practice.txt`, commit it.
2. Add two lines in separate commits.
3. Add a third line, then throw it away before committing.
4. Make a commit with a bad message, fix it with `--amend`.
5. Look at the history graph.
6. Delete the file and commit that.

If you got through without looking anything up — you have the basics.

---

**Next:** branches — working on two things at once without them colliding.
