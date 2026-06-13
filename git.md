# Git Commands Cheat Sheet


## Basic Git Commands:

Basic config
```
git config --global user.name 'Your name'
git config --global user.email 'example@gmail.com'
git config --global core.editor "code --wait
git config --list (list all current config)
```

Clone
`git clone <url>`

Committing
```
git add . (add all uncommitted files)
git add <path/to/file>

git commit -m 'message'
or
git commit (if config to open editor window)
```

Push/Pull/Status
```
git pull
git push
git status
```


Branching
```
git checkout -b <branchName> (create a new local branch)
git checkout <branchName> (switch branches)
git branch (see list of active branches)
git merge <branchName> (switch to main/master then run)
git checkout -d <branchName> (soft delete branch, fails if uncommitted changes exist)
git checkout -D <branchName> (force delete branch)
```

Reset commit
```
git reset HEAD~1 (undo last commit, default to soft)
```