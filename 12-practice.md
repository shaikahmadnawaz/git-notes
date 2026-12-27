# Practice

Ten situations that come up at work and in interviews. Each one builds a small broken repository for you. Fix it, compare with "Done when", and then open the solution. There is often more than one right way.

Start one container, run the [setup](README.md#lab-machine), and do as many as you like in it. Every task uses its own folder.

## On your machine

### 1. Wrong branch

You made two commits on `main` that belong on a new branch called `feature`. Nothing is pushed.

```bash
git init -q /tmp/p1 && cd /tmp/p1
git commit -q --allow-empty -m "Base"
echo a > a.txt && git add . && git commit -qm "Feature part 1"
echo b > b.txt && git add . && git commit -qm "Feature part 2"
```

Done when `main` has one commit and `feature` has three.

<details><summary>Solution</summary>

```bash
git branch feature
git reset --hard HEAD~2
git switch feature
```

The new branch keeps the commits, so moving `main` back loses nothing.
</details>

### 2. Forgotten file

You committed the code but forgot the test, and the message has a typo. Nothing is pushed.

```bash
git init -q /tmp/p2 && cd /tmp/p2
git commit -q --allow-empty -m "Base"
echo code > app.py && git add . && git commit -qm "Add lgoin"
echo test > test_app.py
```

Done when there are two commits, the last one is called "Add login", and it has both files.

<details><summary>Solution</summary>

```bash
git add test_app.py
git commit --amend -m "Add login"
```
</details>

### 3. Too many small commits

Turn the three "wip" commits into one called "Add report".

```bash
git init -q /tmp/p3 && cd /tmp/p3
git commit -q --allow-empty -m "Base"
for i in 1 2 3; do echo "$i" >> report.txt; git add . ; git commit -qm "wip $i"; done
```

Done when `git log --oneline` shows two commits and `report.txt` still has three lines.

<details><summary>Solution</summary>

```bash
git reset --soft HEAD~3
git commit -m "Add report"
```

`git rebase -i HEAD~3` with `fixup` on the last two, and then an amend for the message, gives the same result.
</details>

### 4. Deleted branch

Someone deleted `payments` before it was merged. Bring it back.

```bash
git init -q /tmp/p4 && cd /tmp/p4
git commit -q --allow-empty -m "Base"
git switch -qc payments
echo pay > pay.txt && git add . && git commit -qm "Add payments"
git switch -q main && git branch -qD payments
```

Done when `git show payments:pay.txt` prints `pay`.

<details><summary>Solution</summary>

`git reflog` shows the commit "Add payments". Here it is one move back:

```bash
git reflog
git branch payments HEAD@{1}
```

In a real repository, copy the id from the reflog.
</details>

### 5. Conflict where both are right

Merge `feature` into `main`. The list should end up with all four fruits.

```bash
git init -q /tmp/p5 && cd /tmp/p5
printf 'apple\nbanana\n' > fruit.txt && git add . && git commit -qm "Base"
git switch -qc feature && echo cherry >> fruit.txt && git commit -qam "Add cherry"
git switch -q main && echo mango >> fruit.txt && git commit -qam "Add mango"
```

Done when `git status` is clean, `fruit.txt` has four lines and there are no markers in it.

<details><summary>Solution</summary>

```bash
git merge feature                         # conflict
sed -i '/^<<<<<<<\|^=======\|^>>>>>>>/d' fruit.txt
cat fruit.txt
git add fruit.txt
git merge --continue
```

Removing only the marker lines works here because both sides are wanted. In an editor you would delete them by hand.
</details>

### 6. Find the commit that broke it

`version.sh` should print a number. It worked in the first commit. Which commit broke it?

```bash
git init -q /tmp/p6 && cd /tmp/p6
echo 'echo 1' > version.sh && git add . && git commit -qm "Change 1"
for i in $(seq 2 40); do
  if [ "$i" -lt 27 ]; then echo "echo $i" > version.sh; else echo "ehco $i" > version.sh; fi
  git commit -qam "Change $i"
done
```

Done when you can name the commit without reading all forty.

<details><summary>Solution</summary>

```bash
git bisect start HEAD HEAD~39
git bisect run bash version.sh
git bisect reset
```

It is "Change 27". No test script is needed, because the broken version already ends with an error code.
</details>

## With a remote

### 7. Undo a pushed commit

"Remove tax" is already on the remote and other people have pulled it. Undo it and keep the later commit.

```bash
git init -q --bare /tmp/p7.git && git clone -q /tmp/p7.git /tmp/p7 && cd /tmp/p7
printf 'price\ntax\n' > bill.txt && git add . && git commit -qm "Add bill"
echo price > bill.txt && git commit -qam "Remove tax"
echo notes > notes.txt && git add . && git commit -qm "Add notes"
git push -q origin main
```

Done when `bill.txt` has two lines again, `notes.txt` is still there, and a normal `git push` works.

<details><summary>Solution</summary>

```bash
git log --oneline
git revert --no-edit HEAD~1
git push origin main
```

A reset would need a force push and would break everyone else's copy.
</details>

### 8. Rejected push

A colleague pushed first. Get your commit onto the remote without a merge commit and without losing theirs.

```bash
git init -q --bare /tmp/p8.git && git clone -q /tmp/p8.git /tmp/p8 && cd /tmp/p8
git commit -q --allow-empty -m "Base" && git push -q origin main
git clone -q /tmp/p8.git /tmp/p8-colleague
git -C /tmp/p8-colleague commit -q --allow-empty -m "Their work"
git -C /tmp/p8-colleague push -q
echo mine > mine.txt && git add . && git commit -qm "My work"
git push origin main                      # rejected
```

Done when the remote has "Base", "Their work" and "My work" in that order.

<details><summary>Solution</summary>

```bash
git pull --rebase origin main
git push origin main
```
</details>

### 9. Fix for an old release

"Fix crash" is on `main`. The `release-1.0` branch needs it, but not the new feature.

```bash
git init -q /tmp/p9 && cd /tmp/p9
echo v1 > app.txt && git add . && git commit -qm "Version 1" && git branch release-1.0
echo new > feature.txt && git add . && git commit -qm "New feature"
echo fix > fix.txt && git add . && git commit -qm "Fix crash"
```

Done when `release-1.0` has `fix.txt` but not `feature.txt`.

<details><summary>Solution</summary>

```bash
git switch release-1.0
git cherry-pick -x main
```

`main` works as the name here because the fix is its last commit. Otherwise use the commit id.
</details>

### 10. Password in the repository

`.env` was committed. Stop tracking it, keep your copy, and make sure it cannot be added again by accident.

```bash
git init -q /tmp/p10 && cd /tmp/p10
echo code > app.py ; echo PASSWORD=abc > .env
git add . && git commit -qm "First version"
```

Done when `git ls-files` does not list `.env`, the file is still on disk and `git status` is clean. Then say what else you would do if this had been pushed.

<details><summary>Solution</summary>

```bash
echo .env >> .gitignore
git rm --cached .env
git add .gitignore
git commit -m "Stop tracking .env"
```

If it was pushed, change the password first, because it is still in the first commit. Then decide with the team whether to clean the history with `git filter-repo`.
</details>

---

[Previous: Hooks, secrets and large files](11-hooks-secrets-large-files.md) · [Home](README.md) · [Cheatsheet](cheatsheet.md)
