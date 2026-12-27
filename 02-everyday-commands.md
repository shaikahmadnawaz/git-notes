# Everyday commands

## Recall

The daily loop is: edit, `git status`, `git diff`, `git add`, `git commit`.

A file is in one of these states:

| State | Meaning | Next step |
|---|---|---|
| Untracked | Git has never been told about it | `git add` or ignore it |
| Modified | Changed, but not staged | `git add` |
| Staged | Will be in the next commit | `git commit` |
| Unmodified | Same as the last commit | |

Settings have levels, and the closest one wins: `--local` (this repository), then `--global` (you), then `--system` (everyone on the machine).

`.gitignore` lists files Git should leave alone: build output, dependencies, logs, `.env`. Commit the `.gitignore` itself so that everyone gets it.

## Commands

```bash
# Once per machine
git config --global user.name "Asha Rao"
git config --global user.email asha@example.com
git config --global init.defaultBranch main
git config --list --show-origin     # every setting and the file it comes from

# The loop
git status -sb                # short status with the branch
git diff                      # changes not staged yet
git diff --staged             # what the next commit will contain
git add app.py                # stage a file
git add -p                    # choose which parts of a file to stage
git commit -m "fix: handle empty name"
git commit -am "message"      # stage tracked files and commit. New files are left out

# Files
git mv old.txt new.txt        # rename and stage
git rm old.log                # delete and stage
git rm --cached .env          # stop tracking, keep the file on disk
git restore --staged app.py   # unstage
git check-ignore -v app.log   # which rule ignores this file
```

`.gitignore` patterns:

| Pattern | Ignores |
|---|---|
| `*.log` | Every `.log` file, in any folder |
| `build/` | Any folder called `build` |
| `/build` | `build` in the top folder only |
| `!keep.log` | Nothing: it brings back a file that an earlier line ignored |
| `docs/**/*.pdf` | PDFs anywhere under `docs` |

A good commit message has a short first line that says what the commit does, such as "Fix login when the name is empty". If the reason is not obvious, leave a blank line and explain it below.

## Gotchas

- `.gitignore` has no effect on a file that is already tracked. Run `git rm --cached file` and commit.
- `git rm --cached` keeps your copy, but the file is deleted for everyone else when they pull.
- `git add` stages the file as it is at that moment. If you edit it again, add it again.
- `git add .` picks up everything, including secrets and large files. Look at `git status` before committing.
- `git diff` prints nothing when all changes are staged. Use `git diff --staged`.
- `!keep.log` does not work if the folder it is in is ignored, because Git never looks inside.
- Commits with the wrong email are not linked to your GitHub account. Check with `git config user.email`.

## Lab

Start a container and run the [setup](README.md#lab-machine) first.

```bash
git init -q /tmp/daily && cd /tmp/daily
printf 'one\ntwo\n' > app.txt
git status -s                             # ?? means untracked
git add app.txt
git status -s                             # A means added
echo three >> app.txt
git status -s                             # AM: staged, then changed again
git diff                                  # only the line "three"
git diff --staged                         # only "one" and "two"
git add app.txt && git commit -m "Add app"

printf '*.log\n!keep.log\nbuild/\n' > .gitignore
mkdir build && touch build/out.bin debug.log keep.log
git status -s                             # .gitignore and keep.log only
git check-ignore -v debug.log build/out.bin
git add . && git commit -qm "Ignore logs and build output"

echo PASSWORD=x > .env
git add .env && git commit -qm "Oops"
echo .env >> .gitignore
echo PASSWORD=y > .env
git status -s                             # .env still shows, because it is tracked
git rm --cached .env
git commit -qam "Stop tracking .env"
git status -s ; ls -A                     # clean, and .env is still on disk
```

The old password is still in the history. [Hooks, secrets and large files](11-hooks-secrets-large-files.md) covers that.

## Quiz

<details><summary>1. What is the difference between git diff and git diff --staged?</summary>

`git diff` compares your files with the staging area. `git diff --staged` compares the staging area with the last commit.
</details>

<details><summary>2. You added a file to .gitignore but Git still shows changes to it. Why?</summary>

It is already tracked. Run `git rm --cached file` and commit. From then on the ignore rule applies.
</details>

<details><summary>3. How do you commit only some of the changes in a file?</summary>

`git add -p`, then answer `y` or `n` for each part.
</details>

<details><summary>4. What does git commit -a leave out?</summary>

New files. It stages only changes and deletions in files Git already tracks.
</details>

<details><summary>5. How do you use a work email in one repository only?</summary>

Run `git config user.email you@work.com` inside it. The local setting beats the global one.
</details>

### What does it print?

```bash
git init -q demo && cd demo
echo one > a.txt
git add a.txt
echo two > a.txt
git commit -qm first
git show HEAD:a.txt
cat a.txt
```

<details><summary>Answer</summary>

```text
one
two
```

The commit contains what was staged. The second edit was never added, so it exists only in your folder.
</details>

---

[Previous: How Git works](01-how-git-works.md) · [Home](README.md) · [Next: Reading history](03-reading-history.md)
