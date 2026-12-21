## Git And Github Setup:

# Git --> Offline Work(Work With Local System) --> ex. Pdf into Mobile
# Github --> Online Work(Work with Cloud) --> ex. Pdf into Google drive

1. Git Setup:(onetime setup)
--> download git
--> open git bash and run below command
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

2. Upload Project on Github:
--> create a repo into github (readme.md --> off)
--> copy the command
git add origin <link> (link local project to github repo)
--> open terminal and run the below code
git init (add git folder into project folder)
git add origin <link> (paste copy command)
git add . (add all files and folder to github)
git commit -m "msg" (give a msg with uploaded files and folder)
git push origin <branch name> (push code to github)