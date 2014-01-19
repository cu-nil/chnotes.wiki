Instruction assume Debian 64bit

- Launch your new instance  
- Associate an elastic IP (it will save you time later)  ]
- Create a security group
- 
Use `$ ssh -vi path/to/keys.pem admin@instance`. The instructions read "You must use an SSH client to access this instance, authenticating with your SSH key as the user 'admin'; you may then use 'sudo -i' to gain root (administrator) privileges."

4. Create your users + groups. Add yourself to sudo.  

5. Optionally, remove key requirement (for people to login with id/password only).  

6. Mount volumes.

7. When the server stops, the drives will unmount. Fix this.  

8. Setup regular backups to Glacier.