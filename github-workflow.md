**pull > (add / rm / modify) > commit > push**

### Starting a New Project
1. `git init` to start watching the current directory  
2. `git add foo.txt` to stage the file  
3. `git commit -m "my first commit notes"` describe your changes  
4. `git remote add origin https://github.com/denten/dhnotes` point to the remote repo  
5. `git push -u origin master` push to remote for the first time  
  
### Syncing with an Existing Project
`git clone https://github.com/denten/dhnotes` clone the remote then rejoin the above instructions at step 2.
 
`git pull` before doing anything
  
> note: `git pull` does a `git fetch` followed by a `git merge`  
  
`git add/rm foo.txt`  
Stage any new files you want to commit. Modified files will be staged automatically. `git reset` to unstage. Add new files with add and remove with rm. Note that rm is used to unstage, not delete the file. You can `git rm` an existing file, meaning git will no longer track it as part of the project. Whether that file exists or not, git does not care  
  
`git commit -m "Committing my changes"`  
This commits to the local copy of master with a note describing your changes. Use the --amend flag to amend the commit before pushing  

> use `git commit -am "notes go here` to combine add and commit in one line
  
`git push` to push changes to the server  

### Diagnostics
`git diff` to see the diffs on your modified files  
  
`git status` is your best friend  
  
`git log --graph`  
  
`git remote -v` to show fetch and push locations  
  
`git remote show origin`  

### Submodules
Submodules are repositories within repositories. Try to avoid this, but useful for syncing your vim settings, for example, which will have other git repos attached. Also useful to manage GitHub Wikis.  
  
`git clone --recursive git://github.com/foo/bar.git` to clone including the submodules  
  
`git submodule add https://github.com/user/repo` to add submodules to an existing project  
  
`git submodule init` if the files are not pulling
  
`git submodule update` to update your submodules  
  
`git submodule foreach git pull origin master` or `git pull --recurse-submodules origin master` to upgrade all submodules

if the head gets detached run `git checkout master`  

`git submodule deinit` followed by `git rm name-of-submodule` to remove submodule (Git 1.8.5+)  
  
if the submodule head gets detached, run `$ git checkout master` from the submodule directory followed by `git pull`. See [this tutorial](http://web.archive.org/web/20140203045532/http://www.vogella.com/tutorials/Git/article.html) for more information. See the Github Tips section for Wiki handling.

> note: For more advanced git-fu go to http://git-scm.com/book
