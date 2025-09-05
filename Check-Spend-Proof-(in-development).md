## Check Spend Proof

```bash
mnp --spend-proof --signature $(cat monero_spend-proof) 11ed34037e69d7f3b17803c836b467f439f02463d47612a8685d3bfd0efbc6e9
# OR 
echo 11ed34037e69d7f3b17803c836b467f439f02463d47612a8685d3bfd0efbc6e9 | mnp --spend-proof --signature $(cat monero_spend-proof)
```
Returns : true or false

```bash
mnp --spend-proof --message "test" --signature $(cat spend_proof_message) d92f0f04e275df7137cad55cd984ecd64733aae77e58dd5099a8fce0c83e3c31 > /dev/null
if [ $? -eq 0 ]; then
    echo "valid signature"
else
    echo "invalid signature"
fi
```


```bash
#!/bin/bash

if [ -z "$1" ]; then
    echo "transactionid is missing."
    exit 1
fi

transactionid="$1"

echo $transactionid | ./mnp --spend-proof --signature $(cat monero_spend_proof)
if [ $? -eq 0 ]; then
    echo "good signature: $transactionid"
    else
    echo "bad signature: $transactionid" 
fi
```
