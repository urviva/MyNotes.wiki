# Commands:

=> initialize a Git repository
git init
=> Checking the Status
git status
=> Adding & Committing
git status
=> Adding Changes
git add octocat.txt
=> Checking for Changes
git status
=> Committing
git commit -m "Add cute octocat story"
=> Adding All Changes
git add '*.txt'
=> Committing All Changes
git commit -m 'Add all the octocat txt files'
=>  History
git log
=> Remote Repositories
git remote add origin https://github.com/try-git/try_git.git
=>  Pushing Remotely
The push command tells Git where to put our commits when we're ready
push our local changes to origin repo (on GitHub).
The name of our remote is origin and the default local branch name is master. The -u tells Git to remember the parameters, so that next time we can simply run git push and Git will know what to do
git push -u origin master
=>  Checking for new changes on our GitHub repository and pull down any new changes by running
git pull origin master
=> different from our last commit by using the git diff command
git diff HEAD
