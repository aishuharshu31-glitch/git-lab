# Git Lab
Contributor: Student Two

REM ============================================
REM EXPERIMENT 5 - GIT VERSION CONTROL
REM Windows Command Prompt (CMD)
REM ============================================

REM SETUP: CREATE AND INITIALIZE REPOSITORY

REM Go to Downloads.
cd /d "%USERPROFILE%\Downloads"

REM Create and open the project directory.
mkdir git-lab
cd git-lab

REM Initialize a new Git repository.
git init -b main

REM Configure username and email for commits.
REM Replace YOUR_GITHUB_EMAIL with your email.
git config user.name "Student One"
git config user.email "YOUR_GITHUB_EMAIL"

REM Create README.md and app.py files.
echo # Git Lab>README.md
echo print('Hello Git')>app.py

REM Display files and Git status.
dir
git status


REM ============================================
REM OPERATION 1 - GIT COMMIT
REM ============================================

REM git add stages files for committing.
git add README.md app.py

REM git commit saves a snapshot of staged files.
git commit -m "Initial commit"

REM Display the commit history.
git log --oneline


REM ============================================
REM OPERATION 2 - GIT PUSH
REM ============================================

REM Link the local repository with GitHub.
git remote add origin https://github.com/aishuharshu31-glitch/git-lab.git

REM Verify the connected remote.
git remote -v

REM Upload local main branch to GitHub.
REM -u sets the upstream tracking branch.
git push -u origin main


REM ============================================
REM OPERATION 3 - GIT CLONE
REM ============================================

REM Go back to Downloads.
cd ..

REM Create a local copy of the GitHub repository.
git clone https://github.com/aishuharshu31-glitch/git-lab.git teammate

REM Open the cloned repository.
cd teammate

REM Verify cloned files and history.
dir
git log --oneline

REM Simulate another developer making changes.
git config user.name "Student Two"
git config user.email "YOUR_GITHUB_EMAIL"

REM Add a contributor line to README.md.
echo Contributor: Student Two>>README.md

REM Commit and push the teammate's changes.
git add README.md
git commit -m "Add contributor line"
git push origin main


REM ============================================
REM OPERATION 4 - GIT FETCH
REM ============================================

REM Return to the original Git repository.
cd ..\git-lab

REM Download remote changes without merging.
git fetch origin

REM Display commits available on the remote.
git log --oneline main..origin/main

REM Check repository status.
git status


REM ============================================
REM OPERATION 5 - GIT PULL
REM ============================================

REM Download and merge remote changes into main.
git pull origin main

REM Display the updated README.md.
type README.md

REM Expected lines:
REM # Git Lab
REM Contributor: Student Two


REM ============================================
REM OPERATION 6 - GIT CHECKOUT AND MERGE
REM ============================================

REM For your current practice, start here.
REM Navigate to the original repository.
cd /d "%USERPROFILE%\Downloads\git-lab"

REM Create and switch to a new feature branch.
git checkout -b feature-login

REM Create a new Python file.
echo def login():>login.py
echo     return 'OK'>>login.py

REM Display the file content.
type login.py

REM Stage and commit the new file.
git add login.py
git commit -m "Add login feature"

REM Display all local branches.
git branch

REM Switch back to the main branch.
git checkout main

REM List the files before merging.
dir

REM Merge the feature branch into main.
git merge feature-login

REM Verify that login.py is now on main.
dir


REM ============================================
REM OPERATION 7 - GIT RESET
REM ============================================

REM Add a temporary change to app.py.
echo Temporary change>>app.py

REM Commit the temporary change.
git add app.py
git commit -m "Wrong commit"

REM Display commit history.
git log --oneline

REM Undo the last commit, keeping changes staged.
git reset --soft HEAD~1

REM Verify that the change is still staged.
git status

REM WARNING: The next command discards
REM uncommitted changes in this practice repo.
REM Do not use it in your CloudTwin project.
git reset --hard HEAD

REM Verify that the working tree is clean.
git status


REM ============================================
REM OPERATION 8 - GIT DELETE
REM ============================================

REM Upload the feature branch to GitHub.
git push origin feature-login

REM Delete the local feature branch.
git branch -d feature-login

REM Delete the feature branch from GitHub.
git push origin --delete feature-login

REM Remove login.py from Git and local directory.
git rm login.py

REM Commit the file deletion.
git commit -m "Delete login.py"

REM Push the updated main branch.
git push origin main

REM Verify status and remaining branches.
git status
git branch -a


REM ============================================
REM RESULT
REM ============================================

REM Successfully performed the following:
REM 1. Commit
REM 2. Push
REM 3. Clone
REM 4. Fetch
REM 5. Pull
REM 6. Checkout
REM 7. Reset
REM 8. Delete
