This page describes how to create a pull request using the command-line interface of Git. With a graphical Git client the steps are the same, just using the respective buttons there.

# Prerequisites
- [Git](https://git-scm.com/) is installed on your computer.
- Project is [forked](https://help.github.com/articles/fork-a-repo/) on GitHub.
- Project is [cloned](https://help.github.com/articles/cloning-a-repository/) locally.

Further the following assumptions are taken in the instructions below:
- The [Git remote repository](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes) of the main organization "ksch-workflows" is called "upstream"
- The [Git remote repository](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes) of your fork is called "origin"

# Create a new branch
```
git checkout master
git pull upstream/master
git checkout -b my-branch-name
```

# Do your changes
...

# Create a commit
```
git status
git add .
git commit -m "Add my changes"
```

# Push the changes to GitHub
```
git push origin my-branch-name
```

# Create a pull request

See [help.github.com](https://help.github.com/articles/creating-a-pull-request/) for an explanation for doing this.

Please use `ksch-workflows:master` as target branch.