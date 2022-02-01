### Splitting a commit

Here is a nice trick for [[splitting commits buried in history | https://stackoverflow.com/a/4307158]] into multiple commits.

### Advanced merge/rebase conflict examination

Sometimes the git 'diff3' output doesn't make it obvious what to do with a conflict, especially when one of the conflicting commits changes many lines and another changes very few. Try the following commands to see specific diffs:
```
git diff :1:Filename :2:Filename   # Compare current branch with common ancestor
git diff :1:Filename :3:Filename   # Compare merged-in branch with common ancestor
git log --merge -p Filename        # Show both simultaneously to avoid running two separate commands
```

### Rebasing with --onto

Sometimes you have multiple branches that depend on each other, and you need to rebase them onto each other or onto a main branch that has changed.  One way to avoid git conflicts in this situation is to use `git rebase --onto`, which allows you to specify exactly which commits to include in a rebase and where in the commit chain to put them.

[[Here is | https://stackoverflow.com/a/29916361]] a quick guide for using `git rebase --onto`.