### Overall introduction

* Git bash is a command tool used to control project version. 
 And we can download it from this link: [Git Bash](http://git-scm.com/download/).

* We can use Git bash to clone this repository to local system and create your own branch. Then develop on your own branch and commit your updated source code to this repository. 

* I will briefly descript how to use Git Bash below.

### Briefly description of Git Bash on windows platform

* Clone a repository to your local machine based on master brunch, Command line as following:
  1. CD your local system path: `CD C:\Example`;
  2. Clone a repository to your local system path: 
`git clone https://github.com/Bing4Autodesk/jQuery.Plugins.git`.

* Create your own brunch for develop and post it git server, Command line as following:
  1. Create a local branch on your system: `git branch plugins_bing` ;
  2. Post your local branch to the remote git server: `git push origin learning_bing` .

* Check out your own branch from remote git server for your development, Command line as following:
  1. Checkout your own branch to your local system: `git checkout plugins_bing` ;
  2. Synchronize your own branch with remote git server: `git pull` .

* Merge your local own branch with local master branch, Command line as following:
  1. Switch to your local master branch: `git checkout master` ;
  2. Synchronize your local master branch with remote master branch: `git pull` ;
  3. Switch to your local own branch: `git checkout plugins_bing` ;
  4. Merge your local own branch with your local master branch: `git merge master` .

* Commit your change to remote git branch, Command line as following:

* Delete your local branch, Command line as following:
  1. Check your local branches: `git branch` ;
  2. Delete your useless branch: `git branch -d learning_bing` .

* Delete the remote server branch, Command line as following:
  1. Checkout your branch from remote server: `git checkout learning_bing` ;
  2. Synchronize your branch with remote server: `git pull` ;
  3. Delete your useless branch from remote server: `git push origin :learning_bing` .



