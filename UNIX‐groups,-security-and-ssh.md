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