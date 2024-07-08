# Git Vs Others
* VCS (Version Control Systems) are sometimes known as SCM (Source Code Management) tools or RCS (Revision Control System). One of the most popular VCS tools in use today is called Git. Git is a Distributed VCS. Like many of the VCS systems available today, Git is free and open source. 
* Branches and commits should be used frequently as they are quick and inexpensive.
* All of the objects (files, versions, directories etc) in the Git repository are secured with a hashing algorithm (SHA1). This protects the code and the change history against both accidental and malicious change and ensures that the history is fully traceable. Some other version control systems have no protections against secret alteration at a later date. 
* Its a distributed VCSs, thus each local copy has complete history. A developer's work doesn't need to be constrained by the availability and performance of the "central" server. You don’t need a network connection to create commits, inspect previous versions of a file, or perform diffs between commits.
* It’s easy to have a local copy of the code base fall behind the global copy. Make sure to git pull or fetch the latest code before making updates. This will help avoid conflicts at merge time.
* A pull request is a way to ask another developer to merge one of your branches into their repository. 
* Git works very well with continuous integration and continuous delivery environments. Git hooks allow you to run scripts when certain events occur inside of a repository, which lets you automate deployment to your heart’s content. You can even build or deploy code from specific branches to different servers.

# Git Concepts
* Branches in Git are local to the repository. A branch created in a local repository does not need to have a counterpart in a remote repository. Local branches can be compared with other local branches and with remote-tracking branches.
* Local vs Remote: Local implies the copy on developers system where as remote refers to the actual copy on the server. Local has two parts - working tree (where you actually make direct modifications) and staging area (where the changes sits in local after executing the "git add" command)
* Origin: This is how the current repository is reffered on remote server. While initialising a new repo, its default name can be changed, but if you don't do so, by convention it would always be origin.
- Git starts tracking the change in a file, only after it is pushed to staging area using git add command. Prior to that it would show the file status as untracked.

# Q&A
* Why branching is considered inexpensive in git (as compared to SVN or CVS)?
* How daily pull would work, if I am working on a feature branch thats taken from master branch? would I make daily commit to feature branch (for changes made by others on master branch)?
* What does it mean to fork an open source code?
* How git allows working on multiple releases that other version control do not?
* Git revert vs reset?

# Basic commands
![git](https://github.com/i-mishra/random-topics/assets/59416083/fe684f05-2e7a-4abc-8292-33c2a0f1ae11)

* git add <filename> => adds the file/changes to the staging area
* git commit -m "comment" => commits the changes to local repo
* git status => shows various changes in local repo
* git checkout -b <my branch name> => checkout the branch and nullifies the local non-commit changes. This would create the branch if it does not exist.
* git checkout <filename> => to reset a tracked file to its latest staged or commit state. The command removes the changes of the file in the working tree. This command cannot be applied to files which are not yet staged or committed.
* git branch => shows the list of branches and shows a * against the name of current branch
* git remote add origin <repo-url> => creates a new remote repository with local content, which can further be referred as "origin" (from within the same repository)
* git push origin <branch-name> => pushes the staged changes to a branch (<branch-name>) of remote repo (origin) 
* git show <commit_id>  => see the changefs introduced by a commit
* git revert <hash code number> => reverts the changes to some older state
* git pull origin <yourbranchname> => pulls the branch changes from remote repo (named origin) to your local machine
* git log => shows commit logs
* git log -- [file_reference] => shows the list of commits for this file
* git log testing..master (list all commits which are in the master branch but not in the testing branch)
* git clone <repo-url> => e.g. of repo-url git://github.com/vogella/gitbook.git ; ssh://username@github.com/vogella/gitbook.git ; http://github.com/vogella/gitbook.git
* git diff => shows the changes introduced in the working tree compared with the staging area
* git diff -- [file_reference] => shows the differences introduced in the working tree compared with the staging area for [file_reference]
* git diff --cached => shows the differences between the staging area and the last commit
* git diff COMMMIT_REF1 COMMMIT_REF2 => shows the differences introduced between two commits references
* git reset [file] => unstage a file while retaining the changes in working directory
* git stash => Save modified and staged changes

user config in ~/.gitconfig
* git config --global user.name "Firstname Lastname"
* git config --global user.email "your.email@example.org"
* git config --global push.default simple  (default for version 2.0 and above)
* git config --global branch.autosetuprebase always

# Few examples
=> to pull the changes from parent branch to my branch\
`git checkout <parent-branch-name>`\
`git pull`\
`git checkout <child-branch-that-I-am-working-on>`\
`git merge <parent-branch-name>`\
`<!-- if conflict resolve them and execute commit as well -->`
`git commit -m <message>`

=> setting up (initialising) a new repo:\
`git init => execute this in the root folder`\
`git remote add origin <repo-path>` => first you need to manually create a repo on server, and get its url <repo-path>\
`git checkout -b <branch-name>`\
`git add .`\
`git commit -m "initial commit"`\
`git push origin <branch-name>`

=> to clone a repository on local machine\
`git clone <repo-path>`

=> to fetch the newly created remote branches to local repository\
`git fetch origin`

=> to create a new branch from another branch\
`git checkout -b <new-branch-name> <base-branch>`

=> commit all files except one (abc/scf)\
`git add .`\
`git reset -- abc/scf`\
`git commit -m <message>`

=> messed up local branch with few bad commands, so need to get rid of all the local changes (from staging area as well as working tree)\
`git checkout <branch_name>`\
`git reset --hard origin/<branch_name>`

=> if you want to retain the local changes while pulling the latest\
`git stash`\
`git pull origin <branch-name>`\
`git stash pop`

=> revert the last commit\
`git logs => list the commit log `\
`git revert <commit hash>`

=> restore a file to get rid of unstaged changes\
`git restore <filename>`
