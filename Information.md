
* [View](#View)

# View

Used to get details of the current user or another user.

**URL**: `/user/`

**Method**: `GET`

**Auth required**: YES

**Data constraints**

For self-information: NONE.

For getting details from another user.

```json
{
    "id": "[valid user id]"
}
```

**Data examples**

For getting details from another user.

```json
{
    "id": "1"
}
```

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