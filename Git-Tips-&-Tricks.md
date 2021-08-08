## Git log
Display last 5 commit messages
```
git log -n 5 --author=Salvador

git log --oneline -n 5 --author=Salvador
```

## Git config
```
git config --list

git config --list 

git config -l    //list config as shortcut

git config -e    //open config in default editor

git config --get user.name && git config --get user.email

git config --global user.email <youremail> && git config --global user.name <yourname>
```

***
## How to get the git commit count
https://stackoverflow.com/questions/677436/how-do-i-get-the-git-commit-count

`git shortlog`

`git rev-list --count <revision>`

`git rev-list --all --count`


***
### How to abort current rebase?
```
If you see that your branch is in rebase state, then you could abort that rebase or skip
git rebase --skip | --abort
```
This action will return to your last commit from where the rebase started. Keep in mind that your new commits during rebase phase will be lost.
In the other hand, if you will push your branch to remote upstream repo, then your commits wont be lost.

### How to fix corrupted rebase?
If the action with --abort not proceed success then you need to fix corrupted rebase.
```
The git tried to remove the folder but it did not succeed. 
You need to move that folder away and try to remove it manually from .git/rebase-merge.
Sometimes you need to kill process with Vim or Vin editor because of process stucked. Then the deletion should work.

```

How do I create a new branch from a remote branch?
To take a remote branch as the basis for your new local branch, you can use the "--track" option:
$ git branch --track <new-branch> origin/<base-branch>

git push origin local_branch:remote_branch
