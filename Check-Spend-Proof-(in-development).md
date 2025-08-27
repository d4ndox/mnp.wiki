## Check Spend Proof

```bash
echo ff302c0df12b76118531cce1a95920c707ef7795893911f0e07fe78b61473967 | ./mnp --spend-proof --message "First Payment" --signature $(cat monero_spend_proof)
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
    echo "bad signature: $transactionid"
    else
    echo "good signature: $transactionid" 
fi
```
