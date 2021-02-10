# Getting Started with Github & Visual Studio

## What is GitHub?
* GitHub offers the distributed version control and source code management functionality of Git, plus its own features.

## How do we use it?
* First we need to download, install, and configure Git on our computer. 
* We can install it using the [command line](https://cli.github.com/manual/) or by [downloading the GitHub Desktop Client](https://desktop.github.com/).
* Once it is installed, we need to authenticate with GitHub using either HTTPS or SSH. 
* HTTPS is the recommended method - when we git clone, git fetch, git pull, or git push to a remote repository using HTTPS URLs on the command line, Git will ask for our GitHub username and password. Otherwise, using SSH method requires generating SSH keys on every computer used to push or pull from GitHub.  

## Next we create a repo
* What's a repo? In order to put our project up on GitHub, we need to create a repository to hold it. 
* Follow the specific steps to create a repo [here](https://docs.github.com/en/github/getting-started-with-github/create-a-repo)
* [Here](https://docs.github.com/en/github/getting-started-with-github/create-a-repo) is how we create a repo.

## Commit
* After creating a repo, we need to actually commit something to it. A commit is a snapshot of all the files in our project at any particular moment in time. 
* [Here](https://docs.github.com/en/github/getting-started-with-github/create-a-repo#commit-your-first-change) is how we commit a change to a repo.

## Fork
* Not an eating utensil. This fork is basically a copy of a repository and it's the way we can basically copy an existing repo, pull it down to our local dev environment and make any changes we want without affecting the original repo. This is a key aspect of open source development. 
* Forks are usually used to propose changes to someone's project or we can use someone else's project as a starting point.  
* [Here](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) are the detailed steps for how to fork.

## Useful Git commands
* `sudo git clone <URL>` - this clones a target repository
* `sudo git branch <branch name>` - We don't want to make changes to our main branch, so we need to create a test or working branch. By using branches, many devs can work simultaneously on the same project. We can use the git branch command for creating, listing, or deleting branches.
* `sudo git push -u <remote> <branch name>` The previous command created a branch locally. To push the new branch into the remote repo, we need to use this command. 
* `sudo git branch --list` - lets us view branches
* `sudo git branch -d <branch name>` - lets us delete a branch 
* `sudo git checkout <name of branch>` - in order to actually work in a branch, we need to switch to it. This is the command we use to switch from one branch to another. We can also use it for checking out files and commits. 
* `sudo git checkout -b <name of branch` - this is a super duper command that lets us both create AND switch to a branch at the same time! Woah! (-b stands for branch and checks the branch out to new after it's created).
* `sudo git status` - Tells us all about the current branch we are in. Useful for finding out if the branch is up to date, if there is anything to push or pull, if there are files staged, and if there are any files created, modified, or deleted. 
* `sudo git add` - this command adds a single file or use `sudo git add -A` to commit everything at once. This adds our changes to stage, meaning they are not "published" yet, but are staged and ready for publishing. 
* `sudo git reset` - This undoes what we did and unstages.
* `sudo git commit -m "our commit message"` - Can't git without this one. This is how we save our changes to a branch we are in. It is like setting a checkpoint we can go back to later. This is only saved locally, fyi. 
* `sudo git push <remote> <branch name>` - After we commit the changes we made, we have to actually send them to the remote server. This commands uploads our commits to the remote repo. This only uploads changes that are committed. 
* `sudo git pull <remote>` - This is the command we use to get updates from the remote repo. It's actually a combo of `git fetch` and `git merge`. Pretty slick.
* `sudo git merge` - When we are all done making changes, the last step is to merge the branch we were working on with the main parent branch.  
 