Git is distributed version control system 

#### To get list of commands
$ git help / $ git help config 

#### How to create local rebo
mkdir store
cd store
git init

#### How to start?
$ git config --global user.name "Gregg Pollack"
$ git config --global user.email gregg@codeschool.com
$ git config --global color.ui true

Question : 
Jane creates  README.txt file 
Add file to staging area 
commit changes 
Jan modifies README.txt and adds License 
Add both file to staging area
Commit changes 

#### $ git Status (To check what is changed from last commit)

####$ git add README.txt
    $ git status( this time it will show README.txt as staged file) 

#### Commit changes
$ git commit -m "Create a README"( message saying what changes is made before doing commit) 
This creates one timeline which is refered as 'On branch Master'

#### Modify README.txt file and add LICENSE 
Add: $ git add README.txt LICENSE 
OR
      $ git add --all 

#### look at the history
$ git log 

#### Add the list of files
$ git add <list of files>

#### Add all files
$ git add --all

#### Add all txt files in current directory 
$ git add *.txt

#### Add all txt files in docs directory 
$ git add docs/*.txt

#### Add all files in docs directory 
$ git add docs/

#### Add all text files in the whole project 
$ git add "*.txt"

#### Command to show unstaged difference since last commit 
git diff

#### Command to see changes after putting file in staged
git diff --stage

#### command to add files after it is committed
git reset --soft HEAD^