List Transactions.

**URL** : `/v2`

**Method** : `list_txs`

**Params**
* **session_token**(string): The user's session token in base64.
* **tx_id**(string): Transaction ID.
* **method**(STEM|JOIN): Transaction Repost method.

**Request**

```json
{
  "jsonrpc": "2.0",
  "method": "list_txs",
  "id": 1,
  "params": {
    "session_token": "mFHve+/CFsPuQf1+Anp24+R1rLZCVBIyKF+fJEuxAappgT2WKMfpOiNwvRk=",
    "start_range_ms": 1567361400000,
    "end_range_ms": 1575227400000,
    "statuses": [
      "COINBASE",
      "SENT",
      "RECEIVED",
      "SENT_CANCELED",
      "RECEIVED_CANCELED",
      "SENDING_NOT_FINALIZED",
      "RECEIVING_IN_PROGRESS",
      "SENDING_FINALIZED"
    ]
  }
}
```

**Reponse**

```json
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": {
    "txs": []
  }
}
```