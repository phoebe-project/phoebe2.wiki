# Using git (suggested)

## setting up git
* make sure git is installed on your system
* create a user account and request to be added to the organization (if necessary)
* see this page for setting up git to connect to your account (**make sure to setup your local git settings to point to your github publicly listed email**): https://help.github.com/articles/set-up-git/
* note: if you have 2-factor authentication enabled, you'll need to create an access token instead of using your login password
* note: by default git will *cache* your password and remember it for 15 minutes.  If instead you want it permanently stored (in plain text), do the following: `git config credential.helper store` for per-repository storage or `git config --global credential.helper store` for system-wide storage.

## cloning a repository to your local machine
* on the main repository page, click the clone button and copy the HTTPS clone URL
* in a terminal in the parent directory issue `git clone <copied-URL>`
* this will create a new directory with the name of the repository (test-repository in this case)

## updating your local version to match the repository
* cd into the repository directory (test-repository in this case)
* issue `git pull`
* **NOTE**: `git pull` is actually `git fetch` followed by `git merge` and may require you to merge any conflicts - see below for the PHOEBE workflow that avoids merging until pushing.

## editing an existing file
* make sure your local version is up-to-date
* edit any file using an editor of your choice
* `git status` to see what files you have changed since last pulling
* `git add <filename>` to stage a file to be included in the next commit
* `git commit` to locally commit all the staged changes (or skip `git add` and do `git commit -a` to commit all local changes for tracked files).  Note that this doesn't send anything to github yet.
* `git push` will send your commit to the repository so that others can get your changes via `git pull`

## creating a new file
* make sure your local version is up-to-date
* create and edit a new file
* `git add <file>` to start tracking your new file
* `git commit` to commit locally
* `git push` to send your commit to the repository

## undo local changes
* to undo all of your local changes and revert everything to as it was last time you pulled, use `git reset --hard HEAD`
* to discard local changes for a specific file, use `git checkout -- <file>`

## dealing with conflicts
* conflict merging happens upon `git pull` and requires you to make a **local** commit (which will eventually show up in the log in your next push as something like "merge branch 'master' of...")
* conflicts can happen even if you haven't touched the same file.  In other words, conflicts happen per-branch rather than per-file
* to avoid merge commit messages, use `git pull --rebase`
* to use rebase always *globally*: `git config --global pull.rebase true` (you can always then do `git pull --no-rebase`)

## other commands
* helpful cheat sheet: http://www.git-tower.com/blog/git-cheat-sheet/

## SVN -> GIT

Below is a list of *similar* commands translated from SVN to GIT.  The workflow and philosophy is slightly different, so be careful in using old SVN habits with GIT commands.

* `svn status` -> `git status`
* `svn log` -> `git log`
* `svn diff` -> `git diff`
* `svn checkout <url>` -> `git clone <url>`
* `svn update` -> `git pull`
* `svn add <file>` -> `git add <file>`
* `svn remove <file>` -> `git rm <file>`
* `svn revert <file>` ->  `git checkout -- <file>`
* `svn commit` -> `git add . && git commit && git push` OR `git commit -a && git push` 
* `svn commit <file>` -> `git add <file> && git commit && git push`

# Using SVN

## checkout a repository
* copy the link found to the right under HTTPS clone URL
* in a terminal in the parent directory issue `svn checkout <copied-URL>`
* this will create a new directory with the name of the repository (test-repository in this case)

## supported SVN commands
* https://github.com/blog/966-improved-subversion-client-support
* https://help.github.com/articles/support-for-subversion-clients/
