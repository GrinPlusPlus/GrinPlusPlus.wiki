Creates a slate/transaction to send to the recipient(s).

**URL** : `/v1/wallet/owner/issue_send_tx`

**Method** : `POST`

**Headers**
* **session_token**(string): The user's session token in base64.

**Request Body:**

```
{
    "amount" : u64(required),
    "fee_base" : u64(required),
    "selection_strategy" : string(required), // Currently accepted values: "ALL"
    "change_outputs" : u64(optional),
    "message" : string(optional)
}
```

## Responses
### Success

**Code** : `200 OK`

**Content:** Returns a v0 slate in JSON format