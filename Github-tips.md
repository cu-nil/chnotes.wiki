### Shortcuts
- `git add -A` to add all untracked files and directories  

### GitHub Pages
### Wikis
- Add your wiki to the repo as a submodule by running `$ git submodule add https://github.com/username/project.wiki.git wiki`. The submodule allows you to edit the wiki locally, in markdown. Use [gollum](https://github.com/gollum/gollum) to preview locally, if needed.

### Merge Conflicts

- Install *p4merge* on Mac, *WinMerge* on Windows, or *Meld* on Linux.
- run `git config --global merge.tool p4merge` to set your default merge tool
- `git mergetool` after "unable to merge" errors