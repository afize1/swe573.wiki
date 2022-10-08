# Version Control Systems
Version control system is a system that keeps changes on the versions and provides manage the versions. There are two different kind of version control systems which are centralized and distributed. The centralized control system keeps contents at the same place. 
On the other hand, the distributed system provides to saved a copy of the content on our own computer and can synchronise out work with others.[Programming with Mosh](https://www.youtube.com/watch?v=8JJ101D3knE&t=608s&ab_channel=ProgrammingwithMosh) 

## Git as a Version Control System
Git is a distrubuted version control system and it gives opportunity to keep whole project, work together on the same project at the same time, and go back to the oldest versions. It also displays what the change is, when it is done and by who.  [Programming with Mosh](https://www.youtube.com/watch?v=8JJ101D3knE&t=608s&ab_channel=ProgrammingwithMosh)

### Workflow of Git
Git has three stages which are working area, staging area and local repository. Working area is, known also untracked area, is a place that user works on. When changes on the contents are started to track, it can be said that the files are in the staging area. After committing contents which are in the staging area to the local repository, git keeps all details, changes in it's index. Moreover, after committing, commited files are removed from staging area.[İTÜBİDB](https://bidb.itu.edu.tr/seyir-defteri/blog/2019/02/13/git#:~:text=Working%20Tree%20%C3%BCzerinde%20neler%20oldu%C4%9Funu,Staging%20Area'ya%20ge%C3%A7ilmi%C5%9F%20olur.)

### Configuration of Git
It is possible to configure  git in three level which are system, global and local. System configuration is valid for all users, global is for all repositories of the current user, and local is for current repository.

Global configuration;
* git config --global user.name "afize"  -> defines username
* git config --global user.email afizeozcan@gmail.com  -> defines email
* git config --global core.autocrlf input  -> the command is used not to face with /r/n problem of different operating system

### Fundamental Git Commands [İTÜBİDB](https://bidb.itu.edu.tr/seyir-defteri/blog/2019/02/13/git#:~:text=Working%20Tree%20%C3%BCzerinde%20neler%20oldu%C4%9Funu,Staging%20Area'ya%20ge%C3%A7ilmi%C5%9F%20olur.)
* git clone : it is used to copy git repository.
* git add : it ensures to add content(files, prjects etc.) to the  working index. 
* git commit : it pushes changes on staging area to the local repository.
* git commit -m "" : it pushes changes on staging area to the local repository with given comment.
* git status : it shows tracked and untrackked files and commits on the branch. Also, git can track only the files on staging area. 
* git check out : it creates a new branch and pass to the new branch.
* git branch : it lists all of the branches in the project.
* git pull : it provides to pull changes to the current branch.
* git merge : a spesified branch is merged to the current branch.
* git diff : it displays differences between the master branch, or spesified branch if it is given
* git log : it lists all of the record history with details