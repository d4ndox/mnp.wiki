# ~/.mnp.ini

The config file makes things easier. It is used by `mnp`, `mnpd` and `mnp-payment`.

```bash
; Monero named pipes (mnp)
; Configuration file for mnp.

[rpc]                           ;rpc host configuration
user = username                 ;rpc user
password = password             ;rpc password
host = 127.0.0.1                ;rpc ip address or domain
port = 18083                    ;rpc port

[mnp]                           ;general mnp configuration
verbose = 0                     ;verbose mode
account = 0                     ;choose account

[cfg]                           ;workdir configuration
workdir = /tmp/mywallet         ;wallet working directory
mode = rwx------                ;permission of workdir rwxrwxrwx
pipe = rw-------                ;permission of pipes rwxrwxrwx
```
# ~/.monero-wallet-rpc.cfg

```bash
# Monero Wallet RPC Configuration File

# RPC Server Settings
rpc-bind-ip=127.0.0.1
rpc-bind-port=18083

# RPC Authentication
rpc-login=username:password

# Wallet File Path
wallet-file=mywallet
# Wallet password - 
password=mywalletpassword

# Transaction Notification
# One confirmation.
tx-notify=/usr/local/bin/mnp --confirmation 1 %s
# notify if detected in txpool.
# tx-notify=/usr/local/bin/mnp --notify-at 1 %s

# Run as daemon
detach=1

# Prompt for Password
# prompt-for-password=1
```

# ENV Variables (OPTIONAL)
```bash
export MNP_POLL_INTERVAL=5
```