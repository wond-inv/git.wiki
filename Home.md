Welcome to the git wiki!

Initializing git

mkdir gitfolder

** Configuring local and global variables

git config --local user.email "wond.in@gmail.com"
git config --global user.name "Alexandre"

***** Starting folder sync with git
cd gitfolder
git init

***** Showing git status
git status

***** Adding file or folder do Commit
git add filename or foldername

****** Running Commit
git commit -m "Adicionando comentario do Commit"

****** Checking log history of commits and changes
git log
git log --oneline
git log -p

To more option check:  https://devhints.io/git-log

******** Checking remote repositories
git remote
git remove -v

*** Adding remote repositories
git remote add nomedorep caminho
ex. git remote add local /home/ubuntu/terraform/terraform-lab/gitclone/servidor/

**** To sync with gitHub
1) Create a Github repository
2) push local repository to github
3) create remote repo:
4)  git remote add origin https://github.com/wond-inv/server-repo.git
5) git push origin master (send to origin in github from master local)


#More info.. templating TF and Variables
https://www.youtube.com/watch?edufilter=NULL&v=9ck6LaBy-W8
