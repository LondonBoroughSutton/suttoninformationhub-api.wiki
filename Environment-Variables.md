## Preamble
All the environment variables specified below must be present [one way or another](https://laravel.com/docs/5.6/configuration#environment-configuration). Laravel provides a `.env` file which will be used if present - this is currently only used for local development environments.

For both staging and production, environment variables are set directly on the server with no need for the `.env` file.

## Variables in Use
For further information on the environment variables, consult the config files located in the `/config` directory. It is here that the environment variables are referenced.


| Name | Type | Description | Value |
| --- | --- | --- | --- |
| `APP_NAME` | String | The application name. | `Connect Well Kingston` |
| `APP_ENV` | String | The environment the app is running in. | `local`, `testing`, `staging` or `production` |
| `APP_KEY` | String | The application encryption key. | `[GENERATED]` |
| `APP_DEBUG` | Boolean | If debugging information should be shown. | `true` or `false` |
| `APP_URL` | URL | The URL of the application. | `[USER DETERMINED]` |
| `LOG_CHANNEL` | String | The channel used when writing messages to the log. | `errorlog` |
| `DB_CONNECTION` | String | The default database connection to use. | `mysql` |
| `DB_HOST` | String | The host of the database connection. | `[USER DETERMINED]` |
| `DB_PORT` | Integer | The port of the database connection. | `[USER DETERMINED]` |
| `DB_DATABASE` | String | The name of the database connection. | `[USER DETERMINED]` |
| `DB_USERNAME` | String | The username of the database connection. | `[USER DETERMINED]` |
| `DB_PASSWORD` | String | The password of the database connection. | `[USER DETERMINED]` |
| `DB_CERT_PATH` | String | The path of the certificate authority files. Set to `null` if you do not want to use TLS. | `[USER DETERMINED]` or `null` |
| `CACHE_DRIVER` | String | The cache driver. | `redis` |
| `SESSION_DRIVER` | String | The session driver. | `redis` |
| `SESSION_LIFETIME` | Integer | The lifetime of a user's session. | `120` |
| `QUEUE_DRIVER` | String | The queue driver. | `redis` |
| `REDIS_SCHEME` | String | The scheme used to connect to the Redis server. | `tcp` or `tls` |
| `REDIS_HOST` | String | The host of the Redis connection. | `[USER DETERMINED]` |
| `REDIS_PASSWORD` | String | The password of the Redis connection. | `[USER DETERMINED]` |
| `REDIS_PORT` | Integer | The port of the Redis connection. | `[USER DETERMINED]` |
| `MAIL_DRIVER` | String | The email driver. | `smtp` |
| `MAIL_HOST` | String | The host of the email driver. | `[USER DETERMINED]` |
| `MAIL_PORT` | Integer | The port of the email driver. | `[USER DETERMINED]` |
| `MAIL_USERNAME` | String | The username for the email driver. | `[USER DETERMINED]` |
| `MAIL_PASSWORD` | String | The password for the email driver. | `[USER DETERMINED]` |
| `MAIL_ENCRYPTION` | String | The encryption protocol for the email driver. | `[USER DETERMINED]` |