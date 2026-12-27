# Reading history

## Recall

Most questions about old code have a matching command:

| Question | Command |
|---|---|
| What happened recently? | `git log --oneline` |
| What did this commit change? | `git show <commit>` |
| Who last changed this line? | `git blame file` |
| When was this text added or removed? | `git log -S "text"` |
| How did this file change over time? | `git log -p -- file` |
| Which commit broke it? | `git bisect` |

Two dots and three dots mean different things in `log` and `diff`:

| Command | Shows |
|---|---|
| `git log main..feature` | Commits on `feature` that are not on `main` |
| `git log main...feature` | Commits on one of them but not both |
| `git diff main..feature` | The difference between the two ends |
| `git diff main...feature` | What `feature` changed since it left `main`. A pull request shows this |

`git bisect` finds a bad commit by halving. You name one good and one bad commit, and Git picks one in the middle for you to test. For 1000 commits it takes about 10 tests.

## Commands

```bash
git log --oneline --graph --all           # every branch, drawn as a graph
git log -5 --stat                         # last five, with the files changed
git log --author=Asha --since="2 weeks ago"
git log --grep="login"                    # search the messages
git log -S "timeout=30" --oneline         # commits that added or removed this text
git log --follow -p -- app.py             # one file, including before a rename
git log -L 10,20:app.py                   # history of lines 10 to 20

git show a1b2c3d                          # one commit
git show a1b2c3d:app.py                   # a file as it was then
git blame -L 10,20 app.py                 # who last changed lines 10 to 20
git blame -w app.py                       # ignore changes in spacing
git shortlog -sn                          # commits per person
git grep "TODO"                           # search tracked files

git bisect start HEAD v1.0                # bad first, then good
git bisect run ./test.sh                  # test every step for you
git bisect reset                          # back to where you were
```

## Gotchas

- `git log` opens a pager. Press `q` to leave, `/` to search.
- `git blame` shows who last touched the line, and that may only be a formatting change. Follow it back with `git log -L` or `git log -S`.
- `git bisect start` takes the bad commit first. Swapping them is a common mistake.
- For `git bisect run`, exit code 0 means good, 125 means "cannot test, skip it", and other codes from 1 to 127 mean bad.
- Without `--follow`, the history of a renamed file stops at the rename.
- Put `--` before a path when a branch might have the same name: `git log -- test`.

## Lab

Start a container and run the [setup](README.md#lab-machine) first. Commit 7 of 10 puts a bug in `calc.sh`, and you will find it without reading the code.

```bash
git init -q /tmp/history && cd /tmp/history
printf '#!/bin/bash\necho $(( $1 + $2 ))\n' > calc.sh
chmod +x calc.sh
git add . && git commit -qm "Add calc" && git tag v1.0
for i in 2 3 4 5 6; do echo "note $i" >> notes.txt; git add . ; git commit -qm "Note $i"; done
sed -i 's/+/-/' calc.sh && git commit -qam "Tidy up calc"
for i in 8 9 10; do echo "note $i" >> notes.txt; git commit -qam "Note $i"; done

git log --oneline
./calc.sh 2 3                             # should be 5

printf '#!/bin/bash\n[ "$(./calc.sh 2 3)" = 5 ]\n' > /tmp/test.sh
chmod +x /tmp/test.sh
git bisect start HEAD v1.0
git bisect run /tmp/test.sh               # finds "Tidy up calc"
git bisect reset

git log --oneline -- calc.sh              # only the commits that touched it
git log -S '$1 + $2' --oneline            # added in one, removed in the other
git blame calc.sh
git show v1.0:calc.sh                     # the file before the bug
git diff v1.0 HEAD -- calc.sh
```

## Quiz

<details><summary>1. A line of code looks wrong. How do you find out why it was written?</summary>

`git blame` gives the last commit that changed it, and `git show` on that id shows the message and the rest of the change. If that commit only moved code around, search further back with `git log -S`.
</details>

<details><summary>2. How do you see the commits that are on your branch but not on main?</summary>

`git log main..HEAD --oneline`
</details>

<details><summary>3. Something worked in v1.0 and is broken now, 500 commits later. What do you do?</summary>

`git bisect start HEAD v1.0`, then test each commit Git picks and answer `git bisect good` or `git bisect bad`. It takes about 9 tests. With a test script, `git bisect run` does it alone.
</details>

<details><summary>4. How do you find the commit that deleted a function?</summary>

`git log -S "function_name"` lists the commits where the number of times that text appears changed. The newest one is the deletion.
</details>

### What does it print?

```bash
git init -q demo && cd demo
git commit -q --allow-empty -m base
git switch -qc feature
git commit -q --allow-empty -m f1
git switch -q main
git commit -q --allow-empty -m m1
git log --format=%s main..feature
git rev-list --count main...feature
```

<details><summary>Answer</summary>

```text
f1
2
```

Two dots give what `feature` has and `main` does not. Three dots count both sides, `f1` and `m1`.
</details>

---

[Previous: Everyday commands](02-everyday-commands.md) · [Home](README.md) · [Next: Branches and merging](04-branches-and-merging.md)
