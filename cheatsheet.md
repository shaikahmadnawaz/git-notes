# Git cheatsheet

Each heading links to the full notes.

### [The idea](01-how-git-works.md)

Working folder → `git add` → staging area → `git commit` → local repository → `git push` → remote

A branch is a name for one commit · HEAD is where you are · `HEAD~1` is one commit back

### [Every day](02-everyday-commands.md)

```bash
git status -sb
git diff                 # not staged
git diff --staged        # staged
git add -p               # choose parts
git commit -m "message"
git rm --cached file     # stop tracking, keep the file
```

### [History](03-reading-history.md)

```bash
git log --oneline --graph --all
git log main..feature    # on feature, not on main
git log -S "text"        # when text was added or removed
git log -p -- file
git blame file
git bisect start BAD GOOD
```

### [Branches](04-branches-and-merging.md)

```bash
git switch -c feature origin/main
git merge feature        # into the branch you are on
git branch -d feature    # -D if it is not merged
```

### [Conflicts](05-conflicts.md)

Edit the file, remove the markers, `git add`, `git merge --continue`. To give up: `git merge --abort`.

In a rebase, "ours" is the branch you are moving onto.

### [Remotes](06-remotes.md)

```bash
git fetch --prune
git pull --rebase
git push -u origin feature
git push --force-with-lease     # after a rebase, on your own branch only
```

### [Undo](07-undoing-things.md)

| Situation | Command |
|---|---|
| Change in a file | `git restore file` |
| Staged by mistake | `git restore --staged file` |
| Last commit is wrong, not pushed | `git commit --amend` |
| Remove the last commit, keep the work | `git reset --soft HEAD~1` |
| Commit is pushed | `git revert <commit>` |
| Merge is pushed | `git revert -m 1 <merge>` |
| Lost a commit | `git reflog`, then `git branch name <commit>` |

`--soft` keeps changes staged · `--mixed` keeps them in the files · `--hard` deletes them

### [Rebase and cherry-pick](08-rebase-and-cherry-pick.md)

```bash
git rebase origin/main
git rebase -i HEAD~3     # pick, reword, squash, fixup, drop
git cherry-pick -x <commit>
```

Do not rebase commits that others have built on.

### [Stash, tags, worktrees](09-stash-tags-worktrees.md)

```bash
git stash -u ; git stash pop
git tag -a v1.0.0 -m "Release" ; git push origin v1.0.0
git worktree add ../hotfix main
```

### [Pull requests](10-pull-requests-and-teams.md)

Squash: one commit · Merge commit: keeps all of them · Rebase: a straight line with new ids

`fix:` patch · `feat:` minor · `feat!:` major

### [Hooks and secrets](11-hooks-secrets-large-files.md)

Leaked key: replace it first, clean the history after.

`git config core.hooksPath .githooks` · `git clone --depth 1 URL`
