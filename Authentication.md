
* [Login](#Login)
* [Register](#Register)
* [Send Confirm Email](#Send-Confirm-Email)
* [Confirm Email](#Confirm-Email)
* [Send Recovery Email](#Send-Recovery-Email)
* [Password Recovery](#Password-Recovery)
* [Reset Password](#Reset-Password)
* [Refresh Token](#Refresh-Token)
* [Revoke Token](#Revoke-Token)

# Login

Used to generate access token and refresh token for a user.

**URL**: `/auth/login/`

**Method**: `POST`

**Auth required**: NO

**Rate limit**: 5 failed requests every 10 min, reset on success

**Data constraints**

```json
{
    "username": "[valid username from 3-32 chars or email address]",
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

# Register

Create a user account.

**URL**: `/auth/register/`

**Method**: `POST`

**Auth required**: NO

**Data constraints**

```json
{
    "username": "[3 to 32 chars, alphanumeric]",
    "displayName": "[less than 32 chars or empty]",
    "email": "[valid email address]",
    "password": "[8 to 128 chars]",
    "confirmPassword": "[must match the given password]",
    "dateOfBirth": "[valid date of birth in dd-mm-yyyy]"
}
```

**Data examples**

```json
{
    "username": "auth",
    "displayName": "Auth User",
    "email": "auth@example.com",
    "password": "abcd1234",
    "confirmPassword": "abcd1234",
    "dateOfBirth": "01-01-1970"
}
```

## Success Response

**Code**: `200 OK`

If an account email matches the environment variable `OWNER_EMAIL`, this account will have the administrator permission.

**Content example**

```json
{
    "username": "[registered username]",
    "email": "[registered email]",
    "displayName": "[registered display name]",
    "message": "A confirmation email is being sent"
}
```

## Error Response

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
            "param": "email",
            "location": "body"
        }
    ]
}
```

# Send Confirm Email

Sends a unique code to the registered email address used for email confirmation.

**URL**: `/auth/sendconfirmemail/`

**Method**: `POST`

**Auth required**: YES

**Rate limit**: 1 request every 2 min, failure doesn't count

**Data constraints**: NONE

**Data examples**: NONE

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "A confirmation email is being sent"
}
```

## Error Response

**Condition**: The email is already confirmed and the account is activated.

**Code**: `400 BAD REQUEST`

**Content**:

```json
{
    "error": "User already activated"
}
```

# Confirm Email

Remove account limits.

**URL**: `/auth/confirmemail/`

**Method**: `POST`

**Auth required**: NO

**Data constraints**

```json
{
    "activationCode": "[valid activation code]"
}
```

**Data examples**

```json
{
    "activationCode": "abcxyz_123"
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Email has been successfully confirmed"
}
```

## Error Response

**Condition**: The activation code is invalid or expired.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Invalid or expired link"
}
```

**Condition**: Received data does not meet the requirements.

**Code**: `422 UNPROCESSABLE ENTITY`

**Content**:

```json
{
    "error": "Activation code must not be empty"
}
```

# Send Recovery Email

Sends a unique code to the given email address used for password recovery.

**URL**: `/auth/sendrecoveryemail/`

**Method**: `POST`

**Auth required**: NO

**Rate limit**: 1 request every 2 min, failure doesn't count

**Data constraints**

```json
{
    "email": "[valid email address]"
}
```

**Data examples**

```json
{
    "email": "auth@example.com"
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "A recovery email is being sent"
}
```

## Error Response

**Condition**: The user with the given email address does not exist.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "User not found"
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
            "param": "email",
            "location": "body"
        }
    ]
}
```

# Password Recovery

Check if the recovery code is valid.

**URL**: `/auth/passwordrecovery/`

**Method**: `POST`

**Auth required**: NO

**Data constraints**

```json
{
    "recoveryCode": "[valid recovery code]"
}
```

**Data examples**

```json
{
    "recoveryCode": "abcxyz_123"
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Password can be reseted"
}
```

## Error Response

**Condition**: The recovery code is invalid or expired.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Invalid or expired link"
}
```

**Condition**: Recovery code is empty.

**Code**: `422 UNPROCESSABLE ENTITY`

**Content**:

```json
{
    "error": "Recovery code must not be empty"
}
```

# Reset Password

Get a new password.

**URL**: `/auth/resetpassword/`

**Method**: `POST`

**Auth required**: NO

**Data constraints**

```json
{
    "recoveryCode": "[valid recovery code]",
    "password": "[8 to 128 chars]",
    "confirmPassword": "[must match the given password]"
}
```

**Data examples**

```json
{
    "recoveryCode": "abcxyz_123",
    "password": "abcd1234",
    "confirmPassword": "abcd1234"
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Password has been successfully reseted"
}
```

## Error Response

**Condition**: The recovery code is invalid or expired.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Invalid or expired link"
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
            "param": "recoveryCode",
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

# Refresh Token

Generate new access token and refresh token for a user.

**URL**: `/auth/refreshtoken/`

**Method**: `POST`

**Auth required**: YES (Use refresh token)

**Data constraints**: NONE

**Data examples**: NONE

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

**Condition**: The refresh token is invalid or has been revoked.

**Code**: `401 UNAUTHORIZED`

**Content**:

```json
{
    "error": "Account credentials were lost"
}
```

### Or

**Condition**: The user's credentials (username/password) have been changed.

**Code**: `401 UNAUTHORIZED`

**Content**:

```json
{
    "error": "Account credentials were changed"
}
```

# Revoke Token

Revoke refresh token when logging out.

**URL**: `/auth/revoketoken/`

**Method**: `POST`

**Auth required**: YES (Use refresh token)

**Data constraints**: NONE

**Data examples**: NONE

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Token has been revoked"
}
```

### Or

Refresh token has already been revoked

```json
{
    "message": "Token is no longer valid"
}
```

## Error Response

If the authorization is valid, there's no other error