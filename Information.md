
* [Details](#Details)
* [Update](#Update)
* [Get Avatar](#Get-Avatar)
* [Upload Avatar](#Upload-Avatar)
* [Delete Avatar](#Delete-Avatar)
* [Get Background](#Get-Background)
* [Upload Background](#Upload-Background)
* [Delete Background](#Delete-Background)
* [Get Music](#Get-Music)
* [Upload Music](#Upload-Music)
* [Delete Music](#Delete-Music)

# Details

Used to get details of the current user or another user.

**URL**: `/user/:id?`

For current user information, id is not required

**Method**: `GET`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**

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

**Condition**: If user account does not exist.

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

**Rate limit**: 1 request every 2 min, failure doesn't count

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
    "isEmailChanged": "[true/false]",
    "message": "Successfully updated"
}
```

## Error Response

**Condition**: Current password is incorrect.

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

# Get Avatar

Get avatar of the current user or another user.

**URL**: `/user/:id?/avatar`

For current user's avatar, id is not required

**Method**: `GET`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**

**Data constraints**

```json
{
    "size": "[480, 256 or 128, optional]"
}
```

**Data examples**

```json
{
    "size": 480
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "uri": "[Uri to the avatar, expires in 6 hours]"
}
```

## Error Response

**Condition**: If user account does not exist.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "User not found"
}
```

### Or

**Condition**: If user avatar does not exist.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Avatar not found"
}
```

# Upload Avatar

Update current user avatar.

**URL**: `/user/avatar`

**Method**: `POST`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**

**Rate limit**: 1 request every 5 min, failure doesn't count

**Data constraints**

```json
{
    "image": "[jpg, png, or gif file with size no larger than 8MiB]"
}
```

**Data examples**

```json
{
    "image": "<select file: example.jpg>"
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Uploaded successfully"
}
```

## Error Response

**Condition**: If the file is invalid.

**Code**: `422 UNPROCESSABLE ENTITY`

**Content**:

```json
{
    "error": "[Error message]"
}
```

### Or

**Condition**: If the file does not exist.

**Code**: `400 BAD REQUEST`

**Content**:

```json
{
    "error": "No file provided"
}
```

# Delete Avatar

Delete current user avatar.

**URL**: `/user/avatar`

**Method**: `DELETE`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Deleted successfully"
}
```

## Error Response

**Condition**: If user avatar does not exist.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Avatar not found"
}
```

# Get Background

Get background of the current user or another user.

**URL**: `/user/:id?/background`

For current user's background, id is not required

**Method**: `GET`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**

**Data constraints**

```json
{
    "size": "[1920 or 1280, optional]"
}
```

**Data examples**

```json
{
    "size": 1280
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "uri": "[Uri to the background, expires in 6 hours]"
}
```

## Error Response

**Condition**: If user account does not exist.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "User not found"
}
```

### Or

**Condition**: If user background does not exist.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Background not found"
}
```

# Upload Background

Update current user background.

**URL**: `/user/background`

**Method**: `POST`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**

**Rate limit**: 1 request every 5 min, failure doesn't count

**Data constraints**

```json
{
    "image": "[jpg or png file with size no larger than 8MiB]"
}
```

**Data examples**

```json
{
    "image": "<select file: example.jpg>"
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Uploaded successfully"
}
```

## Error Response

**Condition**: If the file is invalid.

**Code**: `422 UNPROCESSABLE ENTITY`

**Content**:

```json
{
    "error": "[Error message]"
}
```

### Or

**Condition**: If the file does not exist.

**Code**: `400 BAD REQUEST`

**Content**:

```json
{
    "error": "No file provided"
}
```

# Delete Background

Delete current user background.

**URL**: `/user/background`

**Method**: `DELETE`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Deleted successfully"
}
```

## Error Response

**Condition**: If user background does not exist.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Background not found"
}
```

# Get Music

Get music of the current user or another user.

**URL**: `/user/:id?/music`

For current user music, id is not required

**Method**: `GET`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "uri": "[Uri to the music, expires in 6 hours]",
    "mimeType": "[mime type of the music]"
}
```

## Error Response

**Condition**: If user account does not exist.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "User not found"
}
```

### Or

**Condition**: If user music does not exist.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Music not found"
}
```

# Upload Music

Update current user music.

**URL**: `/user/music`

**Method**: `POST`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**

**Rate limit**: 1 request every 5 min, failure doesn't count

**Data constraints**

```json
{
    "audio": "[mp3, wav, ogg, opus, m4a or webm file with size no larger than 12MiB]"
}
```

**Data examples**

```json
{
    "audio": "<select file: example.mp3>"
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Uploaded successfully"
}
```

## Error Response

**Condition**: If the file is invalid.

**Code**: `422 UNPROCESSABLE ENTITY`

**Content**:

```json
{
    "error": "[Error message]"
}
```

### Or

**Condition**: If the file does not exist.

**Code**: `400 BAD REQUEST`

**Content**:

```json
{
    "error": "No file provided"
}
```

# Delete Music

Delete current user music.

**URL**: `/user/music`

**Method**: `DELETE`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Deleted successfully"
}
```

## Error Response

**Condition**: If user music does not exist.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Music not found"
}
```