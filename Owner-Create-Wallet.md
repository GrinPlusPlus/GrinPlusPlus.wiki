Used to create a new user/wallet.

**URL** : `/v1/wallet/owner/create_wallet`

**Method** : `POST`

**Headers**
* **username**(string): The username that will uniquely identify the wallet.
* **password**(string): The user's password. Since the password is transmitted as plaintext, future versions will require https.

**Request Body:** None/Empty

## Responses
### Success

**Code** : `200 OK`

**Content example**

```json
{
    "session_token": "yU7BcnCsS2MskgBPLzAVEJTI/8gyMnoYKMnyv93J4LsllRGHzhuW59XDjMI=",
    "wallet_seed" : "connect garbage army exit pact clock zone crystal wild visual chronic immune rabbit history story news among meadow weekend almost soft prevent they once"
}
```

***

### Internal Error

**Condition** : If 'username' already exists.

**Code** : `500 Internal Server Error`

**Content** :

```
"Username already exists."
```

***

### Bad Request

**Condition** : If 'username' or 'password' is missing.

**Code** : `400 BAD REQUEST`

**Content** :

```
"username missing"
```

```
"password missing"
```