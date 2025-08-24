# Enhancing mnp (Monero Named Pipes) Security Using Unix Groups

## Creating a Dedicated Group and User for Monero Named Pipes

### 1. Create a new user and group for mnp:
```bash
sudo useradd mnp
sudo groupadd mnp-group
sudo usermod --append -G mnp-group mnp
```

### 2. Refresh your login permissions:
```bash
su -l mnp
```

## Setting Permissions on mnp Commands

### 1. Assign ownership and permissions to mnp commands:

```bash
sudo chown mnp:mnp-group /usr/local/bin/mnp /usr/local/bin/mnpd /usr/local/bin/mnp-payment
sudo chmod 750 /usr/local/bin/mnp /usr/local/mnpd /usr/local/bin/mnp-payment
```
Add the following configuration to the ~/.mnp.ini file:
```bash
[cfg]                           ;workdir configuration
workdir = /tmp/mywallet         ;wallet working directory
mode = rwx------                ;permission of workdir rwxrwxrwx
pipe = rw-------                ;permission of pipes rwxrwxrwx
```
### 2. Initialize the mnp environment:

```bash
sg mnp-group -c "mnp --init"
```

Note: The sg command is only called once. Subsequent calls are not necessary as long as /tmp/mywallet exists. The mnp --init command also sets the S_ISGID flag, ensuring that new directories inherit the group ownership from their parent group ID.
