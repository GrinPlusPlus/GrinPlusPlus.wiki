Cancel Transaction.

**URL** : `/v2`

**Method** : `cancel_tx`

**Params**
* **session_token**(string): The user's session token in base64.
* **tx_id**(string): Transaction ID.

**Request**

```json
{
  "jsonrpc": "2.0",
  "method": "cancel_tx",
  "id": 1,
  "params": {
    "session_token": "mFHve+/CFsPuQf1+Anp24+R1rLZCVBIyKF+fJEuxAappgT2WKMfpOiNwvRk=",
    "tx_id": "1234"
  }
}
```

**Reponse**

```json
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": {
    "status": "SUCCESS"
  }
}
```