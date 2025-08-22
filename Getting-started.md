Getting started is the **hardest part**. It requires patience and some preparation.
Below is a checklist to make it easier for you:

## Checklist
_It is recommended to use a view only wallet, because it's a hot wallet._

### Prepare
- [ ] Download Monero command-line tools @ getmonero.org (comes with monero-wallet-cli, monerod and monero-wallet-rpc),
- [ ] Generate a new wallet `monero-wallet-cli --generate-new-wallet mywallet`,
- [ ] Generate a view only wallet [OPTIONAL] `./monero-wallet-cli --generate-from-view-key view-only-wallet` [OPTIONAL],
- [ ] Compile mnp. See ([build mnp](https://github.com/d4ndox/mnp/wiki/Build-mnp.)).
### Configure
_To ensure that communication between monero-wallet-rpc and mnp works well, the configuration files should be coordinated._
See ([config files](https://github.com/d4ndox/mnp/wiki/Config-files)):
- [ ] Edit the config file `vim ~/.monero-wallet-rpc.cfg`,
- [ ] Edit the config file `vim ~/.mnp.ini`.
### Run
- [ ] Start `mnp --init` it creates the working directory `/tmp/mywallet`,
- [ ] Start `monerod`. It keeps the blockchain in sync,
- [ ] Start `monero-wallet-rpc --config-file ~/.monero-wallet-rpc.cfg"`. It listens on rpc port and takes care of your wallet.
_Don't forget to enter your wallet password_,
- [ ] Optional start `mnpd --verbose`. If you are interested in _bc_height_ and _total_balance_.

#### Example:
```bash
$ mnp --init
$ monerod
$ monero-wallet-rpc --config-file ~/.monero-wallet-rpc.cfg
$ mnp-payment --list
```
If `mnp-payment --list` fails, adapt rpc configuration in `~/.mnp.ini`

### Next Step
The next step from here is to [setup a payment](https://github.com/d4ndox/mnp/wiki/Setup-a-payment)
and [monitor a paymnet](https://github.com/d4ndox/mnp/wiki/Monitor-a-payment).
