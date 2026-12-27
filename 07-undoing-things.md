# Undoing things

## Recall

First ask one question: has anyone else got this commit? If it is pushed to a shared branch, add a new commit that undoes it (`git revert`). If it is only on your machine, you can rewrite it.

| You want to | Command |
|---|---|
| Throw away changes in a file | `git restore file` |
| Unstage a file, keep the changes | `git restore --staged file` |
| Fix the last commit or its message | `git commit --amend` |
| Undo the last commit, keep the changes | `git reset --soft HEAD~1` |
| Undo the last commit and its changes | `git reset --hard HEAD~1` |
| Undo a commit that is already pushed | `git revert <commit>` |
| Get one file back from an old commit | `git restore --source=<commit> file` |
| Get back a lost commit or branch | `git reflog`, then `git branch name <commit>` |

`git reset` moves the branch to another commit. The option decides what else changes:

| Option | Branch | Staging area | Your files |
|---|---|---|---|
| `--soft` | Moves | Kept | Kept |
| `--mixed` (the default) | Moves | Reset | Kept |
| `--hard` | Moves | Reset | **Reset. Uncommitted changes are lost** |

The reflog is a private list of every place HEAD has been. As long as something was committed, you can usually get it back. Entries stay for 90 days, or 30 if no branch leads to that commit any more.

## Commands

```bash
git restore .                           # throw away all changes that are not staged
git restore --staged --worktree app.py  # back to the last commit, staged or not
git clean -nd                           # list the untracked files that would be deleted
git clean -fd                           # delete them

git commit --amend                      # add what is staged, edit the message
git commit --amend --no-edit            # the same, keep the message

git revert a1b2c3d                      # new commit that does the opposite
git revert --no-edit HEAD~3..HEAD       # the last three commits, one revert each
git revert -m 1 <merge>                 # undo a merge, keeping the main side

git reflog                              # where HEAD has been
git reset --hard HEAD@{1}               # go back to before the last move
git reset --hard ORIG_HEAD              # undo the merge, rebase or reset you just did
git fsck --lost-found                   # find commits and files that nothing points to
```

## Gotchas

- **`git restore file`, `git reset --hard` and `git clean -fd` destroy work that was never committed.** The reflog does not help with that. Run `git stash -u` first if you are not sure.
- Something you staged and then lost may still be found with `git fsck --lost-found`. Something you never staged is gone.
- `git clean -fdx` also deletes ignored files, such as your `.env` and `node_modules`.
- Amending makes a new commit. If the old one was pushed, your next push is rejected.
- Reverting a merge undoes its changes, but Git still counts the branch as merged. Merging it again brings nothing back. Revert the revert instead.
- The reflog exists only on your machine. A fresh clone does not have your old entries.

## Lab

Start a container and run the [setup](README.md#lab-machine) first.

```bash
git init -q /tmp/undo && cd /tmp/undo
for i in 1 2 3; do echo "line $i" >> f.txt; git add . ; git commit -qm "Commit $i"; done

echo mess >> f.txt && git restore f.txt && cat f.txt      # the mess is gone

git reset --soft HEAD~1 && git status -s                  # "M ": staged
git commit -qm "Commit 3 again"
git reset HEAD~1 && git status -s                         # " M": not staged
git commit -qam "Commit 3 once more"
git reset --hard HEAD~1 && git status -s && cat f.txt     # line 3 is gone

git reflog                                                # but the commit is here
git reset --hard HEAD@{1} && cat f.txt                    # line 3 is back

touch forgot.txt && git add forgot.txt
git commit --amend --no-edit
git show --stat --oneline HEAD                            # both files in one commit

git revert --no-edit HEAD
git log --oneline && cat f.txt                            # undone, and the history shows it

git switch -qc work && echo w > w.txt && git add . && git commit -qm "Work"
git switch -q main && git branch -D work                  # oops
lost=$(git reflog --format='%h %gs' | grep 'commit: Work' | cut -d' ' -f1)
git branch work "$lost" && git log --oneline -1 work

touch junk && git clean -nd && git clean -fd
```

## Quiz

<details><summary>1. What is the difference between git reset and git revert?</summary>

`git reset` moves the branch back, so commits disappear from its history. `git revert` adds a new commit that does the opposite. On a shared branch use revert.
</details>

<details><summary>2. What do --soft, --mixed and --hard do?</summary>

All three move the branch. `--soft` stops there, so the changes stay staged. `--mixed` also clears the staging area. `--hard` also overwrites your files.
</details>

<details><summary>3. You ran git reset --hard and lost a commit. Can you get it back?</summary>

Yes. Find it in `git reflog` and run `git reset --hard <id>`. Changes that were never committed are a different story.
</details>

<details><summary>4. You committed a typo in the message and have not pushed. How do you fix it?</summary>

`git commit --amend -m "new message"`
</details>

<details><summary>5. A bad merge is already on main and others have pulled it. What now?</summary>

`git revert -m 1 <merge commit>` and push. `-m 1` keeps the first parent, which is `main`. To bring the feature back later, revert that revert.
</details>

### What does it print?

```bash
git init -q demo && cd demo
echo 1 > f && git add f && git commit -qm one
echo 2 > f && git commit -qam two
git reset -q --soft HEAD~1
git log --format=%s
cat f
git status -s
```

<details><summary>Answer</summary>

```text
one
2
M  f
```

The second commit is gone from the branch, but its change is still in your file and still staged.
</details>

---

[Previous: Remotes](06-remotes.md) · [Home](README.md) · [Next: Rebase and cherry-pick](08-rebase-and-cherry-pick.md)
