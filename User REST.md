Key: Words in *italics* are variables that you need to fill in for example *KEY* is your API key.
# User REST API
**Path**: /api/user/<br>
**Authentication**: API key<br>
**Acceptable request methods**: GET, PUT, PATCH, DELETE<br>
**Additional data**: Sent with POST data<br>
**Return format**: JSON<br>
***
## General Errors
**Error Format**:
```json
{
    "success": "0 or 1",
    "reason": "computer_readable_error_message",
    "human_reason": "Human readable error message"
}

```
***
### key_not_set
<details>

**Reason**: The API key was not set in the request<br>
``` json
{
    "success": 0,
    "reason": "key_not_set",
    "human_reason": "API key is not set"
}
```
</details>

### invalid_key

<details>

**Reason**: The API key was invalid<br>
``` json
{
    "success": 0,
    "reason": "invalid_key",
    "human_reason": "Your API key is not valid"
}
```
</details>


### too_many_requests

<details>

**Reason**: You are making too many requests to the API<br>
``` json
{
    "success": 0,
    "reason": "too_many_requests",
    "human_reason": "You are making too many requests to the API"
}
```
</details>

***
## GET request
***
### Level 1 and 0 API Keys
You can only get your own data with a level 1 or 0 API key.<br><br>
**GET** /api/user/?key*KEY* - Returns the user ascoociated with the API key.<br>
<details>
<summary> Response</summary>

```json
{
    "sysID": "123",
    "firstName": "john",
    "lastName": "doe",
    "ID": "213",
    "email": "j@d.com",
    "misc": {
        "rooms": {},
        "cnum": [
            0,
            0
        ],
        "activity": {}
    }
}
```
</details>

***
### Level 2 and 3 API Keys
Level 2 and 3 API Keys can view all users.<br><br>
**GET** /api/user/?key*KEY* - Returns all users.<br>
<details>
<summary> Response</summary>

```json
{
    "123": {
        "sysID": "123",
        "firstName": "john",
        "lastName": "doe",
        "ID": "213",
        "email": "j@d.com",
        "misc": {
            "rooms": {},
            "cnum": [
                0,
                0
            ],
            "activity": {}
        }
    },
    "124": {
        "sysID": "124",
        "firstName": "john",
        "lastName": "doe",
        "ID": "213",
        "email": "j@d.com",
        "misc": {
            "rooms": {},
            "cnum": [
                0,
                0
            ],
            "activity": {}
        }
    }
}
```
</details>

***
## PUT and PATCH
***
### Level 0 API key

