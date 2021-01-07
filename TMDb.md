#### For more info about TMDb API, visit [Getting Started](https://developers.themoviedb.org/3/getting-started/introduction) and [FAQ](https://www.themoviedb.org/faq/general)

<img width="750" alt="TMDb API" src="https://www.themoviedb.org/assets/2/v4/logos/v2/blue_long_1-8ba2ac31f354005783fab473602c34c3f4fd207150182061e425d366e4f34596.svg">

#### This API uses `Bearer Token` provided by TMDb as the primary authentication method, you can use a TMDb account to get the `read only access token`.

* [Search](#Search)
* [Movie details](#Movie-details)
* [Movie credits](#Movie-credits)
* [Movie images](#Movie-images)
* [Movie videos](#Movie-videos)
* [TV details](#TV-details)
* [TV season](#TV-season)
* [TV episode](#TV-episode)
* [TV credits](#TV-credits)
* [TV images](#TV-images)
* [TV videos](#TV-videos)

# Search

Used to search for movies and tv shows.

**URL**: `/tmdb/search/:type`

The `type` param must be `tv` or `movie`

**Method**: `GET`

**Auth required**: YES

**Permissions required**: **Admin**

**Data constraints**

```json
{
    "query": "[Keyword, 1 char or more]",
    "page": "[1 to 1000, default is 1]",
    "include_adult": "[true/false, optional]",
    "primary_release_year": "[Movie's release year, optional]",
    "first_air_date_year": "[TV Show's first air year, optional]"
}
```

**Data examples**

For `/tmdb/search/movie`

```json
{
    "query": "The Movie",
    "page": "1",
    "include_adult": "false",
    "primary_release_year": "2004"
}
```

For `/tmdb/search/tv`

```json
{
    "query": "The TV Show",
    "page": "1",
    "include_adult": "false",
    "first_air_date_year": "2004"
}
```

## Success Response

**Code**: `200 OK`

**Content example**

For `/tmdb/search/movie`

```json
{
    "page": "[Current page]",
    "totalPages": "[Number of pages]",
    "totalResults": "[Number of results]",
    "results": [
        {
            "id": "[Movie's id for getting details later]",
            "adult": "[true/false]",
            "title": "[Movie's title]",
            "originalTitle": "[Movie's original title]",
            "overview": "[Movie's description]",
            "poster": {
                "path": "[Path to the movie's poster]",
                "url": "[Url to the movie's poster]"
            },
            "releaseDate": "[Release date]",
            "popularity": "[Movie's popularity]"
        }
    ]
}
```

For `/tmdb/search/tv`

```json
{
    "page": "[Current page]",
    "totalPages": "[Number of pages]",
    "totalResults": "[Number of results]",
    "results": [
        {
            "id": "[Show's id for getting details later]",
            "title": "[Show's title]",
            "originalTitle": "[Show's original title]",
            "overview": "[Show's description]",
            "poster": : {
                "path": "[Path to the poster]",
                "url": "[Url to the poster]"
            },
            "firstAirDate": "[First air date]",
            "popularity": "[Show's popularity]"
        }
    ]
}
```

## Error Response

**Condition**: The requested resource could not be found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Not Found"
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
            "param": "query",
            "location": "query"
        },
        {
            "value": "[invalid value]",
            "msg": "[error message]",
            "param": "type",
            "location": "param"
        }
    ]
}
```

### Or

**Condition**: The API key for TMDb API is not valid.

Note: This is a server-side error, contact the server administrator to resolve this issue.

**Code**: `401 UNAUTHORIZED`

**Content**:

```json
{
    "error": "Unauthorized"
}
```

# Movie details

Get the primary information about a movie.

**URL**: `/tmdb/movie/:id`

Use an `id` from [Search](#Search) results to make this request

**Method**: `GET`

**Auth required**: YES

**Permissions required**: **Admin**

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "id": "[TMDb id of the movie]",
    "imdbId": "[IMDb id of the movie]",
    "title": "[Movie's title]",
    "originalTitle": "[Movie's original title]",
    "tagline": "[Movie's tagline]",
    "overview": "[Movie's description]",
    "popularity": "[Movie's popularity]",
    "poster": {
        "path": "[Path to the poster]",
        "url": "[Url to the poster]"
    },
    "backdrop": {
        "path": "[Path to the backdrop]",
        "url": "[Url to the backdrop]"
    },
    "adult": "[true/false]",
    "genres": [
        "[Movie's genre]"
    ],
    "productionCompanies": [
        {
            "name": "[Company's name]",
            "country": "[Conpany's country]"
        }
    ],
    "releaseDate": "[Movie's release date]",
    "runtime": "[Movie's runtime]",
    "status": "[Movie's status]"
}
```

## Error Response

**Condition**: The requested resource could not be found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Not Found"
}
```

### Or

**Condition**: The API key for TMDb API is not valid.

Note: This is a server-side error, contact the server administrator to resolve this issue.

**Code**: `401 UNAUTHORIZED`

**Content**:

```json
{
    "error": "Unauthorized"
}
```

# Movie credits

Get the cast and crew for a movie.

**URL**: `/tmdb/movie/:id/credits`

Use an `id` from [Search](#Search) results to make this request

**Method**: `GET`

**Auth required**: YES

**Permissions required**: **Admin**

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "id": "[TMDb id of the movie]",
    "cast": [
        {
            "name": "[Cast's name]",
            "originalName": "[Cast's original name]",
            "department": "[Cast's department]",
            "character": "[Character name]"
        }
    ],
    "crew": [
        {
            "name": "[Crew's name]",
            "originalName": "[Crew's original name]",
            "department": "[Crew's department]",
            "job": "[Crew's job]"
        }
    ]
}
```

## Error Response

**Condition**: The requested resource could not be found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Not Found"
}
```

### Or

**Condition**: The API key for TMDb API is not valid.

Note: This is a server-side error, contact the server administrator to resolve this issue.

**Code**: `401 UNAUTHORIZED`

**Content**:

```json
{
    "error": "Unauthorized"
}
```

# Movie images

Get the images that belong to a movie.

**URL**: `/tmdb/movie/:id/images`

Use an `id` from [Search](#Search) results to make this request

**Method**: `GET`

**Auth required**: YES

**Permissions required**: **Admin**

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "id": "[TMDb id of the movie]",
    "posters": [
        "[URL to a poster]"
    ],
    "backdrops": [
        "[URL to a backdrop]"
    ]
}
```

## Error Response

**Condition**: The requested resource could not be found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Not Found"
}
```

### Or

**Condition**: The API key for TMDb API is not valid.

Note: This is a server-side error, contact the server administrator to resolve this issue.

**Code**: `401 UNAUTHORIZED`

**Content**:

```json
{
    "error": "Unauthorized"
}
```

# Movie videos

Get the videos that have been added to a movie.

**URL**: `/tmdb/movie/:id/videos`

Use an `id` from [Search](#Search) results to make this request

**Method**: `GET`

**Auth required**: YES

**Permissions required**: **Admin**

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "id": "[TMDb id of the movie]",
    "results": [
        {
            "name": "[Video's name]",
            "site": "[The site that hosts the video]",
            "key": "[The video key for that site]",
            "type": "[Video's type]"
        }
    ]
}
```

## Error Response

**Condition**: The requested resource could not be found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Not Found"
}
```

### Or

**Condition**: The API key for TMDb API is not valid.

Note: This is a server-side error, contact the server administrator to resolve this issue.

**Code**: `401 UNAUTHORIZED`

**Content**:

```json
{
    "error": "Unauthorized"
}
```

# TV details

Get the primary TV show details.

**URL**: `/tmdb/tv/:id`

Use an `id` from [Search](#Search) results to make this request

**Method**: `GET`

**Auth required**: YES

**Permissions required**: **Admin**

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "id": "[TMDb id of the show]",
    "title": "[Show's title]",
    "originalTitle": "[Show's original title]",
    "tagline": "[Show's tagline]",
    "overview": "[Show's description]",
    "popularity": "[Show's popularity]",
    "poster": {
        "path": "[Path to the poster]",
        "url": "[Url to the poster]"
    },
    "backdrop": {
        "path": "[Path to the backdrop]",
        "url": "[Url to the backdrop]"
    },
    "genres": [
        "[Show's genre]"
    ],
    "productionCompanies": [
        {
            "name": "[Company's name]",
            "country": "[Conpany's country]"
        }
    ],
    "firstAirDate": "[Show's first air date]",
    "lastAirDate": "[Show's last air date]",
    "episodeRunTime": [
        "[Episode's runtime]"
    ],
    "status": "[Show's status]",
    "seasonCount": "[Number of seasons]",
    "seasons": [
        {
            "airDate": "[Season's air date]",
            "seasonNumber": "[Season number]",
            "episodeCount": "[Number of episodes]",
            "name": "[Season's name]",
            "overview": "[Season's description]",
            "poster": {
                "path": "[Path to the poster]",
                "url": "[Url to the poster]"
            }
        }
    ]
}
```

## Error Response

**Condition**: The requested resource could not be found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Not Found"
}
```

### Or

**Condition**: The API key for TMDb API is not valid.

Note: This is a server-side error, contact the server administrator to resolve this issue.

**Code**: `401 UNAUTHORIZED`

**Content**:

```json
{
    "error": "Unauthorized"
}
```

# TV season

Get the TV season details.

**URL**: `/tmdb/tv/:id/season/:seasonNumber`

Use an `id` from [Search](#Search) results to make this request
Use a `seasonNumber` from [TV details](#TV-details) to make this request

**Method**: `GET`

**Auth required**: YES

**Permissions required**: **Admin**

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "airDate": "[Season's air date]",
    "seasonNumber": "[Season number]",
    "name": "[Season's name]",
    "overview": "[Season's description]",
    "poster": {
        "path": "[Path to the poster]",
        "url": "[Url to the poster]"
    },
    "episodes": [
        {
            "airDate": "[Episode's air date]",
            "episodeNumber": "[Episode number]"
        }
    ]
}
```

## Error Response

**Condition**: The requested resource could not be found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Not Found"
}
```

### Or

**Condition**: The API key for TMDb API is not valid.

Note: This is a server-side error, contact the server administrator to resolve this issue.

**Code**: `401 UNAUTHORIZED`

**Content**:

```json
{
    "error": "Unauthorized"
}
```

# TV episode

Get the TV episode details.

**URL**: `/tmdb/tv/:id/season/:seasonNumber/episode/:episodeNumber`

Use an `id` from [Search](#Search) results to make this request
Use a `seasonNumber` from [TV details](#TV-details) to make this request
Use an `episodeNumber` from [TV season](#TV-season) to make this request

**Method**: `GET`

**Auth required**: YES

**Permissions required**: **Admin**

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "seasonNumber": "[Episode's season]",
    "episodeNumber": "[Episode number]",
    "name": "[Episode's name]",
    "overview": "[Episode's description]",
    "airDate": "[Episode's air date]",
    "still": {
        "path": "[Path to the still image]",
        "url": "[Url to the still image]"
    }
}
```

## Error Response

**Condition**: The requested resource could not be found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Not Found"
}
```

### Or

**Condition**: The API key for TMDb API is not valid.

Note: This is a server-side error, contact the server administrator to resolve this issue.

**Code**: `401 UNAUTHORIZED`

**Content**:

```json
{
    "error": "Unauthorized"
}
```

# TV credits

Get the credits (cast and crew) that have been added to a TV show.

**URL**: `/tmdb/tv/:id/credits`

Use an `id` from [Search](#Search) results to make this request

**Method**: `GET`

**Auth required**: YES

**Permissions required**: **Admin**

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "id": "[TMDb id of the show]",
    "cast": [
        {
            "name": "[Cast's name]",
            "originalName": "[Cast's original name]",
            "department": "[Cast's department]",
            "character": "[Character name]"
        }
    ],
    "crew": [
        {
            "name": "[Crew's name]",
            "originalName": "[Crew's original name]",
            "department": "[Crew's department]",
            "job": "[Crew's job]"
        }
    ]
}
```

## Error Response

**Condition**: The requested resource could not be found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Not Found"
}
```

### Or

**Condition**: The API key for TMDb API is not valid.

Note: This is a server-side error, contact the server administrator to resolve this issue.

**Code**: `401 UNAUTHORIZED`

**Content**:

```json
{
    "error": "Unauthorized"
}
```

# TV images

Get the images that belong to a TV show.

**URL**: `/tmdb/tv/:id/images`

Use an `id` from [Search](#Search) results to make this request

**Method**: `GET`

**Auth required**: YES

**Permissions required**: **Admin**

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "id": "[TMDb id of the show]",
    "posters": [
        "[URL to a poster]"
    ],
    "backdrops": [
        "[URL to a backdrop]"
    ]
}
```

