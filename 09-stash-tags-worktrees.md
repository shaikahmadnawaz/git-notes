# Stash, tags and worktrees

## Recall

A stash puts your uncommitted changes aside so that you have a clean folder. It is meant for minutes or hours. For anything longer, commit to a branch.

A tag marks a commit, most often a release. There are two kinds:

| Tag | Made with | Contains |
|---|---|---|
| Lightweight | `git tag v1.0` | Only a name |
| Annotated | `git tag -a v1.0 -m "..."` | Name, author, date and message. Use it for releases |

Releases usually follow semantic versioning, `MAJOR.MINOR.PATCH`: major for changes that break users, minor for new features, patch for fixes.

A worktree is a second folder on another branch of the same repository. It lets you fix something on `main` while your half-done work stays as it is, without cloning again.

## Commands

```bash
git stash push -m "half-done login"     # put changes aside, with a note
git stash -u                            # include untracked files
git stash list
git stash show -p stash@{0}             # what is in it
git stash pop                           # bring it back and delete the stash
git stash apply stash@{1}               # bring it back and keep the stash
git stash drop stash@{1}
git stash branch fix stash@{0}          # new branch from where you stashed

git tag -a v1.2.0 -m "Release 1.2.0"
git tag -a v1.1.1 a1b2c3d -m "..."      # tag an older commit
git tag -l "v1.*" --sort=-v:refname     # newest version first
git push origin v1.2.0                  # tags are not pushed by default
git push --follow-tags                  # push commits and their annotated tags
git push origin --delete v1.2.0         # delete it on the remote
git describe --tags                     # nearest tag, such as v1.2.0-3-ga1b2c3d

git worktree add ../hotfix main         # second folder, on main
git worktree list
git worktree remove ../hotfix
```

## Gotchas

- `git stash` leaves untracked files where they are. Add `-u`.
- If `git stash pop` has a conflict, the stash is not deleted. Solve it, then run `git stash drop`.
- Stashes are only on your machine and are never pushed.
- `git push` does not send tags. A release pipeline that waits for a tag will never start.
- Do not move a tag after pushing it. People who have the old one keep it, because `git fetch` does not replace it. Release a new version instead.
- Two worktrees cannot be on the same branch.
- If you delete a worktree folder by hand, run `git worktree prune` to clean up.

## Lab

Start a container and run the [setup](README.md#lab-machine) first.

```bash
git init -q /tmp/tools && cd /tmp/tools
echo 1 > app.txt && git add . && git commit -qm "First"

echo half-done >> app.txt && touch new.txt
git stash && git status -s                # new.txt is still here
git stash pop
git stash -u -m "with new file" && git status -s    # clean
git stash list
git stash pop && git status -s
git add . && git commit -qm "Second"

git tag quick
git tag -a v1.0.0 -m "Release 1.0.0"
git cat-file -t quick ; git cat-file -t v1.0.0      # commit, tag
echo 3 >> app.txt && git commit -qam "Third"
git describe                              # v1.0.0, one commit later

git tag v1.10.0 && git tag v1.9.0
git tag -l "v*"                           # 1.10 before 1.9, which is wrong
git tag -l "v*" --sort=v:refname

git init -q --bare /tmp/tools-server.git
git remote add origin /tmp/tools-server.git
git push -q origin main && git ls-remote --tags origin    # nothing
git push -q origin v1.0.0 && git ls-remote --tags origin

git switch -qc feature && echo wip >> app.txt
git worktree add ../tools-hotfix main
cat ../tools-hotfix/app.txt               # main, without "wip"
git -C ../tools-hotfix commit -q --allow-empty -m "Hotfix"
git worktree list
git worktree remove ../tools-hotfix
git log --oneline -1 main ; git status -s # hotfix is on main, your work is untouched
```

## Quiz

<details><summary>1. You are in the middle of something and must fix a bug on main. What are your options?</summary>

Stash the changes and switch, commit them as work in progress on your branch, or add a worktree on `main` and leave your folder alone.
</details>

<details><summary>2. What is the difference between git stash pop and git stash apply?</summary>

Both bring the changes back. `pop` then deletes the stash and `apply` keeps it.
</details>

<details><summary>3. What is the difference between a lightweight and an annotated tag?</summary>

A lightweight tag is only a name for a commit. An annotated tag is an object of its own with an author, a date and a message, and it can be signed.
</details>

<details><summary>4. You tagged a release but the pipeline did not start. Why?</summary>

The tag was probably not pushed. Run `git push origin <tag>`.
</details>

<details><summary>5. A library goes from 1.4.2 to 2.0.0. What does that tell you?</summary>

With semantic versioning, something in it breaks existing users. Read the release notes before upgrading.
</details>

### What does it print?

```bash
git init -q demo && cd demo
echo 1 > a && git add a && git commit -qm one
echo 2 > a ; echo new > b
git stash -q
cat a
ls
```

<details><summary>Answer</summary>

```text
1
a
b
```

The change to `a` was put aside. `b` is untracked, so it stayed.
</details>

---

[Previous: Rebase and cherry-pick](08-rebase-and-cherry-pick.md) · [Home](README.md) · [Next: Pull requests and team work](10-pull-requests-and-teams.md)
