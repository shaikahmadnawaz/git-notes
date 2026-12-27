# Hooks, secrets and large files

## Recall

A hook is a script Git runs at a certain moment. If a `pre-` hook or `commit-msg` exits with a code other than 0, Git stops.

| Hook | Runs | Used for |
|---|---|---|
| `pre-commit` | Before the commit is made | Formatting, linting, looking for secrets |
| `commit-msg` | After you write the message | Checking its format |
| `pre-push` | Before a push | Tests |
| `pre-receive` | On the server | Rules nobody can skip |

If a secret was pushed, do these in order:

1. **Replace it.** Make a new key and switch off the old one. From the moment it was pushed, treat it as stolen.
2. Look at the logs of that service for use you do not recognise.
3. Remove it from the history if the repository needs it, with `git filter-repo`. Everyone has to clone again afterwards.
4. Stop it from happening again: `.gitignore`, a hook, and secret scanning on GitHub.

Deleting the file in a new commit is not enough. The old commit still has it.

Git keeps every version of every file, so a large file makes every clone slow for good, even after you delete it. GitHub refuses files over 100 MB. Git LFS stores large files elsewhere and keeps a small pointer in the repository.

## Commands

```bash
# Hooks
chmod +x .git/hooks/pre-commit            # a hook must be executable
git config core.hooksPath .githooks       # use hooks from a folder you can commit
git commit --no-verify                    # skip pre-commit and commit-msg

# Is a secret in the history?
git log --all --oneline -- .env           # was this file ever committed?
git log --all --oneline -S "AKIA"         # was this text ever committed?
git filter-repo --invert-paths --path .env     # remove a file from all history

# Large files
git count-objects -vH                     # size of the repository
git lfs install && git lfs track "*.psd"  # then commit .gitattributes

# Large repositories
git clone --depth 1 URL                   # last commit only, good for CI
git clone --filter=blob:none URL          # full history, file contents when needed
git sparse-checkout set services/api      # only some folders on disk

# Another repository inside yours
git submodule add URL libs/shared
git clone --recurse-submodules URL
git submodule update --init --recursive   # if you cloned without them

# Sign commits with your SSH key
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

Windows and Linux end lines differently. One line in a file called `.gitattributes` stops whole files from showing as changed:

```text
* text=auto eol=lf
```

`git filter-repo` and `git lfs` are separate installs.

## Gotchas

- Hooks in `.git/hooks` are not part of a clone. Put them in a folder such as `.githooks` and have each person run the `core.hooksPath` command, or use a tool like [pre-commit](https://pre-commit.com/).
- Anyone can skip a local hook with `--no-verify`. Run the same checks in CI.
- A secret removed from the history can still be in forks, in other people's clones and in old pull requests. That is why you replace it first.
- **`git filter-repo` rewrites every commit after the change.** Work in a fresh clone, keep a backup and agree on it with the team.
- Adding a file to LFS does not shrink old commits that already have it.
- A submodule points to one exact commit. It does not follow the other repository until you update it and commit that.
- With `--depth 1`, `git describe`, `git blame` and tools that need older commits give wrong or empty results. `git fetch --unshallow` gets the rest.

## Lab

Start a container and run the [setup](README.md#lab-machine) first.

```bash
git init -q /tmp/hooks && cd /tmp/hooks
mkdir .githooks
cat > .githooks/pre-commit <<'EOF'
#!/bin/bash
if git diff --cached | grep -qE '^\+.*AKIA[0-9A-Z]{16}'; then
  echo "This looks like a secret. Commit stopped." >&2
  exit 1
fi
EOF
cat > .githooks/commit-msg <<'EOF'
#!/bin/bash
if ! head -1 "$1" | grep -qE '^(feat|fix|docs|test|refactor|chore|ci)(\(.+\))?!?: .+'; then
  echo "Start the message with a type, such as 'fix: ...'" >&2
  exit 1
fi
EOF
chmod +x .githooks/*
git config core.hooksPath .githooks

git add . && git commit -m "add hooks"              # stopped by commit-msg
git commit -qm "chore: add hooks" && git log --oneline

echo "key=AKIA$(printf 'X%.0s' {1..16})" > app.conf
git add app.conf && git commit -m "feat: add config"        # stopped by pre-commit
git commit -q --no-verify -m "feat: add config"             # skipped, so it got in
git rm -q app.conf && git commit -q --no-verify -m "fix: remove key"
git log --all --oneline -S AKIAX                    # still in the history

apt-get install -y -qq git-filter-repo < /dev/null > /dev/null 2>&1
git filter-repo --force --invert-paths --path app.conf      # --force: this is not a fresh clone
git log --all --oneline -S AKIAX                    # nothing now
git log --oneline

git clone -q --depth 1 file:///tmp/hooks /tmp/shallow       # a small clone
git -C /tmp/shallow log --oneline
git -C /tmp/shallow config core.hooksPath || echo "no hooks in a new clone"
```

## Quiz

<details><summary>1. Someone pushed an AWS key to a public repository. What do you do first?</summary>

Switch off the key and make a new one. Bots find leaked keys within minutes. Cleaning the history comes later and does not make the old key safe again.
</details>

<details><summary>2. Why is deleting the file in a new commit not enough?</summary>

The earlier commit is still in the history and anyone can check it out. Removing it means rewriting the history with `git filter-repo`.
</details>

<details><summary>3. You wrote a pre-commit hook but your teammates do not have it. Why?</summary>

`.git/hooks` is not cloned. Commit the hooks in a normal folder and set `core.hooksPath`, or use the pre-commit tool. Run the same checks in CI for those who skip them.
</details>

<details><summary>4. The repository takes ten minutes to clone in CI. What can you do?</summary>

Use a shallow clone (`--depth 1`) or a partial one (`--filter=blob:none`). For the long term, find large files in the history and move them to LFS or to storage outside Git.
</details>

<details><summary>5. What is a submodule?</summary>

A link from your repository to one exact commit of another repository. Clone with `--recurse-submodules` to get its files.
</details>

### What does it print?

```bash
git init -q demo && cd demo
printf '#!/bin/sh\nexit 1\n' > .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
git commit -q --allow-empty -m one || echo stopped
git commit -q --allow-empty --no-verify -m two
git log --format=%s
```

<details><summary>Answer</summary>

```text
stopped
two
```

The hook stops the first commit. `--no-verify` skips it for the second.
</details>

---

[Previous: Pull requests and team work](10-pull-requests-and-teams.md) · [Home](README.md) · [Next: Practice](12-practice.md)
