## Copying files w/ SCP

`Enter` + `~` + `ctrl-z` to suspend ssh  
`fg` to resume  

### From Remote to Local

!!! It seems obvious in retrospect, but you have to do this in your *local* terminal  

`$ scp your_username@remotehost.edu:foobar.txt /some/local/directory`

### From Local to Remote
`$ scp foobar.txt your_username@54.227.250.66:`  
This will copy the file to your home directory. Use -r flag to move a directory vs. file.

### With Keys
`$ scp -i /Users/user/path/keys.pem user@ec2-XX-XX-XXX-XXX.compute-1.amazonaws.com:/home/denten/pydata-book/foobar.txt /Users/denten/Downloads/`  

