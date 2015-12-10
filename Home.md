_Welcome to the Terradox wiki!_

**Creating a local branch**

1) Open git bash and type git branch nameofbranchhere

Note: If you want to delete a branch, type git branch -d nameofbranchhere to delete normally, or type git branch -D nameofbranchhere to force delete the branch, losing any uncommitted changes.

**Cloning a file from the online directory:**

Note: Simple process, but haven't tested it yet. Just go into git bash and type:

git clone https://github.com/DerykPatraw/Terradox.git 

Note: If you wish to change the name of the file to something other than Terradox (why would you? Awesome name.) then type:

git clone https://github.com/DerykPatraw/Terradox.git nameoffilehere

**Saving progress:**

Note: This assumes that you have correctly identified the project file (cd path/to/file) and have correctly linked to the online repository (git remote add origin https://github.com/DerykPatraw/Terradox.git)

1) Create a new branch for the part of the project you're to be working on (i.e. Flashlight script, movement, camera, pause menu, etc.) through the main Terradox page. (Skip this step if a branch has been made)

2) Open git bash. Pull (git pull nameofbranchhere) the current, online version of the branch. If changes have been made to other aspects of the game (i.e. branches other than the one you are currently working on) and pushed to the master, use git pull origin master first, in order to update all your files. If you are unsure whether or not changes have been pushed to the master, check the recent contributions on the Terradox page or just git pull origin master to be on the safe side.

3) Type git add . (include the .) to add all your changes.

4) Type git commit -m "Message about your changes here" to commit the changes for the push

5) Type git push nameofbranchhere to move all changes into the online repository

If (AND ONLY IF) you are finished working on the branch AND integration of your changes and your branch INTO THE CURRENT VERSION OF THE GAME (git pull origin master) doesn't create any issues:

6) Make sure all your changes are added and committed (use git status to verify) 

7) Type git push origin master to save your changes to the working version of the game on the online repository. 

Note: IF YOU BREAK THE CODE AND THE MAIN GAME (master branch) CRASHES OR FAILS TO LOAD (due to a misuse of git push origin master), YOU ARE RESPONSIBLE FOR FIXING IT AND BRINGING DONUTS TO THE NEXT MEETING (Since there are only two of us I could have told you this in person but I thought this would be more amusing)