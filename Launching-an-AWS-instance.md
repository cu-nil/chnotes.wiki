Instruction assume Debian 64bit

- Launch your new instance  

- Associate an elastic IP (it will save you time later)  

- Create a security group in AWS console. Permit all sources (0.0.0.0/0) or specified source (any public IP address range). Click "Add Rule" to add it into the list and don't forget to "Apply Rule Changes".

- Use `$ ssh -vi path/to/keys.pem admin@instance`. The instructions read "You must use an SSH client to access this instance, authenticating with your SSH key as the user 'admin'; you may then use 'sudo -i' to gain root (administrator) privileges."

- Create your users + groups. Add yourself to sudo.  

- Optionally, remove key requirement (for people to login with id/password only).  

- Mount volumes.

- When the server stops, the drives will unmount. Fix this.  

- Setup regular backups to Glacier.
