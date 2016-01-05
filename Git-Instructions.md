_Welcome to the Terradox wiki!_

**Deleting from the online repository**

(Chris, you pushed an extra file onto the Github master. I had to delete it. This is how.)

1) Open git bash and connect to the master (teal "(master)" on the right hand side of the directory)

2) -(If it's a file) git rm pathtofilehere

-(If it's a folder) git rm -r pathtofolderhere

3) git commit -m "reason for deleting file from repo"

4) git push origin branchnamehere (probably master)

**Creating a branch**

Note: If you are planning to do steps 1 and 2 at the same time, use git checkout -b nameofnewbranchhere to name a branch and begin using it.

1) Open git bash and type git branch nameofbranchhere

2) Check out (begin working on) the new branch by typing git checkout nameofexistingbranchhere

Note: This will NOT work if you have created this branch on the remote. Remember to do step 1 in git bash to create the branch locally in order to do step 2

Note: When you use git checkout, you will now be working in the new branch. If you use git add, git pull, git commit, git push, etc., the changes will be made to the new branch. BE SURE THAT YOU ARE NOT WORKING IN THE MASTER. You can check by typing git branch to see your existing branches; the one you are working on will be highlighted green, and should also be in parentheses and colored teal located to the right of your cd. To switch back to the master, just type git checkout master to return.

3) Make an online repository of your branch by going to [the Terradox main page](https://github.com/DerykPatraw/Terradox.git) and typing in the name of the new branch by clicking the Branch: drop down menu and typing the name in the search bar below. Click create at the bottom of the menu.

4) If you wish to make changes to the online branch, do the same steps you would to make changes to the master, except replace "master" with the name of the branch (ex. git pull origin master = git pull origin nameofbranchhere). 

Note: For convenience purposes, ALWAYS name the local branch the same as the online branch. If you fail to do this, git may refuse to work with you. That is your problem.

**Merging Branches**

Only for when you are ready to merge your branch with the master. BE SURE THAT YOUR CODE DOES NOT CONFLICT WITH THE MASTER BRANCH. This should only be a problem if changes have been made to the master since you have started working on your branch. 

Note: If you are merging to the master, make sure you are in the master (git checkout master) and specifying the branch you want to merge into the master. 

1) Type git merge --no-ff nameofbranchhere

Note: If the change is minor (such as a small bug fix), type git merge nameofbranch instead. The above mentioned line is to note the commit for finding it later. 

Note: It will merge here, and you can test the changes before committing and pushing. MAKE SURE THE MERGE WORKS. If it does not work, DO NOT PUSH TO THE MASTER. Fix the issues first.

2) Type git commit -m "Merge message here"

3) Type git push origin master to finalize the changes to the master.

The above code will work one of two ways:

1) A fast-forward commit (which is done only if changes to the master HAVE NOT been made since the creation of the branch), and should never pose problems or conflicts 

2) A three-way commit, which will try to merge your branch changes to the changes on the master (which you can imagine may cause problems) 

Note: So long as we are always working on different scripts, different scenes, etc., then a three way commit shouldn't be a problem either. This hasn't been tested. 

We want to avoid the three-way commit as much as possible, so unless we need to, try to work on one branch at a time.

For help on resolving conflicts, go to [this site](https://www.atlassian.com/git/tutorials/using-branches/git-merge).

**Deleting branches**

If you are finished working on a branch and want to free up clutter (although you really SHOULD keep all branches that aren't tests or minor bug fixes), then use the below strategies to delete your local and remote branch. BE SURE TO DO BOTH unless you have some reason for deleting only one.

If the branch is local (i.e. not the one on the website):

1) type git branch -d nameofbranchhere

Note: If that doesn't work, then your branch has not been committed and merged with the master. If you still want to go through with the deletion, type git branch -D nameofbranchhere to force delete the branch.

If the branch is remote (i.e. on the website):

1) type git push origin :nameofbranchtodeletehere

**Cloning a file from the online directory:**

git clone https://github.com/DerykPatraw/Terradox.git 

Note: If you wish to change the name of the file to something other than Terradox (why would you? Awesome name.) then type:

git clone https://github.com/DerykPatraw/Terradox.git nameoffilehere

**Saving progress:**

Note: This assumes that you have correctly identified the project file (cd path/to/file) and have correctly linked to the online repository (git remote add origin https://github.com/DerykPatraw/Terradox.git)

1) Create a new branch for the part of the project you're to be working on (i.e. Flashlight script, movement, camera, pause menu, etc.) through the main Terradox page. (Skip this step if a branch has been made)

2) Open git bash. Pull (git pull nameofbranchhere) the current, online version of the branch. 

Note: If changes have been made to other aspects of the game (i.e. branches other than the one you are currently working on) and pushed to the master, this will create a three-way merge. TRY TO AVOID THIS AS MUCH AS POSSIBLE. If you merge, check to see if the merge works BEFORE committing and pushing the changes. If you are unsure whether or not changes have been pushed to the master, check the recent contributions on the Terradox page.

3) Type git add . (include the .) to add all your changes.

4) Type git commit -m "Message about your changes here" to commit the changes for the push

5) Type git push nameofbranchhere to move all changes into the online repository

If (AND ONLY IF) you are finished working on the branch AND integration of your changes and your branch INTO THE CURRENT VERSION OF THE GAME (git merge nameofbranchhere) doesn't create any issues:

6) Make sure all your changes are added and committed (use git status to verify) 

7) Type git push origin master to save your changes to the working version of the game on the online repository. 

Note: IF YOU BREAK THE CODE AND THE MAIN GAME (master branch) CRASHES OR FAILS TO LOAD (due to a misuse of git push origin master), YOU ARE RESPONSIBLE FOR FIXING IT AND BRINGING DONUTS TO THE NEXT MEETING (Since there are only two of us I could have told you this in person but I thought this would be more amusing)