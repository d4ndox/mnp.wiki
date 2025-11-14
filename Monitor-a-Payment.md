## Monitor /tmp/wallet/transactions

```bash
#!/bin/bash
WATCHDIR="/tmp/mywallet/transactions"

known=""

# Function to handle reading from a pipe
read_pipe() {
    local dir="$1"
    local file="$2"
    local amount

    # Set timeout for cat command (125 minutes)
    if ! amount=$(timeout 125m cat "${dir}/${file}"); then
        # Handle timeout - write to syslog and exit
        echo "Timeout occurred while reading from $file" >&2
        logger "Timeout occurred while reading from $file"
        exit 1
    fi

    echo "Received from $file: $amount"
}

while true; do
    for fifo in $(find "$WATCHDIR" -type p 2>/dev/null); do
        if [[ ! "$known" =~ "$fifo" ]]; then
            echo "New transaction detected: $fifo"
            known="$known $fifo"
            (
                read_pipe "$(dirname "$fifo")" "$(basename "$fifo")"
            ) &
        fi
    done
    sleep 1
done
```

## Monitor /tmp/wallet/bc_height
requires `mnpd` _running_
```bash
#!/bin/bash

FILE="/tmp/mywallet/bc_height"

inotifywait -m -e close_write "$FILE" --format '%w %e %f' | while read path action file; do
        bcheight=$(cat "$FILE")
        echo "$bcheight"
done
```

## Monitor /tmp/wallet/balance
requires `mnpd` _running_
```bash
#!/bin/bash

FILE="/tmp/mywallet/balance"

inotifywait -m -e close_write "$FILE" --format '%w %e %f' | while read path action file; do
        balance_piconero=$(cat "$FILE")
        balance_monero=$(echo $balance_piconero 1000000000000 | awk '{ printf "%.12f\n", $1 / $2 }')
        echo "$balance_monero"
done
```

## Monitor /tmp/wallet/txid

```bash
#!/bin/bash

TX="/tmp/mywallet/transactions"
FIFO="/tmp/mywallet/txid"

echo "Waiting for incoming transaction in $FIFO ..."

while true; do
    if read -r txid address <"$FIFO"; then
        piconero=$(cat "$TX/$txid/$address")
        x=$(echo $piconero 1000000000000 | awk '{ printf "%.12f\n", $1 / $2 }')
        echo "Received $x XMR"
    fi
done
```

## Monitor /tmp/wallet/double_spend_alert

```bash
#!/bin/bash

FIFO="/tmp/mywallet/double_spend_alert"

echo "Waiting for alert in $FIFO ..."

while true; do
    if read -r txid address <"$FIFO"; then
        echo "Alert at: $txid $address"
    fi
done
```

## Monitor /tmp/mywallet/rpc_connection_alert

```bash
#!/bin/bash

FIFO="/tmp/mywallet/rpc_connection_alert"
FALLBACK_IP="192.168.1.202"
MNP="/usr/local/bin/mnp"

while true; do
    if read -r txid < "$FIFO"; then
        [ -z "$txid" ] && continue
        $MNP --retry --rpc_host "$FALLBACK_IP" --notify-at 1 "$txid"
    fi
done
```