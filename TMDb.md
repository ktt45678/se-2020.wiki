#### For more info about TMDb API, visit [Getting Started](https://developers.themoviedb.org/3/getting-started/introduction) and [FAQ](https://www.themoviedb.org/faq/general)

<img width="750" alt="TMDb API" src="https://www.themoviedb.org/assets/2/v4/logos/v2/blue_long_1-8ba2ac31f354005783fab473602c34c3f4fd207150182061e425d366e4f34596.svg">

#### This API uses `Bearer Token` provided by TMDb as the primary authentication method, you can use a TMDb account to get the `read only access token`.

* [Search](#Search)

# Search

Used to get details of the current user or another user.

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
            "posterPath": "[Url to movie's poster]",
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
            "posterPath": "[Url to show's poster]",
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