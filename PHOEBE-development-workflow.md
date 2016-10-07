# Suggested git config

* `git config --global user.name "YOUR NAME"` to set your name with your commit messages
* `git config --global user.email "YOUR EMAIL ASSOCIATED WITH YOUR GIT ACCOUNT"` to link your commits to your account
* `git config --global credential.helper store` to permanently store your credentials (NOTE: in plain text)
* `git config --global pull.rebase true` to automatically rebase on pull and avoid merge log messages
* `git config --global push.default current` to automatically commit to your current working branch
* `git config --global push.default simple` to commit to your current branch only, as opposed to all branches that have changes

# Branching model

For now, all development can happen in local or remote (github) branches and then merged back to the master branch.  Once we release we may switch to a model similar to the one described here: http://nvie.com/posts/a-successful-git-branching-model/

# Making changes to code

If you're a member of phoebe-devel:
* do **NOT** do any active development inside the master branch (unless its very quick and minor, but its not a bad idea to avoid the habit).
* make sure to do `git pull` (or `git pull --rebase`) before making a new branch to make sure you start with the latest version
* whenever you want to work on a new feature or squash a bug report, you should create a new *local* branch: `git checkout -b <yourbranch>`
* now your "workspace" is in this new branch.  You can view all branches and see which is active with `git branch`
* to switch branches at anytime (ie to go back to the working master copy): `git checkout <branchname>`
  * NOTE: switching branches will retain any NON-committed changes between the branches.  If you want a clean branch on checkout, you can commit or revert your changes, or stash them.  To stash changes: `git stash`, followed by `git stash apply` to restore them (from any branch).
* edit code within your local branch, add files (`git add <filename>`), and commit locally (`git commit`)
* **Option 1**: to keep all changes local and do one single merge to master on github:
  * `git checkout master` to switch to the master branch
  * `git pull` to update the master branch with any changes on github
  * `git merge <yourbranch>` to merge your local branch with master (locally)
  * deal with merging any conflicting files by editing the files (you'll see diff markers where automatic merge failed)
  * `git commit` to stage all your changes and the merges and provide the logger message - try to avoid leaving a "Merge <local branch> with master" as your message, instead summarize the whole commit
  * `git push` to upload your changes to github's master branch
  * `git branch -d <yourbranch>` to delete your temporary branch, the changes should all now be in master
* **Option 2:** to push your branch to github to collaborate with another user (*NOTE*: the branchname will live forever in github, so please name it something relatively informative):
  * `git config --global push.default current` (if you haven't already) to set your options to commit to the current branch by default
  * `git push -u` to push your branch to github (-u is just required for the first push to create a non-existing branch on github)
  * continue to collaborate on the branch until that feature/bug-fix is complete
  * create a pull request on github.com to merge with the master branch
  * deal with any conflicts on the website and accept the pull request
  * pull the master branch locally to see changes (`git checkout master` followed by `git pull`)
* NOTE: you can create multiple branches to develop different features/bug-fixes in parallel and then merge/push them separately


If you're not a member of phoebe-devel:
* feel free to fork the repository and submit a pull request

# Pull Requests

Any major new feature should be done in a github branch and then merged via a pull-request.  If the merge cannot be done without conflicts, *don't* follow github's suggestions to do the merge manually, but instead merge **development** into your **feature** branch, commit and push, and then the pull-request should show that it can be merged automatically.

Pull requests shouldn't be merged until travis has a chance to pass all tests.

Pull requests should be squashed if it encompasses a single feature by a single user, otherwise choose "create a merge commit"

# GIT GUIs

[gitkraken](https://www.gitkraken.com/) is an awesome cross-platform user-interface for dealing with all the branching/merging/committing/stashing/pushing stuff.

