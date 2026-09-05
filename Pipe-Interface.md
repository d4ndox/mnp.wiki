Named pipe | Output format | Purpose
-- | -- | --
txid | TXID (PAYMENT_ID \| ADDRESS) | Signals a processed transaction.
rpc_connection_alert | TXID | Signals that the wallet RPC request for the transaction failed.
double_spend_alert | TXID (PAYMENT_ID \| ADDRESS) | Signals that double_spend_seen was reported for the transfer.
transactions/txid/addr | AMOUNT | Contains the received amount in Monero atomic units.
