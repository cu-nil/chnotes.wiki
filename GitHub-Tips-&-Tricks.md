All instructions assume Debian-derived Linux, but will probably work on a Mac

* Use SSH instead of HTTPS to avoid logging in with every push / pull. To [set up ssh](https://help.github.com/articles/generating-ssh-keys):  
```$ ssh-keygen -t rsa -C "your_email@example.com"```  
add key to GitHub settings  
test by running ```$ ssh -T git@github.com```  
add key to keyring by [running](http://www.solomonson.com/content/setting-ssh-agent-ask-passphrase-only-once) ```$ ssh-agent bash``` then ```$ ssh-add```  
  
* Clone the project wiki as a submodule into the existing repo  
```$ git submodule add git@github.com:denten/.dotfiles.wiki.git``` 

* Clone a project without the top directory  
```git@github.com:dhcolumbia/litforum.git .``` use the period if the local directory is empty  
if the current folder is not empty run  
```git init```  
```git remote add origin git@github:me/name.git```  
```git pull origin master```
