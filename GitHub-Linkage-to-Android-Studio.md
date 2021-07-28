# Setting up GitHub Linkage to Android Studio 
***
1. Clone the FTC SDK repository through Android Studio
2. Create GitHub project under ftcteam6085emc2, preferably keeping the naming scheme 
3. Through the terminal in Android Studio, type the following commands: 
git init
git remote remove origin
git remote add origin (link to github project copied from the code button on the https tab)
git add .
git commit -m "first commit"
git push -u origin master
4. If all goes well, this should sync the GitHub project with the Android Studio Project and allow you to use your repository for cloning instead of the SDK
5. To effectively use branches, set the branch created by Android Studio as the default branch and create a new branch either through Android Studio or GitHub
6. Checkout the branch by clicking VCS -> Git -> Branches -> whatever branch you want to edit -> checkout
7. Making a branch for each programmer would be a wise choice, as then everyone's code can be compared side by side.
8. When a program has finished being tested and is ready for competition, pull it to the main branch.