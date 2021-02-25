
* [Fetch watchlist](#Fetch-watchlist)
* [Check watchlist](#Check-watchlist)
* [Add to watchlist](#Add-to-watchlist)
* [Delete from watchlist](#Delete-from-watchlist)

# Fetch watchlist

Fetch movies and tv shows in the current user's watchlist.

**URL**: `/watchlist`

**Method**: `GET`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**, **Admin** can access to both public and private shows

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

```json
{
    "sort": "media.releaseDate:-1,media.createdAt:-1,media.title:1",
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
            "_id": "Id in watchlist",
            "user": "User id",
            "media": {
                "_id": "[Id of the show]",
                "genres": [
                    "[genre]",
                ],
                "tmdbId": "[TMDb id]",
                "imdbId": "[IMDb id]",
                "tagline": "[Tagline]",
                "title": "[Title]",
                "originalTitle": "[Original title]",
                "overview": "[Overview]",
                "posterPath": "[Url to the poster]",
                "backdropPath": "[Url to the backdrop]",
                "popularity": "[Show popularity]",
                "tvShow": {
                    "episodeRuntime": [
                        "[Runtime in minutes]"
                    ],
                    "firstAirDate": "[First air date of the tv show]",
                    "lastAirDate": "[Last air date of the tv show]",
                    "status": "[Tv show status]",
                    "seasonCount": "[Number of seasons]",
                    "_id": "[Id of the tv show]"
                },
                "createdAt": "[Created time]",
                "updatedAt": "[Updated time]",
                "releaseDate": "[Release date]"
            }
        },
        {
            "_id": "Id in watchlist",
            "user": "User id",
            "media": {
                "_id": "[Id of the show]",
                "genres": [
                    "[genre]",
                ],
                "tmdbId": "[TMDb id]",
                "imdbId": "[IMDb id]",
                "tagline": "[Tagline]",
                "title": "[Title]",
                "originalTitle": "[Original title]",
                "overview": "[Overview]",
                "posterPath": "[Url to the poster]",
                "backdropPath": "[Url to the backdrop]",
                "popularity": "[Show popularity]",
                "movie": {
                    "runtime": "[Runtime in minutes]",
                    "releaseDate": "[Release date]",
                    "status": "[Status]",
                    "adult": "[true or false]",
                    "_id": "[Movie id]"
                },
                "createdAt": "[Created time]",
                "updatedAt": "[Updated time]",
                "releaseDate": "[Release date]"
            }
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

# Check watchlist

Checks if the show has been added to the current user's watchlist.

**URL**: `/watchlist/:mediaId`

**Method**: `GET`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**, **Admin** can access to both public and private shows

**Data examples**

`/watchlist/1`

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "isAdded": "[true/false]"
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
            "location": "param"
        }
    ]
}
```

# Add to watchlist

Add a movie or tv show to the current user's watch list.

**URL**: `/watchlist`

**Method**: `POST`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**, **Admin** can access to both public and private shows

**Data constraints**

```json
{
    "mediaId": "[Id of the show]"
}
```

**Data examples**

```json
{
    "mediaId": 1
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Media has been added to watchlist"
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

# Delete from watchlist

Delete a movie or tv show from the current user's watch list.

**URL**: `/watchlist/:id`

`id`: The id in watchlist

**Method**: `DELETE`

**Auth required**: YES

**Permissions required**: **Member** and **Admin**, **Admin** can access to both public and private shows

**Data examples**

`/watchlist/1`

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Media has been deleted from watchlist",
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

**Condition**: User do not have permission to delete the media from watchlist.

**Code**: `403 FORBIDDEN`

**Content**:

```json
{
    "error": "You do not have permission to delete this media from watchlist"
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