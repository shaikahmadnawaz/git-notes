# Git Notes

Git notes for daily work and interviews, with extra room for the part people look up most: getting out of trouble.

Each topic starts with a short summary, then the commands, the mistakes people usually make, a lab you can paste into a container, and a quiz with the answers hidden. Most quizzes end with a few commands where you say what they print.

## How to revise

If you are new to Git, go through 01 to 06 in order and run every lab. That is enough to work with other people. Then do 07 to 11.

If you already use Git, start with [Practice](12-practice.md). It gives you ten broken repositories to fix. Read the notes only for the ones you could not solve.

If something has gone wrong right now, go to the table at the top of [Undoing things](07-undoing-things.md).

With five minutes left before an interview, read the [cheatsheet](cheatsheet.md).

## Topics

| # | Topic | Covers |
|---|---|---|
| | Basics | |
| 01 | [How Git works](01-how-git-works.md) | Snapshots, staging area, branches, HEAD |
| 02 | [Everyday commands](02-everyday-commands.md) | config, add, diff, commit, .gitignore |
| 03 | [Reading history](03-reading-history.md) | log, blame, two and three dots, bisect |
| 04 | [Branches and merging](04-branches-and-merging.md) | Fast-forward, merge commits, squash |
| 05 | [Conflicts](05-conflicts.md) | Markers, ours and theirs, how to get out |
| 06 | [Remotes](06-remotes.md) | clone, fetch, pull, push, rejected pushes |
| | Fixing and cleaning up | |
| 07 | [Undoing things](07-undoing-things.md) | restore, reset, revert, amend, reflog |
| 08 | [Rebase and cherry-pick](08-rebase-and-cherry-pick.md) | Interactive rebase, force-with-lease |
| 09 | [Stash, tags and worktrees](09-stash-tags-worktrees.md) | Setting work aside, releases, two branches at once |
| | Working in a team | |
| 10 | [Pull requests and team work](10-pull-requests-and-teams.md) | Merge options, forks, ways to use branches |
| 11 | [Hooks, secrets and large files](11-hooks-secrets-large-files.md) | Hooks, leaked keys, LFS, shallow clones |
| 12 | [Practice](12-practice.md) | Ten broken repositories with solutions |

Related notes: [linux-notes](https://github.com/shaikahmadnawaz/linux-notes), [networking-notes](https://github.com/shaikahmadnawaz/networking-notes), [shell-scripting-notes](https://github.com/shaikahmadnawaz/shell-scripting-notes) and [docker-notes](https://github.com/shaikahmadnawaz/docker-notes).

## Lab machine

You need [Docker](https://docs.docker.com/get-started/get-docker/) on Windows, macOS or Linux. The labs run in an Ubuntu container that is deleted when you type `exit`, so your own repositories and Git settings are safe. Start a new one for each lab:

```bash
docker run -it --rm ubuntu:24.04 bash
```

Then paste this setup into it:

```bash
apt-get update -qq && apt-get install -y -qq git < /dev/null > /dev/null 2>&1
git config --global user.name "Lab User"
git config --global user.email lab@example.com
git config --global init.defaultBranch main
git config --global core.pager cat        # print the log instead of opening a pager
git config --global core.editor true      # accept default messages without an editor
```

The last two lines are only for the labs. Do not use them on your own machine.

## Contributing

Found a mistake or have a better quiz question? See [CONTRIBUTING.md](CONTRIBUTING.md).

## Further reading

[Pro Git](https://git-scm.com/book) is a complete book and free to read online. The [Git reference](https://git-scm.com/docs) has every command and option.

## License

[MIT](LICENSE)
