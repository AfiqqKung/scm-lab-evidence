Q1. Why is commit history useful?
Commit history helps me see what changed in my project and when each change was saved. For example, if I later find a problem in my notes, I can look back at commits such as “Add Session 1 notes” and “Add .gitignore” to see what changed. I can use that history to find when the problem may have started. It also helps me return to an earlier version if needed.

Q2. What is the difference between Git and GitHub?
Git is the tool I use on my computer to track changes and save commits. GitHub is a website that stores Git repositories and supports collaboration. I used GitHub for the Introduction to GitHub exercise, where I created a branch and pull request. I also used Git to work on scm-lab-evidence locally and GitHub to store and share it.

Q3. What risk does a branch and pull request reduce?
Working on a branch lets me make changes without changing main straight away. A pull request gives someone a chance to review the changes before they are merged. This reduces the risk of putting incomplete or incorrect work into the main version of the project. If a problem is found, it can be fixed before the merge.

Q4. Which commands changed only your computer, and which changed GitHub?
Commands such as git init, git add, git commit, git switch, git merge, and git log changed or showed work on my computer. git clone and git pull downloaded repository content to my computer, while git remote add saved the GitHub address in my local repository settings. git push uploaded my commits to GitHub. The GitHub Skills exercise steps, such as opening and merging a pull request, changed the exercise repository on GitHub.

| Term | Your definition in one sentence |
|---|---|
| Repository 				| A repository is a project folder that contains its files and their saved history. |
| Working tree (working directory) 	| The working tree is the set of project files I can currently see and edit. |
| Staging area (index) 			| The staging area holds the changes I have selected to include in my next commit. |
| Commit 				| A commit is a saved snapshot of my staged changes, with a message describing them. |
| Branch 				| A branch is a separate line of work that lets me make changes without affecting another branch right away. |
| Merge 				| A merge combines the changes from one branch into another. |
| Remote 				| A remote is a copy of a repository stored somewhere else, such as on GitHub. |
| Push / Pull / Clone 			| Push uploads my commits, pull downloads and combines new commits, and clone makes a local copy of a remote repository. |