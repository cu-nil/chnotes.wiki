### Attaching a Volume
- Create a volume from the AWS panel
- SSH into your instance
- run `lsblk` "to view your available disk devices and their mount points"
- You will likely need to create a file system on a new drive. Run `sudo file -s /dev/xvdf` to list system type.

### Automate attachment on server reboot
### Nightly Backup to Glacier
### Growing Volumes
- Stop instance (through the AWS panel)
- Detach volume (in AWS panel)
- Make a snapshot of the old volume (in AWS panel)
- Create a new, larger volume form the snapshot. Make sure it is in the same zone.
- Attach new volume.
- Log into the server. Run `$ e2fsck -f /dev/sdx2` to check the file system on the new block.
- Run `$ resize2fs -p /dev/sdx2` to resize.
- Run `$ e2fsck -f /dev/sdx2` and `$ tune2fs -l /dev/sdx2` for diagnostics. `e2fsck` might be in `/sbin`.
- Mount the volume by running `$ mount /dev/sdx2 /mnt/ebs2`
- `$ df -h` to see disk space usage

#### Sources + Useful Links
- [http://web.archive.org/web/20140118041157/http://edoceo.com/blog/2009/02/amazon-ebs-how-to-grow-storage]
- [http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-using-volumes.html]
