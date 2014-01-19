In this configuration we will attach Elastic Blocks, make sure the blocks are attached automatically on server restart, and set up regular snapshots for backup. Assumes Linux-based instances.
### Mount Drives 
+ Create symbolic link:  
```ln -s target_path link_path```
[1]: Test
+ Mount:  
in ```etc/rc.local```*    
```mkdir /mnt/ebs-reviews```  
```mount /dev/xvdh /mnt/ebs-reviews```
   
\* I had a bad time doing this in ```fstab```, if the instance hangs on boot when the volume fails to mount  
\*\* if you brick ```fstab``` reattach the root volume to another instance and revert ```fstab```

### Elastic Block Backup
Instructions ported from [here](http://blog.cloudreach.co.uk/2011/01/elastic-ip-on-boot-not-too-much-of_17.html).  
You can save a lot of money by stopping your instance in-between sessions. In this case, the idea would be to have an always-on micro "control" instance to run backup cron jobs on other servers. Automated backup requires:  
+ ```boto```
+ ```aws-snapshot-tool```  
+ create SNS notifications, subscribe from the AWS console  
+ configure the cron job  
```sudo crontab -e```*  
  
\*crontab log at /var/log  
\** sudo crontab and crontab are not the same thing
