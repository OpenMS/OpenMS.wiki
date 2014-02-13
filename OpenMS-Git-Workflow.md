OpenMS follows basically the git-flow workflow which is documented [here](http://nvie.com/posts/a-successful-git-branching-model/). The difference is that we do not create the merge commits locally (`git flow feature finish`) but manage these via pull requests. This document tries to give a short introduction into the basic workflow that we try to achieve. This document is subject to change, as we at some point may consider switching to a different strategy.

# Creating your own fork
Every developer should start by creating its own fork on GitHub (see [here](https://help.github.com/articles/fork-a-repo)).
Your forked repository is called `origin` while `upstream` refers to the OpenMS repository.

# Keeping your fork in sync
It is advisable to keep your fork (`origin`) in sync with the OpenMS repository (`upstream`) (see [here](https://help.github.com/articles/syncing-a-fork)).

Quick reference for syncing: You typically fetch changes from (`upstream`) and update your local develop branch. Then you push your updated develop branch to your fork (`origin`).
```
git fetch upstream
git checkout develop
git merge --ff-only upstream/develop
git push origin develop
```

 In your individual fork you are free to change everything you like, but please keep in mind that everything that should be (at some point) merged back into OpenMS needs to fulfil certain quality standards (TODO: add some details).

To make your live easier you should follow some simple rules

 * **never** commit directly to the `develop` or `master` branches as it will complicate the merge
 * try to start every feature from develop (see below) and not base features on other features (unless it is not avoidable)
 * name the OpenMS remote `upstream` and always push directly to `origin` (`git push origin <branch-name>`) instead of relying on the default mechanism of git 
 * when updating your fork consider using `git fetch upstream` followed by `git merge --ff-only upstream/develop` to avoid creating merge commits in develop. If you never commit to `develop` this should always succeed and (if a commit accidentally went to develop) warn you instead of creating a merge commit.

# Start a new feature

All features start from `develop`.

```
git checkout develop
git checkout -b feature/your-cool-new-feature develop
```

All commits related to this feature will then go into the branch `feature/your-cool-new-feature`.

## Rebasing feature branches

_Discuss rebasing of (non)-public branches_

# Finish a feature 

Features that should go into the main development line of OpenMS should be integrated via a [pull request](https://help.github.com/articles/using-pull-requests). This gives the development community of OpenMS to discuss the changes and suggest possible improvements.

Opening a pull request is quite easy and discussed in the linked article. The short version is 

```
git push origin feature/your-cool-new-feature
```

Followed by opening the pull request via the GitHub web site. Please note that `origin` is your fork and **not** the OpenMS repository.

Please open pull requests only if everything is tested and documented and all tests pass. Pull requests that do not fulfil those requirements will be rejected in favour of a maintainable and stable code base. 

# The release cycle 

## Starting a new release 

## Starting a bugfix release
