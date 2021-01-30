
* [Media details](#Media-details)
* [Fetch media](#Fetch-media)
* [Stream media](#Stream-media)

# Media details

Used to get details of the current movie or tv show.

**URL**: `/media/details/:id`

**Method**: `GET`

**Auth required**: NO

**Permissions required**: **Admin** to access private shows

**Data constraints**

```json
{
    "exclusions": "[Exclusion string, these fields won't be included in the result, optional]"
}
```

`exclusions` must be in the correct format: `field1,field2,field3...` and up to 250 characters long.

**Data examples**

`/media/details/1`

```json
{
    "exclusions": "credits,videos,genres"
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "credits": [
        {
            "_id": "[Credit id]",
            "tmdbId": "[Credit id on TMDb]",
            "name": "[Person name]",
            "originalName": "[Person original name]",
            "profilePath": "[Url to the profile image]",
            "department": "[Department]",
            "cast": {
                "character": "[Character name]",
                "_id": "[Cast id]"
            },
            "createdAt": "[Created time]",
            "updatedAt": "[Updated time]",
            "__v": "[Times updated]"
        },
        {
            "_id": "[Credit id]",
            "tmdbId": "[Credit id on TMDb]",
            "name": "[Person name]",
            "originalName": "[Person original name]",
            "profilePath": "[Url to the profile image]",
            "department": "[Department]",
            "crew": {
                "job": "[Job name]",
                "_id": "[Crew id]"
            },
            "createdAt": "[Created time]",
            "updatedAt": "[Updated time]",
            "__v": "[Times updated]"
        }
    ],
    "genres": [
        "[Genre]"
    ],
    "isManuallyAdded": "[true or false]",
    "isPublic": "[true or false]",
    "_id": "[Id of the show]",
    "tmdbId": "[TMDb id of the show]",
    "imdbId": "[IMDb id of the show]",
    "tagline": "[Tagline]",
    "title": "[Title]",
    "originalTitle": "[Original title]",
    "overview": "[Overview]",
    "posterPath": "[Url to the poster]",
    "backdropPath": "[Url to the backdrop]",
    "popularity": "[Popularity]",
    "movie": {
        "runtime": "[Runtime in minutes]",
        "releaseDate": "[Release date]",
        "status": "[Status]",
        "adult": "[true or false]",
        "_id": "[Movie id]"
    },
    "videos": [
        {
            "site": "[Site name (Youtube, Vimeo,...)]",
            "key": "[Video key]",
            "type": "[Video type]",
            "createdAt": "[Created time]",
            "updatedAt": "[Updated time]",
            "_id": "[Video id]"
        }
    ],
    "addedBy": "[Id of the user added]",
    "createdAt": "[Created time]",
    "updatedAt": "[Updated time]",
    "__v": "[Times updated]"
}
```

### Or

```json
{
    "credits": [],
    "genres": [],
    "isManuallyAdded": "[true or false]",
    "isPublic": "[true or false]",
    "_id": "[Id of the show]",
    "tmdbId": "[TMDb id of the show]",
    "imdbId": "[IMDb id of the show]",
    "tagline": "[Tagline]",
    "title": "[Title]",
    "originalTitle": "[Original title]",
    "overview": "[Overview]",
    "posterPath": "[Url to the poster]",
    "backdropPath": "[Url to the backdrop]",
    "popularity": "[Popularity]",
    "tvShow": {
        "episodeRuntime": [
            "[Runtime in minutes]"
        ],
        "firstAirDate": "[First air date of the tv show]",
        "lastAirDate": "[Last air date of the tv show]",
        "status": "[Tv show status]",
        "seasonCount": "[Number of seasons]",
        "seasons": [
            {
                "isPublic": "[true or false]",
                "isAdded": false,
                "isManuallyAdded": "[true or false]",
                "airDate": "[Season air date]",
                "seasonNumber": "[Season number]",
                "episodes": [],
                "createdAt": "[Created time]",
                "updatedAt": "[Updated time]",
                "_id": "[Season id]"
            },
            {
                "isPublic": "[true or false]",
                "isAdded": true,
                "isManuallyAdded": "[true or false]",
                "airDate": "[Season air date]",
                "seasonNumber": "[Season number]",
                "episodes": [
                    {
                        "isPublic": "[true or false]",
                        "isAdded": false,
                        "isManuallyAdded": "[true or false]",
                        "airDate": "[Episode air date]",
                        "episodeNumber": "[Episode number]",
                        "createdAt": "[Created time]",
                        "updatedAt": "[Updated time]",
                        "_id": "[Episode id]"
                    },
                    {
                        "isPublic": "[true or false]",
                        "isAdded": true,
                        "isManuallyAdded": "[true or false]",
                        "airDate": "[Episode air date]",
                        "episodeNumber": "[Episode number]",
                        "createdAt": "[Created time]",
                        "updatedAt": "[Updated time]",
                        "_id": "[Episode id]",
                        "name": "[Episode name]",
                        "overview": "[Episode overview]",
                        "stillPath": "[Url to the still image]"
                    }
                ],
                "createdAt": "[Created time]",
                "updatedAt": "[Updated time]",
                "_id": "[Season id]",
                "name": "[Season name]",
                "overview": "[Season overview]",
                "posterPath": "[Url to the poster]"
            }
        ],
        "_id": "[Id of the tv show]"
    },
    "videos": [],
    "addedBy": "[Id of the user added]",
    "createdAt": "[Created time]",
    "updatedAt": "[Updated time]",
    "__v": "[Times updated]"
}
```

## Error Response

**Condition**: The requested resource could not be found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "The resource could not be found"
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
            "param": "exclusions",
            "location": "query"
        }
    ]
}
```

# Fetch media

Fetch movies and tv shows from the server.

**URL**: `/media/fetch`

**Method**: `GET`

**Auth required**: NO

**Permissions required**: **Admin** to access private shows

**Data constraints**

```json
{
    "query": "[Keyword, 1 char or more, optional]",
    "type": "[Must be movie or tv, optional]",
    "genre": "[A valid genre, optional]",
    "sort": "[Sort string, optional]",
    "page": "[Page number, between 1 and 1000, optional]",
    "limit": "[Limit results per page, between 1 and 50, optional]"
}
```

`sort` must be in the correct format: `field1:-1,field2:1...` and up to 250 characters long, where `-1` is descending and `1` is ascending.

**Data examples**

```json
{
    "query": "The show",
    "type": "tv",
    "genre": "Comedy",
    "sort": "releaseDate:-1,createdAt:-1,title:1",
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
            "_id": "[Id of the show]",
            "genres": [
                "[genre]",
            ],
            "isPublic": "[true or false]",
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
        },
        {
            "_id": "[Id of the show]",
            "genres": [
                "[genre]",
            ],
            "isPublic": "[true or false]",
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
            "param": "query",
            "location": "query"
        },
        {
            "value": "[invalid value]",
            "msg": "[error message]",
            "param": "type",
            "location": "query"
        }
    ]
}
```

# Stream media

Used to get the playable urls of the show.

**URL**: `/media/stream/:id`

**Method**: `GET`

**Auth required**: NO

**Permissions required**: **Admin** to access private shows

**Data constraints**

```json
{
    "season": "[Season of the show for tv show, optional]",
    "episode": "[Episode of the show for tv show, optional]"
}
```

**Data examples**

`/media/stream/1`

```json
{
    "season": 1,
    "episode": 1
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
[
    {
        "quality": "[Video quality]",
        "url": "[Video url]"
    }
]
```

## Error Response

**Condition**: The requested resource could not be found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "The resource could not be found"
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
            "param": "season",
            "location": "query"
        },
        {
            "value": "[invalid value]",
            "msg": "[error message]",
            "param": "episode",
            "location": "query"
        }
    ]
}
```