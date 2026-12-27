# Rebase and cherry-pick

## Recall

Rebase takes the commits of your branch and makes them again on top of another commit. The changes are the same, but the ids are new.

Before, `feature` starts from `B`:

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature
    commit id: "F1"
    commit id: "F2"
    checkout main
    commit id: "C"
```

After `git rebase main`, it starts from `C`:

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    commit id: "C"
    branch feature
    commit id: "F1 (new)"
    commit id: "F2 (new)"
```

| | Merge | Rebase |
|---|---|---|
| History | Shows what really happened, with merge commits | A straight line |
| Commit ids | Kept | New ones |
| Conflicts | Solved once | May come up for each commit |
| Shared branch | Safe | Not safe |

The rule: do not rebase commits that other people have built on. They would keep the old commits, you would have new ones, and the two would meet again in a messy merge.

Interactive rebase (`-i`) lets you clean up your own commits before a review. Cherry-pick copies single commits onto the branch you are on, for example a fix from `main` to a release branch.

## Commands

```bash
git fetch && git rebase origin/main     # put your branch on top of the latest main
git rebase -i HEAD~4                    # edit the last four commits
git rebase --continue                   # after solving a conflict and git add
git rebase --skip                       # leave this commit out
git rebase --abort                      # back to how it was
git push --force-with-lease             # needed after rebasing a pushed branch

git commit --fixup a1b2c3d              # a fix that belongs in that earlier commit
git rebase -i --autosquash origin/main  # move the fixups to their places
git rebase --onto main old-base feature # move only the commits after old-base

git cherry-pick a1b2c3d                 # copy one commit
git cherry-pick a1b2c3d..e4f5a6b        # a range, without the first one
git cherry-pick -x a1b2c3d              # note the original id in the message
```

In the `-i` list, the oldest commit is at the top. Change the word in front:

| Word | Does |
|---|---|
| `pick` | Keep it |
| `reword` | Change its message |
| `edit` | Stop there so you can change it |
| `squash` | Join it to the one above, combine the messages |
| `fixup` | Join it to the one above, drop this message |
| `drop` | Remove it. Deleting the line does the same |

Move the lines to change the order.

## Gotchas

- Use `git push --force-with-lease`, not `--force`. It refuses if the remote has commits you have not fetched. If you or your editor just fetched, that check passes, so look at `git log HEAD..@{u}` first for commits that are not yours.
- Never force push to `main` or to a branch other people are using.
- Do not run `git pull` after a rebase when the push is rejected. It merges the old commits back in and you get everything twice.
- In a rebase, `--ours` is the branch you are moving onto. See [Conflicts](05-conflicts.md).
- The first commit in the list cannot be `squash` or `fixup`, because there is nothing above it to join.
- A cherry-picked commit has a new id, so `git log main..release` still lists it as different.
- If a rebase went wrong and is already finished, `git reset --hard ORIG_HEAD` takes you back. If you did a reset or merge since, find the place in `git reflog`.

## Lab

Start a container and run the [setup](README.md#lab-machine) first. The labs cannot open an editor, so `GIT_SEQUENCE_EDITOR` makes the changes to the `-i` list that you would normally type.

```bash
git init -q /tmp/rebase && cd /tmp/rebase
echo base > base.txt && git add . && git commit -qm "Base"
git switch -qc feature
for i in 1 2 3; do echo $i >> f.txt; git add . ; git commit -qm "wip $i"; done
git switch -q main && echo m > m.txt && git add . && git commit -qm "Main moved"

git switch -q feature
git log --oneline --graph --all           # two lines
git rebase main
git log --oneline --graph --all           # one line, new ids

GIT_SEQUENCE_EDITOR="sed -i '2,\$s/^pick/fixup/'" git rebase -i main
git commit -q --amend -m "Add f"
git log --oneline && cat f.txt            # three commits became one

echo x > g.txt && git add . && git commit -qm "Add g"
echo 4 >> f.txt && git commit -qa --fixup HEAD~1
git log --oneline -3                      # "fixup! Add f" at the top
GIT_SEQUENCE_EDITOR=true git rebase -i --autosquash main
git log --oneline && cat f.txt            # the fix is inside "Add f"

git switch -qc release main
git cherry-pick -x feature                # only the last commit, "Add g"
git log -1 && ls

git switch -q feature
git reset --hard main && git log --oneline     # say this was a mistake
git reset --hard ORIG_HEAD && git log --oneline
```

## Quiz

<details><summary>1. What is the difference between merge and rebase?</summary>

Merge joins two histories, with a merge commit when both have moved, and changes no existing commit. Rebase makes your commits again on top of the other branch, which gives a straight line and new ids.
</details>

<details><summary>2. When should you not rebase?</summary>

When other people have the commits, such as on `main` or a shared branch.
</details>

<details><summary>3. Why do you need to force push after a rebase?</summary>

The remote branch has the old commits and yours has new ones in their place, so it is no longer a simple step forward. `--force-with-lease` replaces them, but only if nobody else has pushed.
</details>

<details><summary>4. How do you turn five small commits into one before a review?</summary>

`git rebase -i HEAD~5`, keep `pick` on the first and put `squash` or `fixup` on the rest. `git reset --soft HEAD~5` and a new commit does the same.
</details>

<details><summary>5. A fix is on main and you need it in release-1.4, without the rest. How?</summary>

`git switch release-1.4`, then `git cherry-pick -x <commit>`.
</details>

### What does it print?

```bash
git init -q demo && cd demo
git commit -q --allow-empty -m base
git switch -qc feature
echo x > x && git add x && git commit -qm work
old=$(git rev-parse HEAD)
git switch -q main && git commit -q --allow-empty -m new
git switch -q feature && git rebase -q main
git log --format=%s
[ "$old" = "$(git rev-parse HEAD)" ] && echo same || echo different
```

<details><summary>Answer</summary>

```text
work
new
base
different
```

The commit has a new parent, so it is a new commit with a new id.
</details>

---

[Previous: Undoing things](07-undoing-things.md) · [Home](README.md) · [Next: Stash, tags and worktrees](09-stash-tags-worktrees.md)
