## Tmux + Wemux Cheat Sheet

### Servers  
`wemux foo` to create session  
`chmod 1777 /tmp/wemux-host`you might have to fix permissions  
`wemux join foo` to join a server and then `wemux attach` or just `wemux`  
`C-b d` to detach from the server  

### Window Handling*
*windows are kind of like desktops in GUI world  
  
`C-b c` (create new window)  
`C-b ,` (rename window)  
`C-b n` (Move to the next window)  
`C-b p` (Move to the previous window)  
`C-b l` (Move to the previously selected window)  

### Pane Handling*
*panes are kind of like windows in GUI world  
  
`C-b -` (Split the window vertically)  
`C-b \` “split-window” (Split window horizontally)  
`C-b o` (Goto next pane)  
`C-b q` (Show pane numbers, when the numbers show up type the key to goto that pane)  
`C-b {` (Move the current pane left)  
`C-b }` (Move the current pane right)  
`C-b x` kill pane  
`C-b [` history + vi browsing mode  
