Populates the receiver's outputs & partial signature in a slate/transaction.

**URL** : `/v1/wallet/owner/receive_tx`

**Method** : `POST`

**Headers**
* **session_token**(string): The user's session token in base64.

**Request Body:** A v0 slate in JSON format. v1 slates(grin 1.1.0+) are not yet supported.

## Responses
### Success

**Code** : `200 OK`

**Content:** Returns a v0 slate in JSON format