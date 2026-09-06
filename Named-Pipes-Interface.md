<code>mnp</code> exposes Monero transaction events through POSIX named pipes (FIFOs).</p><p>The interface is intentionally text-based and line-oriented so it can be consumed with standard Unix tools such as <code>cat</code>, <code>read</code>, <code>awk</code>, <code>grep</code>, <code>timeout</code>, and shell scripts.</p><p>No JSON parser or additional client library is required.</p><h2>Interface</h2>
Named pipe | Output format | Purpose
-- | -- | --
txid | TXID (PAYMENT_ID \| ADDRESS) | Signals a processed transaction. The payment ID is used when available; otherwise the destination address is used.
rpc_connection_alert | TXID | Signals that the wallet RPC request for the transaction failed.
double_spend_alert | TXID (PAYMENT_ID \| ADDRESS) | Signals that double_spend_seen was reported for the transfer.
Transaction amount FIFO | AMOUNT | Contains the received amount in Monero atomic units.

<h2>Transaction notification</h2><p>Read a processed transaction:</p><pre><code class="language-bash">cat /tmp/mywallet/txid
</code></pre><p>Example output:</p><pre><code class="language-text">5505df7e07a50445242b832e0d6c1522e4261e272f7ccde941ba58c97d932e0f 000000000000002a
</code></pre><p>The first field is the transaction ID.</p><p>The second field is either:</p><pre><code class="language-text">PAYMENT_ID
</code></pre><p>or, when no payment ID is available:</p><pre><code class="language-text">ADDRESS
</code></pre><p>The values can be split directly in a shell:</p><pre><code class="language-bash">read -r txid identity &lt; /tmp/mywallet/txid

echo "TXID: $txid"
echo "Identity: $identity"
</code></pre><h2>Transaction amount</h2><p>For every processed transfer, <code>mnp</code> creates a transaction-specific FIFO.</p><p>The FIFO name is based on the payment ID when one is available. Otherwise the destination address is used.</p><p>Read the received amount:</p><pre><code class="language-bash">amount=$(cat "/tmp/mywallet/transactions/$txid/$identity")

echo "Amount: $amount"
</code></pre><p>The amount is returned in Monero atomic units.</p><p>Example:</p><pre><code class="language-text">55555
</code></pre><h2>RPC connection alert</h2><p>When communication with <code>monero-wallet-rpc</code> fails while processing a transaction, the transaction ID is written to:</p><pre><code class="language-text">rpc_connection_alert
</code></pre><p>Read it manually:</p><pre><code class="language-bash">cat /tmp/mywallet/rpc_connection_alert
</code></pre><p>The output contains only the transaction ID:</p><pre><code class="language-text">5505df7e07a50445242b832e0d6c1522e4261e272f7ccde941ba58c97d932e0f
</code></pre><p>The alert can be piped directly back into <code>mnp</code>:</p><pre><code class="language-bash">mnp --retry &lt; /tmp/mywallet/rpc_connection_alert
</code></pre><p>Equivalent:</p><pre><code class="language-bash">cat /tmp/mywallet/rpc_connection_alert | mnp --retry
</code></pre><p>Monitor options can also be supplied:</p><pre><code class="language-bash">mnp --retry --notify-at 2 --confirmation 1 \
    &lt; /tmp/mywallet/rpc_connection_alert
</code></pre><p><code>--retry</code> allows an already recorded transaction ID to be processed again.</p><h2>Double-spend alert</h2><p>When <code>double_spend_seen</code> is reported for a transfer, <code>mnp</code> writes an event to:</p><pre><code class="language-text">double_spend_alert
</code></pre><p>Format:</p><pre><code class="language-text">TXID PAYMENT_ID
</code></pre><p>or:</p><pre><code class="language-text">TXID ADDRESS
</code></pre><p>Read the values:</p><pre><code class="language-bash">read -r txid identity &lt; /tmp/mywallet/double_spend_alert

echo "TXID: $txid"
echo "Identity: $identity"
</code></pre><h2>Continuous consumer</h2><p>A simple shell process can wait continuously for transaction events:</p><pre><code class="language-bash">while true; do
    read -r txid identity &lt; /tmp/mywallet/txid

    printf 'TXID: %s\n' "$txid"
    printf 'Identity: %s\n' "$identity"
done
</code></pre><p>A consumer can also wait for the corresponding amount:</p><pre><code class="language-bash">while true; do
    read -r txid identity &lt; /tmp/mywallet/txid

    fifo="/tmp/mywallet/transactions/$txid/$identity"

    if amount=$(timeout 90m cat "$fifo"); then
        printf 'TXID: %s\n' "$txid"
        printf 'Identity: %s\n' "$identity"
        printf 'Amount: %s\n' "$amount"
    else
        printf 'Timeout waiting for %s\n' "$txid" &gt;&amp;2
    fi
done
</code></pre><h2>Unix integration</h2><p>The named-pipe interface keeps applications independent from the Monero wallet RPC JSON structure.</p><pre><code class="language-text">monero-wallet-rpc
        |
        | JSON-RPC
        v
       mnp
        |
        | POSIX FIFOs
        v
shell scripts / services / databases
</code></pre><p>This allows transaction events to be consumed with standard Unix tools without implementing the Monero wallet RPC protocol.</p></body></html>