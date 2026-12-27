# Branches and merging

## Recall

You make a branch to work without touching `main`, then merge it back. How the merge looks depends on whether `main` moved in the meantime:

| Merge | When | Result |
|---|---|---|
| Fast-forward | `main` has no new commits | `main` moves forward to your last commit. No merge commit |
| Three-way | Both branches have new commits | A merge commit with two parents |

A three-way merge:

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature
    commit id: "F1"
    commit id: "F2"
    checkout main
    commit id: "C"
    merge feature id: "M"
```

It is called three-way because Git compares both ends with the commit where they split (here `B`), which is the merge base.

## Commands

```bash
git switch -c feature           # create a branch and move to it
git switch main                 # move to a branch
git switch -                    # back to the previous one
git branch -vv                  # local branches and what they track
git branch -a                   # remote ones too
git branch -m new-name          # rename the current branch

git merge feature               # merge feature into the branch you are on
git merge --no-ff feature       # always make a merge commit
git merge --ff-only feature     # refuse if it cannot fast-forward
git merge --squash feature      # stage all its changes as one. You commit after
git merge --abort               # stop a merge that has conflicts

git branch -d feature           # delete a merged branch
git branch -D feature           # delete it even if it is not merged
git branch --merged main        # branches that are safe to delete
git merge-base main feature     # the commit where they split
```

`git switch` and `git restore` are newer names for two jobs of `git checkout`. You will still see the old forms: `git checkout -b name` is `git switch -c name`, and `git checkout -- file` is `git restore file`.

## Gotchas

- `git merge feature` changes the branch you are on, not `feature`. Check with `git status` first.
- A new branch starts from where you are. To start from an up-to-date `main`, use `git fetch` and then `git switch -c feature origin/main`.
- Uncommitted changes come with you when you switch. If they would be overwritten, Git refuses. Commit or stash them.
- `git merge --squash` does not make a commit and does not record a merge, so `git branch -d` says the branch is not merged. Use `-D` when you are sure.
- `git branch -D` drops commits that exist nowhere else. You can still get them back with the [reflog](07-undoing-things.md).
- A merge without conflicts can still break the code: one branch renames a function while the other adds a call to the old name. Run the tests after merging.

## Lab

Start a container and run the [setup](README.md#lab-machine) first.

```bash
git init -q /tmp/branches && cd /tmp/branches
echo base > base.txt && git add . && git commit -qm "Base"

git switch -c fast                        # 1. fast-forward
echo a > a.txt && git add . && git commit -qm "Add a"
git switch main
git merge fast                            # says "Fast-forward"
git branch -d fast

git switch -qc feature                    # 2. three-way
echo b > b.txt && git add . && git commit -qm "Add b"
git switch -q main
echo c > c.txt && git add . && git commit -qm "Add c"
git merge --ff-only feature               # refused, main has moved
git merge feature -m "Merge feature"
git log --oneline --graph
git log -1 --format='parents: %p'         # two of them

git switch -qc messy                      # 3. squash
for i in 1 2 3; do echo $i >> d.txt; git add . ; git commit -qm "wip $i"; done
git switch -q main
git merge --squash messy
git commit -qm "Add d"
git log --oneline -3                      # one commit, no "wip"
git branch -d messy                       # refused, Git does not see it as merged
git branch -D messy
```

## Quiz

<details><summary>1. When does Git fast-forward?</summary>

When the branch you are on has no commits that the other one lacks. Git only has to move the name forward.
</details>

<details><summary>2. Why would you use --no-ff?</summary>

To keep a merge commit that shows these commits were one piece of work. The whole feature can then be reverted by reverting one commit.
</details>

<details><summary>3. What is the merge base?</summary>

The last commit both branches share. Git compares each side with it to see who changed what.
</details>

<details><summary>4. What is the difference between git branch -d and -D?</summary>

`-d` refuses if the branch has commits that are not merged. `-D` deletes it anyway.
</details>

<details><summary>5. What does git merge --squash do?</summary>

It puts all the branch's changes in the staging area as one change. You then make one normal commit, with no link to the branch.
</details>

### What does it print?

```bash
git init -q demo && cd demo
git commit -q --allow-empty -m base
git switch -qc feature
git commit -q --allow-empty -m f1
git switch -q main
git merge -q feature
git rev-list --count main
git rev-list --merges --count main
```

<details><summary>Answer</summary>

```text
2
0
```

`main` had not moved, so this was a fast-forward and there is no merge commit.
</details>

---

[Previous: Reading history](03-reading-history.md) · [Home](README.md) · [Next: Conflicts](05-conflicts.md)
