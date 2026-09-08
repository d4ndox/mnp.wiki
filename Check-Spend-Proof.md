## Check Spend Proof

```bash
mnp spend-proof \
    --signature "$(cat monero_spend_proof)" \
    563bd8ddd9a03adec948673aee6d8ed87b400662d8dab81d19404c6f59da4fa3
```

Or using stdin:

```bash
echo 563bd8ddd9a03adec948673aee6d8ed87b400662d8dab81d19404c6f59da4fa3 |
    mnp spend-proof --signature "$(cat monero_spend_proof)"
```

With a message:

```bash
mnp spend-proof \
    --message "test" \
    --signature "$(cat monero_spend_proof_message)" \
    563bd8ddd9a03adec948673aee6d8ed87b400662d8dab81d19404c6f59da4fa3
```

Returns:

```text
true
```

or:

```text
false
```

The exit status can also be checked:

```bash
if echo "$TXID" |
    mnp spend-proof --signature "$SIGNATURE" >/dev/null; then
    echo "valid signature"
else
    echo "invalid signature"
fi
```

## Check Tx Proof

```bash
mnp tx-proof \
    --address "$ADDRESS" \
    --signature "$(cat monero_tx_proof)" \
    "$TXID"
```

Or using stdin:

```bash
echo "$TXID" |
    mnp tx-proof \
        --address "$ADDRESS" \
        --signature "$(cat monero_tx_proof)"
```

Returns:

```text
true
```

or:

```text
false
```

The exit status can also be checked:

```bash
if echo "$TXID" |
    mnp tx-proof \
        --address "$ADDRESS" \
        --signature "$SIGNATURE" >/dev/null; then
    echo "valid signature"
else
    echo "invalid signature"
fi
```
