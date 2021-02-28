
* [Media details](#Media-details)
* [Fetch media](#Fetch-media)
* [Stream media](#Stream-media)
* [Create movie](#Create-movie)
* [Create tv show](#Create-tv-show)
* [Create tv show season](#Create-tv-show-season)
* [Create tv show episode](#Create-tv-show-episode)
* [Update movie](#Update-movie)
* [Update tv show](#Update-tv-show)
* [Update tv show season](#Update-tv-show-season)
* [Update tv show episode](#Update-tv-show-episode)
* [Delete movie](#Delete-movie)
* [Delete tv show](#Delete-tv-show)
* [Delete tv show season](#Delete-tv-show-season)
* [Delete tv show episode](#Delete-tv-show-episode)

# Media details

Used to get details of the current movie or tv show.

**URL**: `/media/details/:id`

**Method**: `GET`

**Auth required**: NO

**Permissions required**: **Admin** to access private shows, **Others** can access to public ones

**Data constraints**

```json
{
    "exclusions": "[Exclusion string, these fields won't be included in the result, optional]"
}
```

`exclusions` must be in the correct format: `field1,field2,field3...` and up to 320 characters long.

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

`/media/details/2`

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

**Permissions required**: **Admin** to access private shows, **Others** can access to public ones

**Data constraints**

```json
{
    "query": "[Keyword, 1 char or more, optional]",
    "type": "[Must be movie or tv, optional]",
    "genre": "[A valid genre, optional]",
    "sort": "[Sort string, optional]",
    "page": "[Page number, between 1 and 10000, optional]",
    "limit": "[Limit results per page, between 1 and 50, optional]",
    "includeEpisodes": "[Include episodes for TV Shows in results, true or false, optional]"
}
```

`sort` must be in the correct format: `field1:-1,field2:1...` and up to 320 characters long, where `-1` is descending and `1` is ascending, default is `createdAt:-1`.

**Data examples**

```json
{
    "query": "The show",
    "type": "tv",
    "genre": "Comedy",
    "sort": "releaseDate:-1,createdAt:-1,title:1",
    "page": 1,
    "limit": 30,
    "includeEpisodes": false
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

**Permissions required**: **Admin** to access private shows, **Others** can access to public ones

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
        "mimeType": "[Video mime type]",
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

# Create movie

Create a movie.

**URL**: `/media/movie`

**Method**: `POST`

**Auth required**: YES

**Permissions required**: **Admin**

**Data constraints**

```json
{
    "tmdbId": "[TMDb id of the movie, optional]",
    "streamPath": "[Path to the movie folder]",
    "isPublic": "[true or false]",
    "override": {
        "genres": [
            "[Genre]"
        ],
        "tagline": "[Tagline]",
        "title": "[Title]",
        "originalTitle": "[Original title]",
        "overview": "[Overview]",
        "posterPath": "[Path to the poster, without base url for images on TMDb, with base url for other sites]",
        "backdropPath": "[Path to the backdrop, without base url for images on TMDb, with base url for other sites]",
        "popularity": "[Popularity]",
        "movie": {
            "runtime": "[Runtime in minutes]",
            "releaseDate": "[Release date in yyyy-mm-dd]",
            "status": "[Status]",
            "adult": "[true or false]"
        }
    }
}
```

`override` and properties in it are optional.

If `tmdbId` is valid, the movie will be created based on data from TMDb server and overwritten by the values ​​in `override`, otherwise it will be created based on the `override`.

**Data examples**

```json
{
    "tmdbId": 123,
    "streamPath": "/Movies/Example-movie_2002",
    "isPublic": true,
    "override": {
        "genres": [
            "Action",
            "Adventure"
        ],
        "tagline": "Example tagline.",
        "title": "Example movie",
        "originalTitle": "Example movie",
        "overview": "Example overview",
        "posterPath": "/poster.jpg",
        "backdropPath": "/backdrop.jpg",
        "popularity": 87.86,
        "movie": {
            "runtime": 120,
            "releaseDate": "2002-01-20",
            "status": "Released",
            "adult": false
        }
    }
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "_id": "[Id of the created movie]",
    "message": "Movie has been added successfully"
}
```

## Error Response

**Condition**: The requested resource could not be found (imdb id or stream path).

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Not found"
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
            "param": "tmdbId",
            "location": "body"
        },
        {
            "value": "[invalid value]",
            "msg": "[error message]",
            "param": "streamPath",
            "location": "body"
        }
    ]
}
```

# Create tv show

Create a tv show.

**URL**: `/media/tv`

**Method**: `POST`

**Auth required**: YES

**Permissions required**: **Admin**

**Data constraints**

```json
{
    "tmdbId": "[TMDb id of the show, optional]",
    "isPublic": "[true or false]",
    "override": {
        "genres": [
            "[Genre]"
        ],
        "tagline": "[Tagline]",
        "title": "[Title]",
        "originalTitle": "[Original title]",
        "overview": "[Overview]",
        "posterPath": "[Path to the poster, without base url for images on TMDb, with base url for other sites]",
        "backdropPath": "[Path to the backdrop, without base url for images on TMDb, with base url for other sites]",
        "popularity": "[Popularity]",
        "tvShow": {
            "episodeRuntime": [
                "[Runtime in minutes]"
            ],
            "firstAirDate": "[First air date in yyyy-mm-dd]",
            "lastAirDate": "[Last air date in yyyy-mm-dd]",
            "status": "[Tv show status]"
        }
    }
}
```

`override` and properties in it are optional.

If `tmdbId` is valid, the show will be created based on data from TMDb server and overwritten by the values ​​in `override`, otherwise it will be created based on the `override`.

**Data examples**

```json
{
    "tmdbId": 123,
    "isPublic": true,
    "override": {
        "genres": [
            "Comedy",
            "Santa"
        ],
        "tagline": "Example tagline.",
        "title": "Example show",
        "originalTitle": "Example tv show",
        "overview": "Example overview",
        "posterPath": "/poster.jpg",
        "backdropPath": "/backdrop.jpg",
        "popularity": 67.76,
        "tvShow": {
            "episodeRuntime": [
                23,
                20
            ],
            "firstAirDate": "2005-02-12",
            "lastAirDate": "2005-07-23",
            "status": "Aired"
        }
    }
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "_id": "[Id of the created show]",
    "message": "TV Show has been added successfully"
}
```

## Error Response

**Condition**: The requested resource could not be found (imdb id).

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Not found"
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
            "param": "tmdbId",
            "location": "body"
        }
    ]
}
```

# Create tv show season

Create a season for a tv show.

**URL**: `/media/tv/season`

**Method**: `POST`

**Auth required**: YES

**Permissions required**: **Admin**

**Data constraints**

```json
{
    "mediaId": "[Id of the tv show]",
    "season": "[Season number]",
    "isPublic": "[true or false]",
    "override": {
        "airDate": "[Season air date in yyyy-mm-dd]",
        "name": "[Season name]",
        "overview": "[Season overview]",
        "posterPath": "[Path to the poster, without base url for images on TMDb, with base url for other sites]"
    }
}
```

`override` and properties in it are optional.

If the season is available, it will be created based on data from TMDb server and overwritten by the values ​​in `override`, otherwise it will be created based on the `override`.

**Data examples**

```json
{
    "mediaId": 1,
    "season": 1,
    "isPublic": true,
    "override": {
        "airDate": "2004-01-20",
        "name": "The begin",
        "overview": "Season 1 of the tv show",
        "posterPath": "/poster.jpg"
    }
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Season has been added successfully"
}
```

## Error Response

**Condition**: The tv show does not exist.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "TV Show not found"
}
```

### Or

**Condition**: The season has already been added.

**Code**: `422 UNPROCESSABLE ENTITY`

**Content**:

```json
{
    "error": "This season has already been added"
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

# Create tv show episode

Create an episode for a tv show.

**URL**: `/media/tv/episode`

**Method**: `POST`

**Auth required**: YES

**Permissions required**: **Admin**

**Data constraints**

```json
{
    "mediaId": "[Id of the tv show]",
    "season": "[Season number]",
    "episode": "[Episode number]",
    "streamPath": "[Path to the episode folder]",
    "isPublic": "[true or false]",
    "override": {
        "airDate": "[Episode air date in yyyy-mm-dd]",
        "name": "[Episode name]",
        "overview": "[Episode overview]",
        "stillPath": "[Path to the still image, without base url for images on TMDb, with base url for other sites]"
    }
}
```

`override` and properties in it are optional.

If the episode is available, it will be created based on data from TMDb server and overwritten by the values ​​in `override`, otherwise it will be created based on the `override`.

**Data examples**

```json
{
    "mediaId": 1,
    "season": 1,
    "episode": 1,
    "streamPath": "Tv-Shows/example-show_2004/Season-1/Episode-1/",
    "isPublic": true,
    "override": {
        "airDate": "2004-03-14",
        "name": "The begin",
        "overview": "First episode of the season",
        "stillPath": "/still.jpg"
    }
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Episode has been added successfully"
}
```

## Error Response

**Condition**: The tv show or the season does not exist.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "[Error not found message]"
}
```

### Or

**Condition**: The episode has already been added.

**Code**: `422 UNPROCESSABLE ENTITY`

**Content**:

```json
{
    "error": "This episode has already been added"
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
        },
        {
            "value": "[invalid value]",
            "msg": "[error message]",
            "param": "streamPath",
            "location": "body"
        }
    ]
}
```

# Update movie

Update an existing movie.

**URL**: `/media/movie`

**Method**: `PUT`

**Auth required**: YES

**Permissions required**: **Admin**

**Data constraints**

```json
{
    "mediaId": "[Id of the movie]",
    "streamPath": "[Path to the movie folder]",
    "isPublic": "[true or false]",
    "override": {
        "genres": [
            "[Genre]"
        ],
        "tagline": "[Tagline]",
        "title": "[Title]",
        "originalTitle": "[Original title]",
        "overview": "[Overview]",
        "posterPath": "[Path to the poster, without base url for images on TMDb, with base url for other sites]",
        "backdropPath": "[Path to the backdrop, without base url for images on TMDb, with base url for other sites]",
        "popularity": "[Popularity]",
        "movie": {
            "runtime": "[Runtime in minutes]",
            "releaseDate": "[Release date in yyyy-mm-dd]",
            "status": "[Status]",
            "adult": "[true or false]"
        }
    }
}
```

`override` and properties in it are optional.

**Data examples**

```json
{
    "mediaId": 1,
    "streamPath": "/Movies/Example-movie_2004",
    "isPublic": true,
    "override": {
        "genres": [
            "Action",
            "Adventure"
        ],
        "tagline": "Example tagline.",
        "title": "Example movie",
        "originalTitle": "Example movie",
        "overview": "Example overview",
        "posterPath": "/poster.jpg",
        "backdropPath": "/backdrop.jpg",
        "popularity": 87.88,
        "movie": {
            "runtime": 122,
            "releaseDate": "2004-05-22",
            "status": "Released",
            "adult": false
        }
    }
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Movie has been updated successfully"
}
```

## Error Response

**Condition**: The movie could not be found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Movie not found"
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
        },
        {
            "value": "[invalid value]",
            "msg": "[error message]",
            "param": "streamPath",
            "location": "body"
        }
    ]
}
```

# Update tv show

Update an existing tv show.

**URL**: `/media/tv`

**Method**: `PUT`

**Auth required**: YES

**Permissions required**: **Admin**

**Data constraints**

```json
{
    "mediaId": "[Id of the show]",
    "isPublic": "[true or false]",
    "override": {
        "genres": [
            "[Genre]"
        ],
        "tagline": "[Tagline]",
        "title": "[Title]",
        "originalTitle": "[Original title]",
        "overview": "[Overview]",
        "posterPath": "[Path to the poster, without base url for images on TMDb, with base url for other sites]",
        "backdropPath": "[Path to the backdrop, without base url for images on TMDb, with base url for other sites]",
        "popularity": "[Popularity]",
        "tvShow": {
            "episodeRuntime": [
                "[Runtime in minutes]"
            ],
            "firstAirDate": "[First air date in yyyy-mm-dd]",
            "lastAirDate": "[Last air date in yyyy-mm-dd]",
            "status": "[Tv show status]"
        }
    }
}
```

`override` and properties in it are optional.

**Data examples**

```json
{
    "mediaId": 2,
    "isPublic": true,
    "override": {
        "genres": [
            "Comedy",
            "Santa"
        ],
        "tagline": "Example tagline.",
        "title": "Example show",
        "originalTitle": "Example tv show",
        "overview": "Example overview",
        "posterPath": "/poster.jpg",
        "backdropPath": "/backdrop.jpg",
        "popularity": 67.78,
        "tvShow": {
            "episodeRuntime": [
                23
            ],
            "firstAirDate": "2006-01-14",
            "lastAirDate": "2006-06-27",
            "status": "Ended"
        }
    }
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "TV Show has been updated successfully"
}
```

## Error Response

**Condition**: The tv show could not be found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "TV Show not found"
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

# Update tv show season

Update an existing season for a tv show.

**URL**: `/media/tv/season`

**Method**: `PUT`

**Auth required**: YES

**Permissions required**: **Admin**

**Data constraints**

```json
{
    "mediaId": "[Id of the tv show]",
    "season": "[Season number]",
    "isPublic": "[true or false]",
    "override": {
        "airDate": "[Season air date in yyyy-mm-dd]",
        "name": "[Season name]",
        "overview": "[Season overview]",
        "posterPath": "[Path to the poster, without base url for images on TMDb, with base url for other sites]"
    }
}
```

`override` and properties in it are optional.

**Data examples**

```json
{
    "mediaId": 2,
    "season": 1,
    "isPublic": true,
    "override": {
        "airDate": "2006-01-14",
        "name": "The begin",
        "overview": "Season 1 of the tv show",
        "posterPath": "/poster.jpg"
    }
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Season has been updated successfully"
}
```

## Error Response

**Condition**: The tv show or the season does not exist.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "[Error not found message]"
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

# Update tv show episode

Update an existing episode for a tv show.

**URL**: `/media/tv/episode`

**Method**: `PUT`

**Auth required**: YES

**Permissions required**: **Admin**

**Data constraints**

```json
{
    "mediaId": "[Id of the tv show]",
    "season": "[Season number]",
    "episode": "[Episode number]",
    "streamPath": "[Path to the episode folder]",
    "isPublic": "[true or false]",
    "override": {
        "airDate": "[Episode air date in yyyy-mm-dd]",
        "name": "[Episode name]",
        "overview": "[Episode overview]",
        "stillPath": "[Path to the still image, without base url for images on TMDb, with base url for other sites]"
    }
}
```

`override` and properties in it are optional.

**Data examples**

```json
{
    "mediaId": 2,
    "season": 1,
    "episode": 1,
    "streamPath": "Tv-Shows/example-show_2006/Season-1/Episode-1/",
    "isPublic": true,
    "override": {
        "airDate": "2006-01-14",
        "name": "The begin",
        "overview": "First episode of the season",
        "stillPath": "/still.jpg"
    }
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Episode has been updated successfully"
}
```

## Error Response

**Condition**: The tv show, season or episode does not exist.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "[Error not found message]"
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
        },
        {
            "value": "[invalid value]",
            "msg": "[error message]",
            "param": "streamPath",
            "location": "body"
        }
    ]
}
```

# Delete movie

Delete an existing movie.

**URL**: `/media/movie`

**Method**: `PATCH`

**Auth required**: YES

**Permissions required**: **Admin**

**Data constraints**

```json
{
    "mediaId": "[Id of the movie]"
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
    "message": "Movie has been deleted successfully"
}
```

## Error Response

**Condition**: The movie could not be found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Movie not found"
}
```

### Or

**Condition**: The movie has already been deleted.

**Code**: `422 UNPROCESSABLE ENTITY`

**Content**:

```json
{
    "error": "This show is not available"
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

# Delete tv show

Delete an existing tv show.

**URL**: `/media/tv`

**Method**: `PATCH`

**Auth required**: YES

**Permissions required**: **Admin**

**Data constraints**

```json
{
    "mediaId": "[Id of the show]"
}
```

**Data examples**

```json
{
    "mediaId": 2
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "TV Show has been deleted successfully"
}
```

## Error Response

**Condition**: The tv show could not be found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "TV Show not found"
}
```

### Or

**Condition**: The tv show has already been deleted.

**Code**: `422 UNPROCESSABLE ENTITY`

**Content**:

```json
{
    "error": "This show is not available"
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

# Delete tv show season

Delete an existing season for a tv show.

**URL**: `/media/tv/season`

**Method**: `PATCH`

**Auth required**: YES

**Permissions required**: **Admin**

**Data constraints**

```json
{
    "mediaId": "[Id of the tv show]",
    "season": "[Season number]"
}
```

**Data examples**

```json
{
    "mediaId": 2,
    "season": 1
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Season has been deleted successfully"
}
```

## Error Response

**Condition**: The tv show or the season does not exist.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "[Error not found message]"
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

# Delete tv show episode

Delete an existing episode for a tv show.

**URL**: `/media/tv/episode`

**Method**: `PATCH`

**Auth required**: YES

**Permissions required**: **Admin**

**Data constraints**

```json
{
    "mediaId": "[Id of the tv show]",
    "season": "[Season number]",
    "episode": "[Episode number]"
}
```

**Data examples**

```json
{
    "mediaId": 2,
    "season": 1,
    "episode": 1
}
```

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "message": "Episode has been deleted successfully"
}
```

## Error Response

**Condition**: The tv show, season or episode does not exist.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "[Error not found message]"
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