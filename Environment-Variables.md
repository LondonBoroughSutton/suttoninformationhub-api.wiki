For further information on the environment variables, consult the config files located in the `/config` directory. It is here that the environment variables are referenced.

| Name | Type | Description |
| --- | --- | --- |
| `APP_NAME` | String | The application name. |
| `APP_ENV` | String | The environment the app is running in. Should be one of the following: `local`, `testing`, `staging`, `production`. |
| `APP_KEY` | String | The application encryption key. |
| `APP_DEBUG` | Boolean | If debugging information should be shown. |
| `APP_URL` | URL | The URL of the application. |
| `LOG_CHANNEL` | String | The channel used when writing messages to the log. |
| `DB_CONNECTION` | String | The default database connection to use. |
| `DB_HOST` | String | The host of the database connection. |
| `DB_PORT` | Integer | The port of the database connection. |
| `DB_DATABASE` | String | The name of the database connection. |
| `DB_USERNAME` | String | The username of the database connection. |
| `DB_PASSWORD` | String | The password of the database connection. |
| ~`BROADCAST_DRIVER`~ | ~String~ | ~Unused.~ |
| `CACHE_DRIVER` | String | The cache driver. |
| `SESSION_DRIVER` | String | The session driver. |
| `SESSION_LIFETIME` | String | The lifetime of a user's session. |
| `QUEUE_DRIVER` | String | The queue driver. |
| `REDIS_HOST` | String | The host of the Redis connection. |
| `REDIS_PASSWORD` | String | The password of the Redis connection. |
| `REDIS_PORT` | Integer | The port of the Redis connection. |
| `MAIL_DRIVER` | String | The email driver. |
| `MAIL_HOST` | String | The host of the email driver. |
| `MAIL_PORT` | Integer | The port of the email driver. |
| `MAIL_USERNAME` | String | The username for the email driver. |
| `MAIL_PASSWORD` | String | The password for the email driver. |
| `MAIL_ENCRYPTION` | String | The encryption protocol for the email driver. |
| ~`PUSHER_APP_ID`~ | ~String~ | ~Unused.~ |
| ~`PUSHER_APP_KEY`~ | ~String~ | ~Unused.~ |
| ~`PUSHER_APP_SECRET`~ | ~String~ | ~Unused.~ |
| ~`PUSHER_APP_CLUSTER`~ | ~String~ | ~Unused.~ |
| ~`MIX_PUSHER_APP_KEY`~ | ~String~ | ~Unused.~ |
| ~`MIX_PUSHER_APP_CLUSTER`~ | ~String~ | ~Unused.~ |