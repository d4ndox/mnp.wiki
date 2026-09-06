## Check Spend Proof

```bash
mnp spend-proof --signature $(cat monero_spend_proof) 563bd8ddd9a03adec948673aee6d8ed87b400662d8dab81d19404c6f59da4fa3
# OR 
echo 563bd8ddd9a03adec948673aee6d8ed87b400662d8dab81d19404c6f59da4fa3 | mnp spend-proof --signature $(cat monero_spend_proof)
```
Returns : **true** OR **false**

You can also test for the return value of mnp. (pipe the output to /dev/null)
```bash
mnp spend-proof --message "test" --signature $(cat monero_spend_proof_message) 563bd8ddd9a03adec948673aee6d8ed87b400662d8dab81d19404c6f59da4fa3
# OR
echo 563bd8ddd9a03adec948673aee6d8ed87b400662d8dab81d19404c6f59da4fa3 | mnp spend-proof --signature $(cat monero_spend_proof)
if [ $? -eq 0 ]; then
    echo "valid signature"
else
    echo "invalid signature"
fi
```

## Check Tx Proof

```bash
mnp tx-proof --address 7AwVkvn6ewgMVGzT7VGHv69bKT7kf7ULDViSC6tv1Ad9XyYiv4gwXSL91tXheG9GGWbm6kZbS2uZQSABY72vyAuKGNCeQSu --signature $(cat monero_tx_proof) 563bd8ddd9a03adec948673aee6d8ed87b400662d8dab81d19404c6f59da4fa3
#OR
echo 563bd8ddd9a03adec948673aee6d8ed87b400662d8dab81d19404c6f59da4fa3 | mnp tx-proof --address 7AwVkvn6ewgMVGzT7VGHv69bKT7kf7ULDViSC6tv1Ad9XyYiv4gwXSL91tXheG9GGWbm6kZbS2uZQSABY72vyAuKGNCeQSu --signature $(cat monero_tx_proof)
```

Returns: `true` or `false`.

The exit status can be used by shell scripts:

```bash
if echo "$TXID" |
    mnp tx-proof \
        --address "$ADDR" \
        --signature "$SIGN" >/dev/null; then
    echo "valid signature"
else
    echo "invalid signature"
fi
```

## Example Script

```bash
#!/bin/bash

# Check if the signature file is provided
if [ -z "$1" ]; then
    echo "Error: No signature file provided."
    echo "Usage: $0 <signature_file>"
    exit 1
fi

# Check if the signature file exists
if [ ! -f "$1" ]; then
    echo "Error: Signature file '$1' does not exist."
    exit 1
fi

FILE=$1
TXID=563bd8ddd9a03adec948673aee6d8ed87b400662d8dab81d19404c6f59da4fa3
ADDR=7AwVkvn6ewgMVGzT7VGHv69bKT7kf7ULDViSC6tv1Ad9XyYiv4gwXSL91tXheG9GGWbm6kZbS2uZQSABY72vyAuKGNCeQSu
SIGN=$(cat "$FILE")
PICO=1000000000000

ret=$(echo "$TXID" | mnp tx-proof --address "$ADDR" --signature "$SIGN")
if [ $? -eq 0 ]; then
    echo "Valid signature"
else
    echo "Invalid signature"
    exit 1
fi

confirmation=$(echo "$ret" | cut -d$'\t' -f1)
received=$(echo "$ret" | cut -d$'\t' -f2)

echo "Confirmation: $confirmation"
echo -e "$received \033[38;2;76;76;76mpicoX\033[38;2;255;102;0mM\033[38;2;76;76;76mR\033[0m"
echo "$received" | awk -v PICO="$PICO" '{ printf "%.12f \033[38;2;76;76;76mX\033[38;2;255;102;0mM\033[38;2;76;76;76mR\033[0m\n", $1 / PICO }'
exit 0
```