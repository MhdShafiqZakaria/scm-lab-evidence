Q1. It can track every changes that are done in the repository: who made it,when, and why. When a teammate's commit are not being pushed to the repository, and they think Git is broken. Running git log -- .gitignore or git blame .gitignore shows the cause straight away. 
Q2. Git is the version control that runs locally, meaning it can records commits, keeps the full history, and manages branches for my local commit scm-lab-evidence.
GitHub is a website that hosts Git repositories online.It has features for working with other people: pull requests, issues, code review, access control, and a web interface. GitHub uses Git underneath, but Git does not need GitHub.
Q3. Branches and pull requests separate making a change from accepting it. That reduces the risk of breaking main. Errors get caught before they reach the shared code instead of after.
Q4. Change locally: Git add,git commit,git switch,git fetch,git status
    Change in Github: Git push

Concept Table

Repository: A project folder that Git tracks, together with the complete history of every committed change, stored in the hidden .git folder 
Working tree (working directory): The actual files I can see and edit on my computer at the moment, which may include changes Git has not recorded yet 
Staging area (index): A holding area where I use git add to choose exactly which changes go into the next commit.
Commit: A permanent snapshot of the staged changes, with a unique ID, an author, a date and a message explaining the change
Branch: A movable pointer to a line of commits, so I can work on changes separately without affecting main 

