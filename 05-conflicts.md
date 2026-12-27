# Conflicts

## Recall

A conflict means both sides changed the same lines (or lines next to each other), or one side edited a file the other deleted. Git cannot know which is right, so it stops and asks you.

Git marks the place in the file:

```text
<<<<<<< HEAD
port=9000
=======
port=8081
>>>>>>> feature
```

The top part is the branch you are on, and the bottom part is what you are merging in.

To finish:

1. `git status` lists the files under "Unmerged paths".
2. Edit each file to the final text you want and remove the three marker lines.
3. Run the tests.
4. `git add` each file, then `git merge --continue`.

At any point before that, `git merge --abort` puts everything back.

The same happens in rebase, cherry-pick, revert and stash. Rebase, cherry-pick and revert have their own `--continue` and `--abort`.

## Commands

```bash
git status                              # which files have conflicts
git diff                                # the conflicts themselves
git diff --name-only --diff-filter=U    # only the file names
git log --merge --oneline               # commits on both sides that touched them

git restore --ours file                 # take your side's whole file
git restore --theirs file               # take the other side's whole file
git restore --merge file                # put the markers back and start again
git add file                            # mark it as solved
git merge --continue
git merge --abort

git config --global merge.conflictStyle zdiff3   # show the original text too
git config --global rerere.enabled true          # remember how you solved a conflict
```

`zdiff3` adds a middle part with the text as it was before either side changed it. That usually makes the right answer much easier to see.

## Gotchas

- In a rebase, "ours" and "theirs" are the other way round. `--ours` is the branch you are rebasing onto, and `--theirs` is your own commit.
- `--ours` and `--theirs` take the whole file, including parts that had no conflict. You can lose good changes from the other side.
- `git add` marks a file as solved even if the markers are still in it. Check with `git diff --check` before adding.
- Often the right answer is both changes, not one of them. If you are not sure, ask the person who wrote the other side.
- Merge `main` into a long-running branch often. Ten small conflicts are easier than one big one.
- For lock files such as `package-lock.json`, do not edit the markers by hand. Take one side and run the install command again.

## Lab

Start a container and run the [setup](README.md#lab-machine) first.

```bash
git init -q /tmp/conflict && cd /tmp/conflict
printf 'name=shop\nport=8080\ndebug=false\n' > app.conf
git add . && git commit -qm "Add config"

git switch -qc feature
sed -i 's/8080/8081/' app.conf && git commit -qam "Use port 8081"
git switch -q main
sed -i 's/8080/9000/' app.conf && git commit -qam "Use port 9000"

git merge feature                         # CONFLICT
git status -s                             # UU: changed on both sides
cat app.conf
git merge --abort && git status -s        # as if nothing happened

git config merge.conflictStyle zdiff3
git merge feature
cat app.conf                              # now with the original 8080 in the middle
git diff --check                          # finds the leftover markers

printf 'name=shop\nport=9000\ndebug=false\n' > app.conf
git diff --check && git add app.conf
git merge --continue
git log --oneline --graph
```

## Quiz

<details><summary>1. What causes a merge conflict?</summary>

Both branches changed the same lines, or lines right next to each other, since they split. Editing a file that the other side deleted causes one too.
</details>

<details><summary>2. You started a merge and it is a mess. How do you get out?</summary>

`git merge --abort`. It puts the branch back as it was before the merge.
</details>

<details><summary>3. What do the parts between the markers mean?</summary>

From `<<<<<<<` to `=======` is the branch you are on. From `=======` to `>>>>>>>` is what is being merged in.
</details>

<details><summary>4. During a rebase, whose version is --ours?</summary>

The branch you are rebasing onto. Git goes to that branch first and then replays your commits on it, so your own changes are "theirs".
</details>

<details><summary>5. How do you end up with fewer conflicts?</summary>

Keep branches short, bring in `main` often, and keep pure formatting changes in their own commits.
</details>

### What does it print?

```bash
git init -q demo && cd demo
printf '%s\n' a b c d e > f && git add f && git commit -qm base
git switch -qc feature
sed -i 's/a/A/' f && git commit -qam top
git switch -q main
sed -i 's/e/E/' f && git commit -qam bottom
git merge feature > /dev/null && echo merged
tr -d '\n' < f
```

<details><summary>Answer</summary>

```text
merged
AbcdE
```

Both changed the same file, but the lines are far enough apart, so there is no conflict.
</details>

---

[Previous: Branches and merging](04-branches-and-merging.md) · [Home](README.md) · [Next: Remotes](06-remotes.md)
