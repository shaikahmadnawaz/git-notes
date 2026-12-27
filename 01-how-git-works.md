# How Git works

## Recall

Git saves snapshots of a folder. Each snapshot is a commit: the state of every tracked file, plus the author, the date, a message and the id of the commit before it (its parent).

A change passes through three places on your machine before it reaches anyone else:

```mermaid
flowchart LR
    W[Working folder] -- git add --> S[Staging area]
    S -- git commit --> R[Local repository]
    R -- git push --> O[Remote, such as GitHub]
```

| Word | Meaning |
|---|---|
| Repository | The `.git` folder. All the history is in it |
| Staging area (index) | What the next commit will contain |
| Commit | A snapshot with an id made from its content |
| Branch | A name that points to one commit, and moves when you commit |
| HEAD | Where you are now, usually a branch |
| Remote | Another copy of the repository. `origin` is the usual name |
| Tag | A name that points to one commit and does not move |

Git and GitHub are different things. Git is the program on your machine and works without a network. GitHub is a website that hosts Git repositories and adds pull requests, issues and access control.

Inside `.git`, a blob holds a file's content, a tree lists the files in a folder, and a commit points to one tree and to its parents. Each is named by a hash of its content, so changing anything gives a new id.

## Commands

```bash
git init                      # make this folder a repository
git log --oneline             # commits, newest first
git rev-parse HEAD            # full id of the current commit
git rev-parse --show-toplevel # top folder of this repository
git cat-file -p HEAD          # what a commit contains
git cat-file -p HEAD^{tree}   # the files in its snapshot
git ls-files                  # tracked files
```

Ways to name a commit:

| Name | Means |
|---|---|
| `a1b2c3d` | The start of its id |
| `main`, `v1.0` | Where that branch or tag points |
| `HEAD~1`, `HEAD~2` | One commit back, two back |
| `HEAD^2` | The second parent of a merge commit |
| `main@{1}` | Where `main` was one move ago, on this machine |

## Gotchas

- A commit is never edited. Amend and rebase make new commits with new ids and leave the old ones behind for a while.
- Deleting a branch deletes the name only. The commits stay until Git cleans up, usually weeks later.
- Checking out a commit or a tag gives "detached HEAD": you are not on a branch. New commits there are easy to lose, so run `git switch -c name` first.
- Git does not track empty folders. People add a file called `.gitkeep`, which is only a habit and not a Git feature.
- **Deleting `.git` deletes the history.** Your files stay, but commits that were never pushed are gone.

## Lab

Start a container and run the [setup](README.md#lab-machine) first.

```bash
git init /tmp/inside && cd /tmp/inside
ls .git
echo hello > a.txt
git add a.txt
git commit -m "first"

git cat-file -t HEAD                      # commit
git cat-file -p HEAD                      # tree, author, message
git cat-file -p 'HEAD^{tree}'             # one blob, a.txt
git cat-file -p HEAD:a.txt                # hello

cat .git/HEAD                             # HEAD points to a branch
cat .git/refs/heads/main                  # the branch is a file with one commit id

git branch feature                        # costs one small file
echo world >> a.txt
git commit -am "second"
git log --oneline --all --decorate        # main moved, feature did not

git switch --detach HEAD~1                # not on a branch now
cat .git/HEAD                             # a commit id instead of a branch
cat a.txt
git switch main
```

## Quiz

<details><summary>1. What is the difference between Git and GitHub?</summary>

Git is the version control program and runs on your machine. GitHub hosts Git repositories online and adds things like pull requests and permissions. GitLab and Bitbucket do the same job.
</details>

<details><summary>2. What is the staging area for?</summary>

It holds what the next commit will contain, so you can commit some of your changes and leave the rest for later.
</details>

<details><summary>3. What is a branch, really?</summary>

A name that points to one commit. Making one is quick because no files are copied.
</details>

<details><summary>4. What is HEAD?</summary>

A pointer to where you are, normally the current branch. If it points straight to a commit, that is a detached HEAD.
</details>

<details><summary>5. Does a commit store the changes or the whole project?</summary>

The whole project, as a snapshot. A file that did not change is not stored again. The diffs you see are worked out when you ask for them.
</details>

### What does it print?

```bash
git init -q demo && cd demo
git commit -q --allow-empty -m first
git branch feature
git commit -q --allow-empty -m second
git log --format=%s feature
cat .git/HEAD
```

<details><summary>Answer</summary>

```text
first
ref: refs/heads/main
```

`feature` still points to the first commit. Only the branch you are on moves when you commit.
</details>

---

[Home](README.md) · [Next: Everyday commands](02-everyday-commands.md)
