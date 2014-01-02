### Shortcuts
- `git add -A` to add all untracked files and directories  

### GitHub Pages
### Wikis
- Add your wiki to the repo as a submodule by running `$ git submodule add https://github.com/username/project.wiki.git wiki`. The submodule allows you to edit the wiki locally, in markdown. Use [gollum](https://github.com/gollum/gollum) to preview locally, if needed.

### Vimdiff

- to set vimdiff as default merge tool run
- `ls` to list buffers (they might not be in numerical order)
- target | working copy | merge
- keep the cursor on the working copy, then use `diffget 1` or `diffget 3` (depending on the buffer numbers)
- run `diffupdate` to update highlights
- run `:only` to close the windows