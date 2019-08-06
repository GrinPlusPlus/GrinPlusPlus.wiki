Populates the receiver's outputs & partial signature in a slate/transaction.

**URL** : `/v1/wallet/owner/receive_tx`

**Method** : `POST`

**Headers**
* **session_token**(string): The user's session token in base64.

**Request Body:**
* **slate**: A v2 slate in JSON format.
* **message**(string): Optional message to sign
* **address**(string): Optional address the txn was sent from.

## Responses
### Success

**Code** : `200 OK`

**Content:** Returns a v0 slate in JSON format