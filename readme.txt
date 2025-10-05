1 set up a repository on local folder,
2 set up a repository on GitHub
then upload the content folder to GitHub

cd "C:\Users\ForrestTian\OneDrive - xxxxxxxxx\LLM_Engineering\llm_engineering\week1"
git init
git add .
git config --global user.name "Forrest Tian"
git config --global user.email "your_github_email@example.com"
git config --list
would see: 
user.name=Forrest Tian
user.email=forrest.tian@dallas.edu
commit
git add .
git commit -m "Initial commit - upload week1 project"
Then push
git branch -M main
git remote add origin https://github.com/ForrestTian/LLms_Engineering_week1.git
git push -u origin main

when changed the file then push to GitHub to update
git status
3. Stage the changes
git add .
Or, to stage specific files only:
git add main.py results/output.csv
4. Commit your update
git commit -m "Update data preprocessing and add ArcGIS export"
5. Push to GitHub
git push
You’ll see something like:
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Writing objects: 100% (3/3), done.
To https://github.com/ForrestTian/LLms_Engineering_week1.git
   abc1234..def5678  main -> main
