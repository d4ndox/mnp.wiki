## *UNIX*-groups / restricted user.

To enhance the security of mnp (Monero Named Pipes) using Unix groups, you can follow these steps:

Creating a new group and user for Monero Named Pipes.

```bash
sudo useradd mnp
sudo groupadd mnp-group
sudo usermod --append -G mnp-group mnp
#To refresh your login permissions
su -l mnp
```

Set permissions on mnp commands:

```bash
# Set permissions on mnp commands
sudo chown mnp:mnp-group /usr/local/bin/mnp /usr/local/bin/mnpd /usr/local/bin/mnp-payment
sudo chmod 750 /usr/local/bin/mnp /usr/local/mnpd /usr/local/bin/mnp-payment
```

Assign ownership and permissions to mnp directories:

```bash
# To assign ownership and permissions to MNP directories edit the files ~/.mnp.ini
vim ~/.mnp.ini
[cfg]                           ;workdir configuration
workdir = /tmp/mywallet         ;wallet working directory
mode = rwx------                ;permission of workdir rwxrwxrwx
pipe = rw-------                ;permission of pipes rwxrwxrwx

# sg is only called once:
# another call of sg wont be necessary 
# as long as /tmp/mywallet is existing.
sg mnp-group -c "mnp --init"
```

mnp --init will also set the S_ISGID flag.
S_ISGID:  The new directory will inherit the group ownership from its parent-group-ID from now on.