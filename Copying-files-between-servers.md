## scp 
### remote \> local

!!! It seems obvious in retrospect, but you have to initiate BOTH from your **local** terminal  

`$ scp your_username@remotehost.edu:path/to/foobar.txt /some/local/directory`  

The path to `foobar.txt` begins from your remote home directory (the stuff after the colon). 

### local \> remote
`$ scp foobar.txt your_username@54.227.250.66:some/path/on/your/server`  
This will copy the file from your current local directory to some path on your your remote, starting with the home directory for `your_username`. Use -r flag to move a directory vs. file.

### with keys
`$ scp -i /path/keys.pem source target` 

## rsync

## wget
