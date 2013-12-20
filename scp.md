## Copying files w/ SCP

`Enter` + `~` + `ctrl-z` to suspend ssh  
`fg` to resume  

### remote \> local

!!! It seems obvious in retrospect, but you have to do this in your *local* terminal  

`$ scp your_username@remotehost.edu:foobar.txt /some/local/directory`  

It is easiest to `cp` foobar.txt into your home directory  
run `$ cp foobar.txt ~`

### local \> remote
`$ scp foobar.txt your_username@54.227.250.66:`  
This will copy the file to your home directory. Use -r flag to move a directory vs. file.

### with keys
`$ scp -i /path/keys.pem source target` 

