### Attaching a Volume
1. Create a volume from the AWS panel
2. SSH into your instance
3. run `lsblk` "to view your available disk devices and their mount points"
4. You will likely need to create a file system on a new drive. Run `sudo file -s /dev/xvdf` to list system type.

### Nightly Backup to Glacier
### Growing Volumes
1. Stop instance (through the AWS panel)
2. Detach volume (in AWS panel)
3. Make a snapshot of the old volume (in AWS panel)
4. Create a new, larger volume form the snapshot. Make sure it is in the same zone.
5. Attach new volume.
6. Log into the server. Run `$ e2fsck -f /dev/sdx2` to check the file system on the new block.
7. Run `$ resize2fs -p /dev/sdx2` to resize.
8. Run `$ e2fsck -f /dev/sdx2` and `$ tune2fs -l /dev/sdx2` for diagnostics.
9. Mount the volume by running `$ mount /dev/sdx2 /mnt/ebs2`
10. `$ df -h` to see disk space usage

#### Sources + Useful Links
- [http://web.archive.org/web/20140118041157/http://edoceo.com/blog/2009/02/amazon-ebs-how-to-grow-storage]
- [http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-using-volumes.html]