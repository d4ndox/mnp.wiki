<img width="128" height="128" alt="mnplogo" src="https://github.com/user-attachments/assets/995c5137-1696-45cf-bf0b-5bdfebff3c6f" />

## Monero Named Pipes 

Monero named pipes (mnp) is a lightweight wallet designed to monitor incoming payments within a Unix shell environment. It uses named pipes for interaction, creating a set of files and directories within a specified working directory. Default: */tmp/mywallet/*.


```bash
/tmp/mywallet/

transactions
 ├── txid_1
 │   └── "subaddress_1"
 ├── txid_2
 │   └── "subaddress_2"
 └── txid_3
     └── "paymentId_1"
```
It enables users to control and track incoming payments through command-line tools.

<img width="1014" height="233" alt="mnp" src="https://github.com/user-attachments/assets/8dede50b-011d-41cc-a00e-aad4a9eeee9b" />


## Information

Licence: »MIT«

Author: »Unknown« (d4ndo)

```bash

     __
w  c(..)o     (
 \__(-)     __)
     /\    (
    /(_)___)
   w /|
    | \
   m  m | Monero Named Pipes.
```

mnp is a hobby project. Fun has the highest priority.