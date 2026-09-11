<html><head></head><body><h1>Transactions</h1><p><code>mnp transactions</code> lists transactions known to the configured Monero wallet.</p><p>The command uses <code>monero-wallet-rpc</code> and prints tab-separated output with a header so the result can be used both interactively and in shell scripts.</p><h2>List All Transactions</h2><pre><code class="language-bash">mnp transactions
</code></pre><p>Example output:</p><pre><code class="language-text">TYPE	TXID	AMOUNT	CONFIRMATIONS	HEIGHT	LOCKED	ADDRESS	SUBADDR_INDEX
in	dda29af17bc00660fff023a3d6ac18640b517f6be88dacb195ec3946d8c322c3	55555	2441	2202429	false	53xiXt...	0
out	f7394463e64f695661481650257c287858c1d802a70effedc7f5ec2ce12f618e	55555	2441	2202429	false	5DfPYh...	-
</code></pre><p>The output columns are:</p>
Column | Description
-- | --
TYPE | Transaction category such as in, out, pending, failed, or pool.
TXID | Monero transaction ID.
AMOUNT | Amount in atomic units.
CONFIRMATIONS | Current number of confirmations.
HEIGHT | Block height containing the transaction.
LOCKED | true if the funds are still locked, otherwise false.
ADDRESS | Receiving address for incoming transactions or destination address for outgoing transactions when available.
SUBADDR_INDEX | Subaddress index for incoming transactions. Outgoing transactions use -.

<h2>Filter Transactions</h2><h3>Incoming</h3><pre><code class="language-bash">mnp transactions --in
</code></pre><h3>Outgoing</h3><pre><code class="language-bash">mnp transactions --out
</code></pre><h3>Pending</h3><pre><code class="language-bash">mnp transactions --pending
</code></pre><h3>Failed</h3><pre><code class="language-bash">mnp transactions --failed
</code></pre><h3>Transaction Pool</h3><pre><code class="language-bash">mnp transactions --pool
</code></pre><p>Multiple filters can be combined:</p><pre><code class="language-bash">mnp transactions --in --pool
</code></pre><p>If no filter is specified, all supported transaction categories are requested.</p><p>An empty result still prints the header and exits successfully.</p><h2>Format the Output</h2><p>The output is tab-separated.</p><p>For a readable terminal table:</p><pre><code class="language-bash">mnp transactions --in | column -t -s $'\t'
</code></pre><h2>Filter by Transaction ID</h2><p>Because the output is TSV, standard Unix tools can be used directly.</p><p>Exact TXID lookup:</p><pre><code class="language-bash">TXID="dda29af17bc00660fff023a3d6ac18640b517f6be88dacb195ec3946d8c322c3"

mnp transactions |
    awk -F'\t' -v txid="$TXID" '$2 == txid'
</code></pre><p>A simple <code>grep</code> also works:</p><pre><code class="language-bash">mnp transactions | grep -F "$TXID"
</code></pre><h2>Filter by Subaddress</h2><p>Show only TXID and address for incoming transactions received on subaddress index <code>0</code>:</p><pre><code class="language-bash">mnp transactions --in |
    awk -F'\t' 'NR &gt; 1 &amp;&amp; $8 == 0 {print $2 "\t" $7}'
</code></pre><p>Keep the header:</p><pre><code class="language-bash">mnp transactions --in |
    awk -F'\t' '
        NR == 1 {
            print $2 "\t" $7
            next
        }

        $8 == 0 {
            print $2 "\t" $7
        }
    '
</code></pre><h2>Outgoing Destination Addresses</h2><p>For outgoing transactions, <code>mnp</code> uses destination metadata from the wallet when available.</p><p>If the destination address is known:</p><pre><code class="language-text">out	...	55555	2441	2202429	false	5DfPYh...	-
</code></pre><p>If the wallet no longer has destination metadata for an older outgoing transaction:</p><pre><code class="language-text">out	...	888888	261023	1943847	false	-	-
</code></pre><p>This avoids presenting the wallet's own address as if it were the transaction destination.</p></body></html>