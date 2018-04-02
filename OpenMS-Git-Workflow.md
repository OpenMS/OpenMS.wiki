Before getting started, please make sure that you have a recent version of git installed otherwise you might run into problems like e.g. GitHub https authentication errors (see [https-cloning-errors](https://help.github.com/articles/https-cloning-errors) and a solution using [ssh](https://help.github.com/articles/which-remote-url-should-i-use)).
OpenMS follows basically the git-flow workflow which is documented [here](http://nvie.com/posts/a-successful-git-branching-model/). The difference is that we do not create the merge commits locally (`git flow feature finish`) but manage these via pull requests. This document tries to give a short introduction into the basic workflow that we try to achieve. This document is subject to change, as we at some point may consider switching to a different strategy.

# Naming conventions
- Local repository: The repository that lies on your hard drive after cloning.
- Remote repository: A repository on a Git server such as GitHub
- Origin: A remote repository. To be consistent with the GitFlow model we suggest to use that name for your forked repository https://github.com/_YOURUSERNAME_/OpenMS.
- Upstream: A remote repository. To be consistent with the GitFlow model we suggest to use that name for the main OpenMS repository https://github.com/OpenMS/OpenMS.
We will use these names in the following sections.

# Creating your fork
Every developer should start by creating its own fork on GitHub (see [here](https://help.github.com/articles/fork-a-repo)).
This is as easy as clicking the button on the top right of the [repo](https://github.com/OpenMS/OpenMS).

# Cloning your fork
To obtain a local repository copy (your working copy) you now clone your fork with:
```console
$ git clone https://github.com/_YOURUSERNAME_/OpenMS.git
```

This will clone your fork (correctly labelled `origin` by default) into a local copy on your PC.

# Configuring communication with remote branches in your local working repository

After cloning from your fork your local repository should only know about your fork and it should be named `origin`. You can validate this by executing 

```console
$ git remote -v
origin	https://github.com/_YOURUSERNAME_/OpenMS.git (fetch)
origin	https://github.com/_YOURUSERNAME_/OpenMS.git (push)
```

To be able to sync data between your local copy, your fork (`origin`) and the remote original `OpenMS/OpenMS` repository (`upstream`) you have to add the latter to the list of remotes of your local repository. This can be done using the following command

```console
$ git remote add upstream https://github.com/OpenMS/OpenMS.git
```

You can verify that `upstream` was added correctly by calling

```console
$ git remote -v
origin	https://github.com/_YOURUSERNAME_/OpenMS.git (fetch)
origin	https://github.com/_YOURUSERNAME_/OpenMS.git (push)
upstream	https://github.com/OpenMS/OpenMS.git (fetch)
upstream	https://github.com/OpenMS/OpenMS.git (push)
```

If everything worked as expected you should be able to fetch changes and new branches from your fork (`origin`) as well as from the central OpenMS repo `upstream`. 

```console
$ git fetch upstream
$ git fetch origin
```

or shorter:
```console
$ git fetch --all
```

Now you create a local develop branch (depending on your setup this branch has already been created and you will get notified).
```console
$ git checkout -b develop
```

You can always call `git branch -va` to display the status of local and remote branches. You should see an output that contains all local branches, the branches on `origin` and `upstream`:

```console
$ git branch -va
* develop                         349ec48 Merge pull request #691 from cbielow/MGF_fix
  feature/my_shiny_new_feature    3c05538 [FEATURE] added option to keep, ensure or reassign UIDs during conversion
  remotes/origin/SILACAnalyzer    3ceae38 Fixed test.
  remotes/origin/antilope         3fe5aa3 git-svn-id: https://open-ms.svn.sourceforge.net/svnroot/open-ms/branches/antilope@12117 6adb6e08-d915-0410-941f-83917bcadc18
  remotes/origin/develop          349ec48 Merge pull request #691 from cbielow/MGF_fix
  remotes/origin/master           b182ba5 [NOP] first commit after SVN import to git
  remotes/origin/msnovogen        93a5e4c [OPT] For faster access to specific amino acids a ResidueServer was added.
  remotes/upstream/HEAD           -> upstream/develop
  remotes/upstream/SILACAnalyzer  3ceae38 Fixed test.
  remotes/upstream/antilope       3fe5aa3 git-svn-id: https://open-ms.svn.sourceforge.net/svnroot/open-ms/branches/antilope@12117 6adb6e08-d915-0410-941f-83917bcadc18
  remotes/upstream/develop        349ec48 Merge pull request #691 from cbielow/MGF_fix
  remotes/upstream/master         b182ba5 [NOP] first commit after SVN import to git
  remotes/upstream/msnovogen      93a5e4c [OPT] For faster access to specific amino acids a ResidueServer was added.
```

# Keeping your fork in sync

It is advisable to keep your fork (`origin`) in sync with the OpenMS repository (`upstream`) (see [here](https://help.github.com/articles/syncing-a-fork)).

Quick reference for syncing: You typically fetch changes from (`upstream`) and update your local develop branch. Then you push your updated develop branch to your fork (`origin`). Instead of fetching only upstream we assume that you might additionally track other peoples repository so we use `git fetch --all --prune` to update them as well. The option `--prune` tells git to automatically remove tracked branches if they got removed in the remote repository. This means you don't need to manually remove them in your local repository if they have been e.g. merged and deleted by their creator.

``` console
$ git fetch --all --prune
$ git checkout develop
$ git merge --ff-only upstream/develop
$ git push origin develop
```

In your individual fork you are free to change everything you like, but please keep in mind that everything that should be (at some point) merged back into OpenMS needs to fulfil certain quality standards measured by our continuous integration strategy (TODO link).

To make your life easier you should follow some simple rules

 * **never** commit directly to the `develop` or `master` branches as it will complicate the merge
 * try to start every feature from develop (see below) and not base features on other features (unless it is not avoidable)
 * name the OpenMS remote `upstream` and always push directly to `origin` (`git push origin <branch-name>`) instead of relying on the default mechanism of git 
 * when updating your fork consider using `git fetch upstream` followed by `git merge --ff-only upstream/develop` to avoid creating merge commits in develop. If you never commit to `develop` this should always succeed and (if a commit accidentally went to develop) warn you instead of creating a merge commit.

# Start a new feature

All features start from `develop`.

```console
$ git checkout develop
$ git checkout -b feature/your-cool-new-feature
```

All commits related to this feature will then go into the branch `feature/your-cool-new-feature`.

## Keeping your feature branch in sync with `develop` branch 

While working on your feature branch it is usual that development continues and new features get integrated into the main development branch. This means your feature branch lacks behind `develop`. To get your feature branch up to date you can rebase your feature branch on `develop` using:

```console
$ git checkout feature/myfeaturebranch
$ git rebase develop
```

which basically:

1. Performs a rewind of your commits until the branching point
1. Applies all commits that have been integrated into `develop`
1. Reapplies your commits on top of them

see [graphical explanation of rebasing](http://git-scm.com/book/en/Git-Branching-Rebasing)

as result, the history now looks as if your branch has just now been branched of from `develop`.
As a nice side effect of this **rebase as cleanup** is that your feature branch can now be merged by fast forward (=just applying your commits directly without actual merge) into develop resulting in a linear history.

**IMPORTANT:** Do not rebase published branches (e.g. branches that are part of a pull request). If you made a pull request you should only add commits in your feature branch to fix things that came up e.g. in discussions of the pull request. After your pull request contains all fixes you are ready to merge the pull request into develop **without** rebasing (see e.g. [rebase-vs-merge](http://blogs.atlassian.com/2013/10/git-team-workflows-merge-or-rebase/)). 

# Finish a feature 

Features that should go into the main development line of OpenMS should be integrated via a [pull request](https://help.github.com/articles/using-pull-requests). This gives the development community of OpenMS to discuss the changes and suggest possible improvements.

Opening a pull request is quite easy and discussed in the linked article. The short version is 

```
## origin is your fork and NOT the OpenMS i.e. upstream remote
git push origin feature/your-cool-new-feature
```

Followed by opening the pull request (PR) via the GitHub web site (branches for which a pull request can be opened will appear in yellow before the usual GitHub repo overview). GitHub will try to create the pull request against the branch that you branched off from. Please check the branch that you are opening the PR against before submitting the PR (since it can not be changed afterwards -> new PR needed). We would like to encourage you to add a checkmark to the "Allow others to make changes to this pull request" so that maintainers can directly help to solve problems. 

Please open pull requests only after checking code-style, documentation and passing tests (at least on your platform). Although PRs will be tested by CI servers, mature PRs will get merged much quicker and the need to sync them decreases drastically. Pull requests that do not pass CI or code review will not be merged until the problems are solved and rejected after a certain time in favour of a maintainable and stable code base. A more detailed description of the requirements can be found [here](Pull-Request-Checklist).

# Update Git submodules (based on example submodule THIRDPARTY)
Start in your local OpenMS/OpenMS repo (on your feature/pull request branch)

```
git submodule update --init THIRDPARTY
cd THIRDPARTY
# yes, in the submodules the default remote is origin
# usually you want to pull the changes from master (e.g. after your pull request to OpenMS/THIRDPARTY has been merged)
git pull origin master
cd ..
git status
# Make sure that you see "modified:   THIRDPARTY (new commits)"
git commit -am "updated submodule"
```

# Debugging pull requests (for maintainers and developers)
- You can clone the pull request locally as described [here](https://help.github.com/articles/checking-out-pull-requests-locally)
-  In the "Files changed" overview you will see all the changes compared to the state of the target branch when opening the PR. If there were changes to the target branch in the meanwhile and it does not result in an obvious merge conflict (which GitHub would warn) you might still be interested in a preview of the resulting changes when you merge the PR. This can be done without cloning the PR via a little GitHub API hack:
    * For PR 
 <br>&nbsp;&nbsp;https:\/\/github.com/OpenMS/OpenMS/pull/1234
 <br>change the URL to
 <br>&nbsp;&nbsp;https:\/\/<b>api.</b>github.com/<b>repos/</b>OpenMS/OpenMS/pull<b>s</b>/1234
    * Search for "merge_commit_sha" and copy the hash number (e.g. fb5af01782dab44fb2c6014947c4804e0f29d1e6)
    * Paste https://github.com/OpenMS/OpenMS/commit/fb5af01782dab44fb2c6014947c4804e0f29d1e6
    * ???
    * Profit
