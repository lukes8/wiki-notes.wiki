## Git log
Display last 5 commit messages
```
git log -n 5 --author=Salvador

git log --oneline -n 5 --author=Salvador

```

### Git log, display git logs in graph format - you can see tree of commits, useful
```
$ git log --oneline --graph

* 53a7dcf (HEAD -> v1.0-branch, tag: v1.0) Version 1.0 commit
* 0a9e448 added files
* bd6903f (release) first commit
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


### How to checkout on specific tag as new branch
```
$ git checkout tags/v1.0 -b v1.0-branch

Switched to a new branch 'v1.0-branch'

$ git fetch --all --tags

Fetching origin
From git-repository
   98a14be..7a9ad7f  master     -> origin/master
 * [new tag]         v1.0       -> v1.0

$ git log --oneline --graph

```
Tip: it can be useful when you need to checkout on specific version of app - tag is usually used for version tagging eg. when new version v1.1 is released then the new tag is also created in git as v1.1. With this you have great way how to check your current version (bitbucket, github, etc.)


### Bitbucket codereviews
```If you need to provide code review for some SDLC control you can use the bitbucket.
There is the option Code review when you get to Branches.
Trusted base line: this is meant as old commit from previous release ie. from tag 1.1
Current base line: this is meant as current snapshot commit ie. next iteration phase for development from tag 1.2-snapshot
```

#### Hint: typical problematic use case
```
You can use also tags for simple usage. However you can encounter that some of commits were not properly approved by pull requests and so the code review can passed with FAILED status. In this case you have two options:
- you can use trusted base line as some different commit. In best case after the problematic commit you used before
- you can create new branch from problematic commit and then merge your master branch into this branch via pull req. With this approach the code review should be now passed
```