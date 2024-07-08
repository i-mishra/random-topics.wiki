# Git Vs Others
* VCS (Version Control Systems) are sometimes known as SCM (Source Code Management) tools or RCS (Revision Control System). One of the most popular VCS tools in use today is called Git. Git is a Distributed VCS. Like many of the VCS systems available today, Git is free and open source. 
* Branches and commits should be used frequently as they are quick and inexpensive.
* All of the objects (files, versions, directories etc) in the Git repository are secured with a hashing algorithm (SHA1). This protects the code and the change history against both accidental and malicious change and ensures that the history is fully traceable. Some other version control systems have no protections against secret alteration at a later date. 
* Its a distributed VCSs, thus each local copy has complete history. A developer's work doesn't need to be constrained by the availability and performance of the "central" server. You don’t need a network connection to create commits, inspect previous versions of a file, or perform diffs between commits.
* It’s easy to have a local copy of the codebase fall behind the global copy. Make sure to git pull or fetch the latest code before making updates. This will help avoid conflicts at merge time.
* A pull request is a way to ask another developer to merge one of your branches into their repository. 
* Git works very well with continuous integration and continuous delivery environments. Git hooks allow you to run scripts when certain events occur inside of a repository, which lets you automate deployment to your heart’s content. You can even build or deploy code from specific branches to different servers.

# Git Concepts
* Branches in Git are local to the repository. A branch created in a local repository does not need to have a counterpart in a remote repository. Local branches can be compared with other local branches and with remote-tracking branches.
* Local vs Remote: Local implies the copy on developers system where as remote refers to the actual copy on the server. Local has two parts - working tree (where you actually make direct modifications) and staging area (where the changes sits in local after executing the "git add" command)
* Origin: This is how the current repository is reffered on remote server. While initialising a new repo, its default name can be changed, but if you don't do so, by convention it would always be origin.
- Git starts tracking the change in a file, only after it is pushed to staging area using git add command. Prior to that it would show the file status as untracked.

========= Q&A ===========
- why branching is considered inexpensive in git (as compared to SVN or CVS)?
- how daily pull would work, if I am working on a feature branch thats taken from master branch? would I make daily commit to feature branch (for changes made by others on master branch)?
- what does it mean to fork an open source code?
- how git allows working on multiple relases that other version control do not?
- Git revert vs reset?