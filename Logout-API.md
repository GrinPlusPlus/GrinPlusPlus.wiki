Ends the logged-in user's session.

**URL** : `/v1/wallet/owner/logout`

**Method** : `POST`

**Headers**
* **session_token**(string): The user's session token in base64.

**Request Body:** None/Empty

## Responses
### Success

**Code** : `200 OK`

**Content:** None/Empty

***

### Unauthorized

**Condition** : If 'session_token' is missing or invalid.

**Code** : `401 UNAUTHORIZED`

**Content** :

```
"session_token is missing or invalid."
```