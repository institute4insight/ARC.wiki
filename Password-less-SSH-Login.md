Configuring **password-less SSH** is crucial for working across multiple (UNIX) systems. Hereby, "password-less" means that SSH authenticates a connection by using private/public key-pairs from the respective hosts, and won't prompt for a password.
Using the CLI users can easy start prorgams on remote machines with commands like
```
$ ssh remote_host run_analysis.py
```
or copy files back and forth between systems
```
$ scp -r my_data remote_host:/locaal/data/foo
```



## Configure system to allow password-less login
This following outlines the steps to configure 

```
# If `.ssh` doesn't exists
$ ssh-keygen
$ chmod 700 .ssh
$ cat some location/remote_id_rsa.pub >> .ssh/authorized_keys
$ chmod 600 .ssh/authorized_keys
$ restorecon -R -v ~/.ssh
```