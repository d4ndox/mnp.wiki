## Monero Named Pipes 

Monero named pipes (mnp) is a lightweight wallet designed to monitor incoming payments within a Unix shell environment. It uses named pipes for interaction, creating a set of files and directories within a specified working directory. Default: */tmp/mywallet/*.


```bash
/tmp/mywallet/
├── balance
├── bc_height
├── "double_spend_alert"
├── "rpc_connection_alert"
├── transactions
|   ├── txid_1
|   │   └── "subaddress_1"
|   │   └── "subaddress_2"
|   │   └── "subaddress_3"
|   ├── txid_2
|   │   └── "subaddress_4"
|   └── txid_3
|       └── "paymentId_1"
└── "txid"
```
It enables users to control and track incoming payments through command-line tools.

## Intern
Monero Named Pipes uses the »monero-wallet-rpc« API to communicate with the Monero wallet. 

```bash
+---------+             +-------------------+              +-----+
|         | +---------> |                   | +----------> |     |
| monerod | 18081/18082 | monero wallet rpc |  18083 rpc   | mnp |
|         | <---------+ |                   | <----------+ |     |
+----+----+             +-------------------+              +--+--+
     |                  |                                     |
     v                  |  +-------------+                    v
   +-+-+                |  |             |                 +/tmp/mywallet
   |   |                +->+  My wallet  |                 |
   +-+-+                   |             |                 +-+double_spend_alert
     |                     +-------------+                 |
   +-+-+                                                   +-+transactions
   |   |                                                   | |
   +-+-+                                                   | +-+txid1
     |                                                     |   |
                                                           |   +-+paymentID1
 Blockchain                                                |
                                                           ...
```


1. monerod. Keeps the blockchain in sync,
2. monero-wallet-rpc. Listens on rpc port and takes care of your wallet,
3. mnp-payment or mnp talk to monero_wallet_rpc.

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