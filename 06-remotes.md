# Remotes

## Recall

A remote is a name for another copy of the repository. `git clone` sets one up and calls it `origin`.

`origin/main` is your local note of where `main` was on the remote the last time you talked to it. It is updated only when you fetch, pull or push.

| Command | Does |
|---|---|
| `git fetch` | Downloads new commits and updates `origin/*`. Your branches and files do not change |
| `git pull` | `git fetch`, then merges (or rebases) into the branch you are on |
| `git push` | Uploads your commits and moves the branch on the remote |

The upstream of a branch is the remote branch it is compared with. `git push -u` sets it, and after that plain `git push` and `git pull` know where to go.

When you work on a fork, `origin` is your fork and `upstream` is the usual name for the original repository.

## Commands

```bash
git clone git@github.com:owner/repo.git     # over SSH
git clone https://github.com/owner/repo.git # over HTTPS
git remote -v                               # names and addresses
git remote add upstream https://github.com/original/repo.git
git remote set-url origin git@github.com:owner/repo.git

git fetch --prune                           # update, and forget branches deleted there
git status -sb                              # ahead and behind, as of the last fetch
git log HEAD..origin/main --oneline         # what you would pull
git pull --rebase                           # put your commits on top of theirs
git pull --ff-only                          # refuse if a merge is needed

git push -u origin feature                  # first push of a branch
git push origin --delete feature            # delete it on the remote
git switch feature                          # start on a branch that is only on the remote

ssh -T git@github.com                       # test your SSH key with GitHub
```

SSH uses a key pair. Make one with `ssh-keygen -t ed25519`, then add the `.pub` file to your GitHub account. HTTPS needs a personal access token or a credential helper, because GitHub does not accept your account password for Git.

## Gotchas

- "Updates were rejected" means the remote has commits you do not have. Pull, solve any conflicts and push again. **Do not reach for `--force`:** it deletes the other person's commits from the remote.
- `git status` can say "up to date" when it is not. It compares with the last fetch and does not contact the remote.
- If both sides have new commits, a new Git install stops at `git pull` and asks you to choose. Set it once with `git config --global pull.rebase true` (or `false` to merge).
- "Permission denied (publickey)" means the server did not accept your key. Check that it is loaded (`ssh-add -l`) and added to the right account.
- Deleting a branch on the remote does not delete anyone's local copy, or their `origin/feature` until they run `git fetch --prune`.
- Never put a token in the address, as in `https://TOKEN@github.com/...`. It is saved as plain text in `.git/config`.

## Lab

Start a container and run the [setup](README.md#lab-machine) first. A folder on disk plays the part of GitHub, with two people using it.

```bash
mkdir /tmp/remote && cd /tmp/remote
git init -q --bare server.git             # a repository without working files
git clone -q server.git asha
git clone -q server.git ben

cd asha
echo hello > a.txt && git add . && git commit -qm "Add a"
git push -u origin main
cd ../ben && git pull -q && ls            # a.txt

echo ben > b.txt && git add . && git commit -qm "Add b" && git push -q
cd ../asha
git status -sb                            # looks up to date, but it is not
git fetch && git status -sb               # behind 1
git log HEAD..origin/main --oneline

echo asha > c.txt && git add . && git commit -qm "Add c"
git push                                  # rejected
git pull --rebase
git push
git log --oneline --graph                 # a straight line

git switch -qc feature && git push -qu origin feature
cd ../ben && git fetch -q && git branch -r
git push -q origin --delete feature
cd ../asha && git branch -r               # still lists origin/feature
git fetch --prune && git branch -r
```

## Quiz

<details><summary>1. What is the difference between git fetch and git pull?</summary>

`git fetch` only downloads. `git pull` fetches and then merges or rebases into your current branch.
</details>

<details><summary>2. Your push is rejected. What happened and what do you do?</summary>

Someone pushed before you, so the remote has commits you lack. `git pull --rebase`, solve conflicts if there are any, run the tests and push again.
</details>

<details><summary>3. What is origin/main?</summary>

Your machine's record of where `main` was on `origin` at the last fetch, pull or push. You do not commit on it.
</details>

<details><summary>4. What are origin and upstream when you work on a fork?</summary>

`origin` is your fork, where you push. `upstream` is the original repository, where you fetch updates from.
</details>

<details><summary>5. What does the -u in git push -u do?</summary>

It links your local branch to the remote one, so later you can type only `git push` or `git pull`.
</details>

### What does it print?

```bash
git init -q --bare s.git
git clone -q s.git a 2>/dev/null && cd a
git commit -q --allow-empty -m one
git push -q origin main
git commit -q --allow-empty -m two
git rev-list --count origin/main
git rev-list --count main
```

<details><summary>Answer</summary>

```text
1
2
```

`origin/main` moved when you pushed. The second commit is only on your machine.
</details>

---

[Previous: Conflicts](05-conflicts.md) · [Home](README.md) · [Next: Undoing things](07-undoing-things.md)
