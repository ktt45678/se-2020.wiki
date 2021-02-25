
* [Check rating](#Check-rating)
* [Count rating](#Count-rating)
* [Rate](#Rate)

# Check rating

Check the user rating status on a show.

**URL**: `/rating/:mediaId/check`

**Method**: `GET`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**, **Admin** can access to both public and private shows

**Data examples**

`/rating/1/check`

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "liked": "[true/false/null]"
}
```

### Or

```json
{
    "message": "No record"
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
            "param": "id",
            "location": "param"
        }
    ]
}
```

# Count rating

Count the total number of ratings on a show.

**URL**: `/rating/:mediaId/count`

**Method**: `GET`

**Auth required**: **Admin** to access private shows, **Others** can access to public ones

**Data examples**

`/rating/1/count`

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "liked": "[Number of likes]",
    "disliked": "[Number of dislikes]"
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
            "param": "id",
            "location": "param"
        }
    ]
}
```

# Rate

Rate a show.

**URL**: `/rating`

**Method**: `POST`

**Auth required**: YES

**Permissions required**: **Member** and **Admin** have **confirmed email**, **Admin** can access to both public and private shows

**Data constraints**

```json
{
    "mediaId": "[Id of the show]",
    "rating": "[like/dislike/none]"
}
```

**Data examples**

```json
{
    "mediaId": 1,
    "rating": "like"
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Success",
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
            "param": "id",
            "location": "param"
        },
        {
            "value": "[invalid value]",
            "msg": "[error message]",
            "param": "rating",
            "location": "body"
        }
    ]
}
```