Ends the logged-in user's session.

**URL** : `/v2`

**Method** : `logout`

**Params**
* **session_token**(string): The user's session token in base64.


**Request**

```json
{
  "jsonrpc": "2.0",
  "method": "logout",
  "id": 1,
  "params": {
    "session_token": "mFHve+/CFsPuQf1+Anp24+R1rLZCVBIyKF+fJEuxAappgT2WKMfpOiNwvRk="
  }
}
```

**Response**

```json
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": {}
}
```