
* [Login](#Login)

# Login

Used to generate access token and refresh token for a user.

**URL**: `/auth/login/`

**Method**: `POST`

**Auth required**: NO

**Data constraints**

```json
{
    "username": "[valid username or email address]",
    "password": "[password in plain text]"
}
```

**Data examples**

```json
{
    "username": "auth@example.com",
    "password": "abcd1234"
}
```
or
```json
{
    "username": "auth",
    "password": "abcd1234"
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "accessToken": "[generated access token]",
    "refreshToken": "[generated refresh token]"
}
```

## Error Response

**Condition**: If 'username' and 'password' combination is wrong.

**Code**: `400 BAD REQUEST`

**Content**:

```json
{
    "error": "Username or password is incorrect"
}
```

**Condition**: Received data does not meet the requirements.

**Code**: `422 UNPROCESSABLE ENTITY`

**Content**:

```json
{
    "errors": [
        {
            "value": "[invalid value]",
            "msg": "[error message]",
            "param": "username",
            "location": "body"
        },
        {
            "value": "[invalid value]",
            "msg": "[error message]",
            "param": "password",
            "location": "body"
        }
    ]
}
```