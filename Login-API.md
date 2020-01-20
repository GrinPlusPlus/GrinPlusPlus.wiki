Used to open a wallet and retrieve a session token for use with future calls during the remainder of the user's session.

**URL** : `/v1/wallet/owner/login`

**Method** : `POST`

**Headers**
* **username**(string): The username that was used to create the wallet.
* **password**(string): The user's password. Since the password is transmitted as plaintext, future versions will require https.

**Request Body:** None/Empty

## Responses
### Success

**Code** : `200 OK`

**Content example**

```json
{
    "session_token": "yU7BcnCsS2MskgBPLzAVEJTI/8gyMnoYKMnyv93J4LsllRGHzhuW59XDjMI=",
    "tor_address": "3ngg5chiucyvjxaymy46fypqbr3nfskj2lluygnz6hqys5lwxrcpqzad",
    "listener_port": 15873
}
```

***

### Unauthorized

**Condition** : If 'username' or 'password' is invalid.

**Code** : `401 UNAUTHORIZED`

**Content** :

```
"Invalid username/password"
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