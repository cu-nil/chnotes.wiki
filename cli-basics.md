## Basic Command Line Knowledge
### Level 1: Where am I?
tab complete everything!, `pwd`, `ls`, `cd Directory/`, `cd ..`, `cd ~`, `cd /` 

Bonus: `pushd`, `popd`, `cd -`

### Level 2: Files and folders
`man` everything!, `mkdir`, `touch`, `cp`, `mv`, `rm -ri`, flags!, renaming w/ `mv` 

### Level 3: Search
up and down to cycle through history, `history`, pipes!, `history | less`, `history | grep "test.txt"`, `nano`, `cat`

Bonus: `ctrl-r`, repeat to cycle

### Level 4: Advanced
`grep`, `find`, `awk`

Note the complimentary use of `-print0` and `-0` to handle white spaces in file names.
`find -name "*.pdf" -print0 | xargs -0 lpr`

## Misc Notes
### Files and Folders 
- `ls *.md | wc -l` to count the number of .md files in a directory
- to flatten directories in zsh run something like `mv folder-name/*/**/*(.markdown) .`

### Symbolic links
- Specifying symbolic links with just the target will implicitly create the link in the current directory (works for folders as well. Something like: `$ ln -s gDrive/Articles/` will create `Articles@`
