# Pull requests and team work

## Recall

A pull request asks to merge one branch into another. It is a feature of GitHub, not of Git. GitLab calls it a merge request.

The usual flow: branch from `main`, commit, push, open a pull request, let the tests run and get a review, merge, delete the branch.

GitHub has three ways to merge one:

| Button | Result on `main` | Good when |
|---|---|---|
| Create a merge commit | All your commits, plus a merge commit | The single commits are worth keeping |
| Squash and merge | One new commit | The branch has many "wip" commits |
| Rebase and merge | Your commits again, in a line, with new ids | The commits are clean and you want no merge commit |

Ways teams use branches:

| Way | How | Suits |
|---|---|---|
| GitHub flow | Short branches from `main`, a pull request for each, release from `main` | Most web apps |
| Trunk-based | Everyone merges to `main` at least daily, unfinished work is behind feature flags | Teams with strong automatic tests |
| Git flow | Long-lived `main` and `develop`, plus feature, release and hotfix branches | Software with planned versions |
| Forks | You push to your own copy and open a pull request from there | Open source, where you have no write access |

## Commands

```bash
# A normal change
git fetch && git switch -c fix-login origin/main
git commit -am "fix: handle empty name"
git push -u origin fix-login
gh pr create --fill                       # GitHub's own command line tool

# Someone else's pull request, number 42
gh pr checkout 42
git fetch origin pull/42/head:pr-42       # the same without gh

# Keep a fork up to date
git remote add upstream https://github.com/original/repo.git
git fetch upstream
git switch main && git merge --ff-only upstream/main
git push origin main

# After the merge
git switch main && git pull
git branch -d fix-login && git fetch --prune
```

Many teams write commit messages as `type(scope): text`, a format called Conventional Commits. Tools can build the changelog and the next version number from them.

| Type | For | Version |
|---|---|---|
| `fix:` | A bug fix | Patch |
| `feat:` | A new feature | Minor |
| `feat!:` or a `BREAKING CHANGE:` footer | Something that breaks users | Major |
| `docs:`, `test:`, `refactor:`, `chore:`, `ci:` | Everything else | None |

Settings worth having on `main` (GitHub calls them branch protection or rulesets): require a pull request, require a review, require the tests to pass, and block force pushes.

Files GitHub looks for:

| File | Does |
|---|---|
| `.github/CODEOWNERS` | Asks the right people for a review, by path |
| `.github/pull_request_template.md` | Fills in the description of new pull requests |
| `CONTRIBUTING.md` | Tells people how to help |

`Fixes #12` in the description closes issue 12 when the pull request is merged into the default branch.

## Gotchas

- After "Squash and merge", `git branch -d` may say your branch is not merged, because `main` has a new commit instead of yours. Check that the pull request was merged, then use `-D`.
- Do not keep working on a branch after it was squash merged. The old commits will conflict with the squashed one. Start a new branch from `main`.
- When you fork or start a branch from an old `main`, the pull request can show conflicts straight away. Fetch first.
- Rebasing in the middle of a review makes it hard to see what changed since the last look. Add new commits, and clean up at the end if your team wants that.
- A `CODEOWNERS` review is only a request unless `main` is set to require it.
- Large pull requests get weak reviews. Split them: first the refactoring, then the change.

## Lab

Start a container and run the [setup](README.md#lab-machine) first. It goes through a fork without GitHub. The squash at the end is what the "Squash and merge" button does.

```bash
mkdir /tmp/team && cd /tmp/team
git init -q --bare original.git
git clone -q original.git maintainer && cd maintainer
echo v1 > app.txt && git add . && git commit -qm "feat: first version" && git push -q origin main
cd ..

git clone -q --bare original.git fork.git        # the "Fork" button
git clone -q fork.git me && cd me
git remote add upstream /tmp/team/original.git
git remote -v
git switch -qc fix-typo
echo fix > fix.txt && git add . && git commit -qm "wip"
echo done >> fix.txt && git commit -qam "wip 2"
git push -qu origin fix-typo

cd ../maintainer                                 # meanwhile, main moves
echo v2 >> app.txt && git commit -qam "feat: second version" && git push -q

cd ../me                                         # bring your branch up to date
git fetch -q upstream
git rebase upstream/main
git push --force-with-lease

cd ../maintainer                                 # review, then squash and merge
git fetch -q ../fork.git fix-typo:pr-1
git diff --stat main...pr-1
git merge --squash pr-1 && git commit -qm "fix: correct the typo (#1)" && git push -q
git log --oneline

cd ../me                                         # clean up
git switch -q main
git fetch -q upstream && git merge --ff-only upstream/main && git push -q origin main
git push -q origin --delete fix-typo
git branch -d fix-typo                           # refused, it was squashed
git branch -D fix-typo
git log --oneline
```

## Quiz

<details><summary>1. Merge commit, squash or rebase: when do you use each?</summary>

Squash when the branch is one change with untidy commits. Rebase when the commits are already clean and you want a straight history. A merge commit when you want to keep the commits and also see that they came in together.
</details>

<details><summary>2. How does trunk-based development differ from Git flow?</summary>

In trunk-based work everyone merges small changes to `main` at least once a day. Git flow keeps separate long-lived branches for development and releases, which suits planned versions but means bigger merges.
</details>

<details><summary>3. How do you stop people from pushing straight to main?</summary>

Turn on branch protection or a ruleset: require a pull request with a review and passing checks, and block force pushes.
</details>

<details><summary>4. How do you contribute to a repository you cannot push to?</summary>

Fork it, clone your fork, push a branch there and open a pull request to the original. Add the original as `upstream` to stay up to date.
</details>

<details><summary>5. What makes a pull request easy to review?</summary>

It is small, does one thing, explains why in the description and has passing tests. Refactoring goes in a separate one.
</details>

---

[Previous: Stash, tags and worktrees](09-stash-tags-worktrees.md) · [Home](README.md) · [Next: Hooks, secrets and large files](11-hooks-secrets-large-files.md)
