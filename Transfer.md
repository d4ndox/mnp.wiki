# Transfer

`mnp transfer` sends Monero through `monero-wallet-rpc`.

It supports either Monero payment URIs or explicit address/amount pairs.

## Payment URI

Send a single payment URI:

```bash
mnp transfer 'monero:ADDRESS?tx_amount=0.000000066565'
```

Send multiple payment URIs in one transaction:

```bash
mnp transfer \
    'monero:ADDRESS1?tx_amount=0.000000483949' \
    'monero:ADDRESS2?tx_amount=0.000000000006'
```

Each URI is parsed through `monero-wallet-rpc`.

The amount in a Monero URI uses the standard decimal XMR representation.

Example:

```text
tx_amount=0.000000066565
```

corresponds to:

```text
66565 atomic units
```

## Address and amount

A transfer can also be specified directly:

```bash
mnp transfer \
    --address ADDRESS \
    --amount 66565
```

`--amount` is specified in atomic units.

Multiple destinations can be sent in one transaction:

```bash
mnp transfer \
    --address ADDRESS1 --amount 483949 \
    --address ADDRESS2 --amount 6
```

All destinations are included in the same transaction.

## Output

On success, `mnp transfer` prints only the transaction ID:

```text
2c9b0727028f468e878e7c07d13cc4dd369a27c1468054ef4080b7e85c1cd4a3
```

This makes the command easy to use in scripts:

```bash
TXID="$(mnp transfer 'monero:ADDRESS?tx_amount=0.000000066565')"
```

## Payment IDs

An integrated address contains a payment ID.

A transfer containing a payment ID must have exactly one destination.

Allowed:

```bash
mnp transfer \
    'monero:INTEGRATED_ADDRESS?tx_amount=0.000000333333'
```

Also allowed:

```bash
mnp transfer \
    --address INTEGRATED_ADDRESS \
    --amount 333333
```

Not allowed:

```bash
mnp transfer \
    'monero:INTEGRATED_ADDRESS?tx_amount=0.000000333333' \
    'monero:ADDRESS?tx_amount=0.000000066565'
```

Not allowed:

```bash
mnp transfer \
    --address INTEGRATED_ADDRESS --amount 333333 \
    --address ADDRESS --amount 66565
```

The command returns:

```text
mnp transfer: payment ID requires a single destination
```

## Validation

In URI mode, the URI is parsed through `monero-wallet-rpc`.

A URI without an amount is rejected:

```bash
mnp transfer 'monero:ADDRESS'
```

```text
mnp transfer: URI amount is required
```

Invalid URI input is rejected:

```bash
mnp transfer foo
```

```text
mnp transfer: invalid Monero URI 'foo'
```

In address mode, addresses and atomic-unit amounts are validated locally before the transfer RPC is sent.

## Verify outgoing transfers

Outgoing transfers can be checked with:

```bash
mnp transactions --out
```

For a multi-destination transfer, each destination is shown on a separate row with the same transaction ID.

Example:

```text
TYPE  TXID      AMOUNT  CONFIRMATIONS  HEIGHT  LOCKED  ADDRESS   SUBADDR_INDEX
out   <TXID>    777777  1              ...     true    ADDRESS1  -
out   <TXID>    888888  1              ...     true    ADDRESS2  -
```

## Usage

```text
mnp transfer URI [URI ...]

mnp transfer --address ADDRESS --amount AMOUNT
             [--address ADDRESS --amount AMOUNT ...]
```
