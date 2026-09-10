## Monero Named Pipes 

Monero named pipes (mnp) is a lightweight wallet designed to monitor incoming payments within a Unix shell environment. It uses named pipes for interaction, creating a set of files and directories within a specified working directory. Default: */tmp/mywallet/*.


```bash
/tmp/mywallet/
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

## Commands

### Monitoring

| Command | Description |
|---|---|
| `mnp TXID` | Monitor a transaction until the configured notification state is reached. |
| `mnp --retry` | Retry processing a transaction read from stdin without rejecting an already known TXID. |
| `mnp init` | Initialize the named pipes and runtime directory used by mnp. |
| `mnp cleanup` | Remove the named pipes and runtime files created by mnp. |

### Payments

| Command | Description |
|---|---|
| `mnp payment new [--amount AMOUNT]` | Create a new payment request and Monero payment URI. |
| `mnp payment list` | List payment-related wallet information. |
| `mnp payment subaddr INDEX [--amount AMOUNT]` | Create a payment request using an existing subaddress. |
| `mnp payment PAYMENT_ID [--amount AMOUNT]` | Create a payment request using a payment ID. |

### Proofs and Signatures

| Command | Description |
|---|---|
| `mnp spend-proof ...` | Verify a Monero spend proof. Returns `true` or `false`. |
| `mnp tx-proof ...` | Verify a Monero transaction proof. Returns `true` or `false`. |
| `mnp sign [--subaddr INDEX] [MESSAGE]` | Sign arbitrary data using the wallet view key. Reads from stdin if `MESSAGE` is omitted. |
| `mnp verify ADDRESS SIGNATURE [MESSAGE]` | Verify a Monero message signature. Reads from stdin if `MESSAGE` is omitted and returns `true` or `false`. |

### Transactions

Command | Description
-- | --
mnp transactions [OPTIONS] | List wallet transactions. Supports --in, --out, --pending, --failed, and --pool.

### Wallet Information

| Command | Description |
|---|---|
| `mnp balance` | Show the wallet balance in atomic units. |
| `mnp balance --unlocked` | Show the unlocked wallet balance in atomic units. |
| `mnp bc-height` | Show the blockchain height reported by the wallet RPC. |

### Utility

| Command | Description |
|---|---|
| `mnp help` | Show help and available commands. |
| `mnp version` | Show the installed mnp version. |
| `mnp --version` | Show the installed mnp version. |
## Intern
Monero Named Pipes uses the »monero-wallet-rpc« API to communicate with the Monero wallet. 

```bash
+---------+             +-------------------+              +-----+
|         | +---------> |                   | +----------> |     |
| monerod |    18081    | monero wallet rpc |  18084 rpc   | mnp |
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
3. mnp talks to monero_wallet_rpc.

## Information

Licence: »MIT«

Author: »Unknown« (d4ndo)
mnp is a hobby project. Fun has the highest priority.