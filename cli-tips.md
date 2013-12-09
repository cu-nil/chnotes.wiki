### Changing directories
- `pushd` and `popd` can be useful alternatives to `cd`, allowing you to navigate the directory stack. But, if you are just toggling between two working directories, `cd -` is much more lightweight.

### Symbolic links
- Specifying symbolic links with just the target will implicitly create the link in the current directory (works for folders as well. Something like: `$ ln -s gDrive/Articles/` will create `Articles@`
