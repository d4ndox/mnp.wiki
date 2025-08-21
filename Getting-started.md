Getting started is the **hardest part**. It requires patience and some preparation.
Below is a checklist to make it easier for you:

## Checklist
_It is recommended to use a view only wallet, because it's a hot wallet._

### Prepare
- [ ] Download Monero command-line tools @ getmonero.org (comes with monero-wallet-cli, monerod and monero-wallet-rpc),
- [ ] Generate a new wallet `monero-wallet-cli --generate-new-wallet mywallet`,
- [ ] Generate a view only wallet [OPTIONAL] `./monero-wallet-cli --generate-from-view-key view-only-wallet` [OPTIONAL].
### Configure
_To ensure that communication between monero-wallet-rpc and mnp works well, the configuration files should be coordinated._
- [ ] Edit the config file `~/.monero-wallet-rpc.cfg`,
- [ ] Edit the config file `~/.mnp.ini`.
### Run
- [ ] Start `mnp --init` it creates the working directory `/tmp/mywallet`,
- [ ] Start `monerod`. It keeps the blockchain in sync,
- [ ] Start monero-wallet-rpc --tx-notify "/usr/bin/mnp %s". It listens on rpc port and takes care of your wallet,
- [ ] Optional start `mnpd --verbose`. If you are interested in _bc_height_ and _total_balance_.
Example:
```bash
monero-wallet-rpc --tx-notify "/usr/local/bin/mnp --confirmation 1 %s" --rpc-bind-ip 127.0.0.1 --rpc-bind-port 18083 --rpc-login 
```
### Configure

- [ ] ~/.mnp.ini

```bash
$ mnp --init
$ monerod
$ monero-wallet-rpc --tx-notify "/usr/local/bin/mnp --confirmation 1 %s" --rpc-bind-ip 127.0.0.1 --rpc-bind-port 18083 --rpc-login username:password --wallet-file mywallet --prompt-for-password
$ mnp-payment --list
```

If `mnp-payment --list` fails, adapt rpc configuration in `~/.mnp.ini`
