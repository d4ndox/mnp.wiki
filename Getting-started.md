Getting started is the hardest part. It requires patience and some preparation.
To make it easier for you, here is a checklist:

## Checklist
Monero Named Pipes uses monero-wallet-rpc which comes with the Monero Command-line Tools. Download @ getmonero.org.
It is recommended to use a view only wallet, because it's a hot wallet.
- [ ] Download Monero command-line tools @ getmonero.org (comes with monero-wallet-cli, monerod and monero-wallet-rpc)
- [ ] Generate a new wallet `monero-wallet-cli --generate-new-wallet mywallet`
- [ ] Generate a view key wallet [OPTIONAL] ./monero-wallet-cli --generate-from-view-key myviewwallet [OPTIONAL]

- [ ] Step 1) Start monerod. It keeps the blockchain in sync.
- [ ] Step 2) Start monero-wallet-rpc --tx-notify "/usr/bin/mnp %s". It listens on rpc port and takes care of your wallet.

```bash
$ mnp --init
$ monerod
$ monero-wallet-rpc --tx-notify "/usr/local/bin/mnp --confirmation 1 %s" --rpc-bind-ip 127.0.0.1 --rpc-bind-port 18083 --rpc-login username:password --wallet-file mywallet --prompt-for-password
$ mnp-payment --list
```

If `mnp-payment --list` fails, adapt rpc configuration in `~/.mnp.ini`
