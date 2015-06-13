### Basics
- Use SSH instead of HTTPS to avoid storing unencrypted credentials locally (or logging in with every push / pull). Follow the instructions here to [set up ssh](https://help.github.com/articles/generating-ssh-keys). SSH will allow you to use your keyring on a Mac or do `ssh-add` on Debian linux once per session.

- To clone a project without the top directory run `$ git clone PATH .` But that will only work for an empty directory. If the directory is not empty follow the `git init` route (as you would with a new repo and `remote add origin` as usual.

- `git add -A` to add all untracked files and directories  

### Create a new branch identical with the old one

```
git checkout -b new_branch old_branch
git push origin new_branch
```

### GitHub Pages
### Wikis
- Add your wiki to the repo as a submodule by running `$ git submodule add -b master [URL to Git repo].wiki.git`. The submodule allows you to edit the wiki locally, in markdown. Use [gollum](https://github.com/gollum/gollum) to preview locally, if needed.
- Note that the submodule points to a specific revision. Make changes and commit / push in the submodule as usual. Run `$ git submodule update --remote` in the parent directory to update the pointer to the correct revision.
- This will mean that for every change in the wiki you have to push twice, once to the wiki (from the submodule directory) and once to the main repository, from the root repo folder.
- The wiki tool on gitHub will always have the latest revision.
- If the head gets detached run `$ git checkout master` in the submodule directory.

### Merge Conflicts

- Install *p4merge* on Mac, *WinMerge* on Windows, or *Meld* on Linux.
- run `git config --global merge.tool p4merge` to set your default merge tool
- `git mergetool` after "unable to merge" errors




