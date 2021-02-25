
* [Fetch comments](#Fetch-comments)
* [Create comment](#Create-comment)
* [Update comment](#Update-comment)
* [Delete comment](#Delete-comment)

# Fetch comments

Fetch comments in a movie or tv show.

**URL**: `/comment/:mediaId`

**Method**: `GET`

**Auth required**: NO

**Permissions required**: **Admin** to access private shows, **Others** can access to public ones

**Data constraints**

```json
{
    "sort": "[Sort string, optional]",
    "page": "[Page number, between 1 and 10000, optional]",
    "limit": "[Limit results per page, between 1 and 50, optional]"
}
```

`sort` must be in the correct format: `field1:-1,field2:1...` and up to 320 characters long, where `-1` is descending and `1` is ascending, default is `createdAt:-1`.

**Data examples**

`/comment/1`

```json
{
    "sort": "createdAt:-1,user.username:1",
    "page": 1,
    "limit": 30
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "page": "[Current page]",
    "totalPages": "[Number of pages]",
    "totalResults": "[Number of results]",
    "results": [
        {
            "_id": "[Id in watchlist]",
            "user": {
                "_id": "[Id of the user]",
                "username": "[Username of the user]",
                "displayName": "[Display name of the user]"
            },
            "content": "[Comment content]",
            "createdAt": "[Created time]",
            "updatedAt": "[Updated time]"
        }
    ]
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
            "param": "page",
            "location": "query"
        }
    ]
}
```

# Create comment

Add a comment.

**URL**: `/comment`

**Method**: `POST`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**, **Admin** can access to both public and private shows

**Data constraints**

```json
{
    "mediaId": "[Id of the show]",
    "content": "[Comment content, up to 2000 characters long]"
}
```

**Data examples**

```json
{
    "mediaId": 1,
    "content": "This is an example"
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Comment has been added successfully"
}
```

## Error Response

**Condition**: Movie or TV Show not found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Media not found"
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
            "param": "mediaId",
            "location": "body"
        }
    ]
}
```

# Update comment

Update a comment.

**URL**: `/comment`

**Method**: `PUT`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**, **Admin** can access to both public and private shows

**Data constraints**

```json
{
    "commentId": "[Id of the comment]",
    "content": "[Comment content, up to 2000 characters long]"
}
```

**Data examples**

```json
{
    "commentId": 1,
    "content": "This is an updated example"
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Comment has been updated successfully"
}
```

## Error Response

**Condition**: Comment not found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Comment not found"
}
```

### Or

**Condition**: User do not have permission to update the comment.

**Code**: `403 FORBIDDEN`

**Content**:

```json
{
    "error": "You do not have permission to update this comment"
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
            "param": "commentId",
            "location": "body"
        }
    ]
}
```

# Delete comment

Delete a comment.

**URL**: `/comment`

**Method**: `PATCH`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**, **Admin** can delete other users' comments

**Data constraints**

```json
{
    "commentId": "[Id of the comment]"
}
```

**Data examples**

```json
{
    "commentId": 1
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Comment has been deleted successfully",
}
```

## Error Response

**Condition**: Comment not found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Comment not found"
}
```

### Or

**Condition**: User do not have permission to delete the comment.

**Code**: `403 FORBIDDEN`

**Content**:

```json
{
    "error": "You do not have permission to delete this comment"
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
            "param": "commentId",
            "location": "body"
        }
    ]
}
```