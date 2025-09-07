## Change the color of pipe using ls

You might consider changing the default color for a pipe in the 'ls' configuration by adding this to your bashrc:
```bash
 echo 'LS_COLORS=$LS_COLORS:"pi=00;35"' >> ~/.bashrc
```
The default color of named pipes set by Ubuntu or Debian is a pain:

## Close mnp

Close the working directory /tmp/myallet/. If you stopped all monitoring, you might want to close the workdir. (optional)

```bash
# remove the workdir /tmp/mywallet
$ mnp --cleanup
```
## Command line option
### mnp

mnp is called from monero-wallet-rpc --tx-notify or some other source that provides you with an incoming transaction ID.

```bash
Usage: mnp [OPTION] [TXID]

   [TX_ID]
	   TXID is the transaction identifier passed from
	   monero-wallet-rpc --tx-notify or some other source.

  --account [ACCOUNT]
           Monero account number. 0 = default.

  --notify-at [0,1,2,3] default = confirmed
           0, none
           1, txpool
           2, confirmed
           3, unlocked

  --confirmation [n]
           amount of blocks needed to confirm transaction.

  ########################################################

  --spend-proof
           check spend proof. SIGNATURE is required.

  --tx-proof
           check transaction proof. SIGNATURE and ADDRESS is required.

  --signature [SIGNATURE]
           signature is required by --tx-proof or --spend-proof.

  --address [ADDRESS]
           receiving address is required by --tx-proof.

  --message [MESSAGE]
           optinal used by --tx-proof or --spend-proof.

  ########################################################

  --init
           create workdir for usage.

  --cleanup
           delete workdir.
```

### mnp-payment

mnp-payment is used to prepare a payment.

```bash
Usage: mnp-payment [OPTION] [PAYMENT_ID]

  [PAYMENT_ID]
		PAYMENT_ID is a 16 hex unique char to
		identify the payment. Returns an
		integrated address.

  -a  --account [ACCOUNT]
               Monero account number. 0 = default.

  -l, --list
               list all subaddresses + address_indices.

  -s  --subaddr [INDEX]
               returns subaddress on INDEX.

  -n  --newaddr
               returns a new created subaddress.

  -x  --amount [AMOUNT]
               AMOUNT is specified in piconero.
               returns a URI string.
```

### mnpd (daemon)

mnpd listens for changes from monero-wallet-rpc and notifies the user at /tmp/mywallet

```bash
Usage: mnpd [OPTION]

  -a  --account [ACCOUNT]
               Monero account number. 0 = default.

  -w, --workdir
               open Monero Named Pipes here.
```