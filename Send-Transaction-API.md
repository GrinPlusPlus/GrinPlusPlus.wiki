Creates a slate/transaction to send to the recipient(s).

**URL** : `/v1/wallet/owner/issue_send_tx`

**Query Parameters** :
* **fromGenesis**: If supplied, will restore outputs starting from genesis. This isn't required in normal workflows, and can take 2-10s. On an extremely rare occasion, an output could be missed due to unfortunate timing of a chain re-org, which is the only known use-case for this.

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