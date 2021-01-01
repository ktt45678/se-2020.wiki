
* [View](#View)
* [Update](#Update)

# View

Used to get details of the current user or another user.

**URL**: `/user/:id?`

**Method**: `GET`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**

For self-information, id is not required

## Success Response

**Code**: `200 OK`

**Content example**

For self-information.

```json
{
    "username": "[current username]",
    "displayName": "[current display name]",
    "email": "[current email address]",
    "dateOfBirth": "[current date of birth]",
    "role": "[current role]",
    "dateAdded": "[current account date and time created]"
}
```

For getting details from another user.

```json
{
    "username": "[received username]",
    "displayName": "[received display name]",
    "dateOfBirth": "[received date of birth]",
    "role": "[received role]",
    "dateAdded": "[received account date and time created]"
}
```

## Error Response

**Condition**: If the user account does not exist.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "User not found"
}
```

# Update

Used to update the details of the current user.

**URL**: `/user/`

**Method**: `PUT`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**

**Data constraints**

```json
{
    "username": "[3 to 32 chars, alphanumeric]",
    "displayName": "[less than 32 chars or empty]",
    "email": "[valid email address]",
    "dateOfBirth": "[valid date of birth in dd-mm-yyyy]",
    "currentPassword": "[password currently in use, required when changing usename, email or password, otherwise leave it empty]",
    "newPassword": "[8 to 128 chars or empty]",
    "confirmPassword": "[must match the new password]"
}
```

**Data examples**

```json
{
    "username": "auth",
    "displayName": "Auth User",
    "email": "auth@example.com",
    "dateOfBirth": "01/01/1970"
}
```

### Or

```json
{
    "username": "auth_updated",
    "displayName": "Auth User Updated",
    "email": "auth_updated@example.com",
    "dateOfBirth": "01/01/1970",
    "currentPassword": "abcd1234",
    "newPassword": "abcd12345678",
    "confirmPassword": "abcd12345678"
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "accessToken": "[generated access token]",
    "refreshToken": "[generated refresh token]",
    "message": "Successfully updated"
}
```

## Error Response

**Condition**: The current password is incorrect.

**Code**: `400 BAD REQUEST`

**Content**:

```json
{
    "error": "Current password is incorrect"
}
```

### Or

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