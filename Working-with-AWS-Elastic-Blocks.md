### Attaching a Volume
### Nightly Backup to Glacier
### Growing Volumes
1. Stop instance (through the AWS panel)
2. Detach volume (in AWS panel)
3. Make a snapshot of the old volume (in AWS panel)
4. Create a new, larger volume form the snapshot. Make sure it is in the same zone.
5. Attach new volume.
6. Log into the server. Run `$ (ec2-host) e2fsck -f /dev/sdx2` to check the file system on the new block.
7. Run `$ (ec2-host) resize2fs -p /dev/sdx2` to resize.
8. Run `$ (ec2-host) `e2fsck -f /dev/sdx2` and `$ tune2fs -l /dev/sdx2` for diagnostics.
9. Mount the volume by running `$ mount /dev/sdx2 /mnt/ebs2`
10. `$ df -h` to see disk space usage

[sources]: http://web.archive.org/web/20140118041157/http://edoceo.com/blog/2009/02/amazon-ebs-how-to-grow-storage