## Error Response

**Condition**: The requested resource could not be found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Not Found"
}
```

### Or

**Condition**: The API key for TMDb API is not valid.

Note: This is a server-side error, contact the server administrator to resolve this issue.

**Code**: `401 UNAUTHORIZED`

**Content**:

```json
{
    "error": "Unauthorized"
}
```

# TV videos

Get the videos that have been added to a TV show.

**URL**: `/tmdb/tv/:id/videos`

Use an `id` from [Search](#Search) results to make this request

**Method**: `GET`

**Auth required**: YES

**Permissions required**: **Admin**

## Success Response

**Code**: `200 OK`

**Content example**

```json
{
    "id": "[TMDb id of the show]",
    "results": [
        {
            "name": "[Video's name]",
            "site": "[The site that hosts the video]",
            "key": "[The video key for that site]",
            "type": "[Video's type]"
        }
    ]
}
```

## Error Response

**Condition**: The requested resource could not be found.

**Code**: `404 NOT FOUND`

**Content**:

```json
{
    "error": "Not Found"
}
```

### Or

**Condition**: The API key for TMDb API is not valid.

Note: This is a server-side error, contact the server administrator to resolve this issue.

**Code**: `401 UNAUTHORIZED`

**Content**:

```json
{
    "error": "Unauthorized"
}
```