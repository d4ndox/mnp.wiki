# Getting Started

Getting started requires a few preparation steps.

It is recommended to use a view-only wallet because the wallet used with `monero-wallet-rpc` is a hot wallet.

## Checklist

### Prepare

* Download the Monero command-line tools from [[getmonero.org](https://www.getmonero.org/downloads/)](https://www.getmonero.org/downloads/). The package includes `monero-wallet-cli`, `monerod` and `monero-wallet-rpc`.
* Generate a wallet:

```bash
monero-wallet-cli --generate-new-wallet mywallet
```

* Optionally generate a view-only wallet:

```bash
monero-wallet-cli --generate-from-view-key view-only-wallet
```

* Compile and install `mnp`. See [Build mnp](Build-mnp.).

### Configure

Run:

```bash
./setup.sh
```

`setup.sh` selects the wallet and network and creates the configuration under:

```text
~/.config/mnp/
```

During setup, choose the number of confirmations used for transaction notification:

```text
Confirmations [0]:
```

* `0` — notify when the transaction is detected in the txpool
* `1` or more — notify after the selected number of confirmations

For compatibility with the current `mnp` binary, `setup.sh` also creates:

```text
~/.mnp.ini -> ~/.config/mnp/mnp.ini
```

### Run

Start `monerod` and `monero-wallet-rpc`:

```bash
./start.sh
```

Initialise the `mnp` working directory:

```bash
mnp init
```

Check the connection:

```bash
mnp balance
```

### Stop

Stop `monero-wallet-rpc`:

```bash
./stop.sh
```

`monerod` continues running by default.

To stop both:

```bash
./stop.sh --all
```

### Next Step

The next step is to [Set Up a Payment](Setup-a-Payment) and [Monitor a Payment](Monitor-a-Payment).