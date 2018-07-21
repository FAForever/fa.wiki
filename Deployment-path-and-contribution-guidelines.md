## This page contains information that tells you which branch you should make your changes against and how the overall process until the deployment of a new patch works

### Stage 1: where to start
There are currently two different places where contributions end up at.
1st is the game development path which is used for bug fixes, new features etc.
2nd is the balance path where everything related to the game balance should end up.
So if you start working on your local repo make sure you know where to branch off in order to be able to create a PR later on without issues.
You can create a new branch from an existing one by checking out the branch and then creating a new one.

### Stage 2: creating a PR
Lets assume that changes to your local branch have been made. Now you want to push your changes to your fork of the FA repo.
You can view your remotes via `git remote -v`. You should have 2 remotes - FAForever points to the FAForever/fa repo and origin points to your own fork of the FAForever/fa repo.
Once you've pushed your changes to your fork you can create a new PR.
Regular game patch stuff goes into `deploy/fafdevelop` and game balance PRs should be made against `deploy/fafbeta`.

### Stage 3: waiting
Now someone should test your changes to see if there are any hidden features (bugs). If nobody does it then make sure to poke people in the game-development or qa-open-testing channel on slack. 

### Stage 4: merging
After the PR has been tested and nobody found any issues it's time for merging. Once that is done every user can test the new changes via the featured game modes FAF Beta for balance related changes and FAF Develop for other changes/bugfixes.

### Stage 5: shipping
Once we have enough changes to justify making a new game patch someone needs to update the change log with all the new shiny things we added to the game. Then we can bring the changes to the develop branch in case we make a game patch and the development/balance branch for balance patches. 
From there we bring the changes to the master branch and then finally deploy everything for the regular game patch by updating the deploy/faf branch with our new stuff.
\
![](https://cdn.discordapp.com/attachments/441997626209206272/470224785637376050/Diagram_FAF.png)