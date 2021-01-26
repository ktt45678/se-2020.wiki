# Using dotenv

[dotenv](https://www.npmjs.com/package/dotenv) is available to loads environment variables from a .env file.

First you need to create a file named `.env`. You can get the required keys from copying content in the `.env.example` file in the root directory. The required values are explained below:

| Key                             | Explanation                                                                  |
| ------------------------------- | ---------------------------------------------------------------------------- |
| PORT                            | Specify the port number for the server to run, default is 3000               |
| TZ                              | Set default timezone for the server                                          |
| DATABASE_URL                    | Connection string to connect to the MongoDB instances                        |
| ACCESS_TOKEN_SECRET             | A secret string required for signing the access token                        |
| REFRESH_TOKEN_SECRET            | Another secret string required for signing the refresh token                 |
| EMAIL_API                       | Valid API key registered from mailgun                                        |
| EMAIL_DOMAIN                    | Valid domain name verified on mailgun                                        |
| EMAIL_FROM                      | Email sender name                                                            |
| WEBSITE_URL                     | Url to the frontend website                                                  |
| OWNER_EMAIL                     | Owner email, used at registration will grant the user the admin role         |
| AZURE_STORAGE_CONNECTION_STRING | Connection string to connect to the Azure Blob Storage                       |
| AZURE_STORAGE_URL               | Url to access resources in the storage                                       |
| TMDB_API_URL                    | Url to the TMDb API                                                          |
| TMDB_ACCESS_TOKEN               | The api read access token registered on the TMDb website                     |
| REDIS_HOST                      | Url to the redis server                                                      |
| REDIS_PORT                      | Port of the redis server                                                     |
| REDIS_PASSWORD                  | Password to connect to redis server, leave empty if password is not required |
| IMAGECDN_URL                    | Url to the image CDN, currently using `https://images.weserv.nl/?url=`       |
| GDRIVE_URL                      | Url to the google drive indexing website                                     |

# Useful links

* [List of TZ values](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)