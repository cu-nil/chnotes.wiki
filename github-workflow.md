**pull > (add / rm / modify) > commit > push**

### Starting a New Project
`git init` to start watching the current directory  
`git add foo.txt` to stage the file  
`git commit -m "my first commit notes"``` describe your changes  
`git remote add origin git@github.com:denten/.dotfiles.git``` point to the remote repo  
`git push -u origin master` push to remote for the first time  
  
### Syncing with an Existing Project
`git clone git@github.com:dhcolumbia/litforum.git` clone the remote OR  
`git pull` to sync with remote if you already cloned  
  
Sync with the master repo. Edit your files, changes are monitored.  
*`git pull` does a git fetch followed by a git merge  
  
`git add/rm foo.txt`  
Stage any new files you want to commit. Modified files will be staged automatically. `git reset` to unstage. Add new files with add and remove with rm. Note that rm is used to unstage, not delete the file. You can `git rm` an existing file, meaning git will no longer track it as part of the project. Whether that file exists or not, git does not care.  
  
`git commit -m "Commiting my changes"`  
This commits to the local copy of master with a note describing your changes. Use the --amend flag to amend the commit before pushing.  
  
`git push`  
Push changes to the server.  

### Diagnostics
`git diff`  
To see the diffs on your modified files.  
  
git status
git log --graph
git remote -v
Show fetch and push locations.
git remote show origin

### Submodules
Submodules are repositories within repositories. Try to avoid this, but useful for syncing your vim settings, for example, which will have other git repos attached.  
  
`git clone --recursive git://github.com/foo/bar.git`  
To clone including the submodules.  
  
`git submodule add https://github.com/user/repo`  
To add submodules to an existing project  

`git submodule init`  
Init after adding each time  
  
`git submodule update`
To update your submodules  
  
`git submodule deinit` followed by `git rm name-of-submodule`  
To remove submodule (Git 1.8.5+)  
  
*Fore more advanced git-fu go to http://git-scm.com/book
