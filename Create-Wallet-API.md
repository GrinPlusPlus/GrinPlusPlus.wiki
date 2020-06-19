Used to create a new user/wallet.

**URL** : `/v2`

**Method** : `POST`

**Params**
* **username**(string): The username that will uniquely identify the wallet.
* **password**(string): The user's password. Since the password is transmitted as plaintext, future versions will require https.
* **num_seed_words**(12|15|18|21|24): The wallet seed length (.

**Request (Example)**

```json
{
  "jsonrpc": "2.0",
  "method": "create_wallet",
  "id": 1,
  "params": {
    "username": "David",
    "password": "P@ssw0rd123!",
    "num_seed_words": 24
  }
}
```

## Responses
### Success

**Code** : `200 OK`

**Content example**

```json
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": {
    "session_token": "mFHve+/CFsPuQf1+Anp24+R1rLZCVBIyKF+fJEuxAappgT2WKMfpOiNwvRk=",
    "wallet_seed": "agree muscle erase plunge grit effort provide electric social decide include whisper tunnel dizzy bean tumble play robot fire verify program solid weasel nuclear",
    "listener_port": 1100,
    "tor_address": ""
  }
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