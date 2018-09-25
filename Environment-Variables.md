## Preamble
All the environment variables specified below must be present [one way or another](https://laravel.com/docs/5.7/configuration#environment-configuration). Laravel provides a `.env` file which will be used if present - this is currently only used for local development environments.

For both staging and production, environment variables are set directly on the server with no need for the `.env` file.

> _Even if the `.env` file is present, the environment variables set on the server will still take precedence._

## Travis CI/Cloud Foundry
A tough challenge has been keeping the environment variables secured in an open source project. Several steps have been taken to ensure they remain secure.

On **Travis CI**, environment variables have been set under the [project settings](https://travis-ci.com/RoyalBoroughKingston/ck-api/settings). These variables include all of the variables listed below for the purpose of performing the tests in the Travis container. That is why these variables have not been hidden and remain exposed (useful for debugging failed builds).

When Travis deploys to **Cloud Foundry**, it automatically uses the `manifest.yml` file to provide the deployment configuration. This file makes use of [variable substitution](https://docs.cloudfoundry.org/devguide/deploy-apps/manifest.html#variable-substitution) which needs to be provided by a `secrets.yml` file (this allows for different configurations depending on the environment). The `secrets.travis.yml` file is provided instead, however as this file is kept in source control, the credentials are not directly stored in this file. They are first injected with an artisan command (`ck:set-cf-secrets`).

> An example of a credential that needs to be passed in this file is the `APP_KEY`, as this must remain the same across all app instances (`api`, `scheduler` and `queue-worker`). For credentials such as the database password, these are dynamically provided by Cloud Foundry and are different to each instance. These are instead set by the `Cloud Foundry Service Provider`.

This command will parse the YAML and look for and replace values in the format of `KEY: ${ENV_VAR}`, where `ENV_VAR` is the name of the environment variable to substitute in its place. The environment variables referenced in this file are all prefixed with `CF_` and they are also stored in the project settings on Travis.

Once this command has been run, it is then that the `secrets.travis.yml` file is provided for the variable substitution of the `manifest.yml` file. The deployment has now passed the credentials to the app instance securely.

### Cloud Foundry Service Credentials
Cloud Foundry provides the credentials to services (e.g. Database, Redis, etc.) dynamically to each instance of the app. For this reason it is impossible to provide the credentials at the stage of deployment, instead the custom `Cloud Foundry Service Provider` checks if the provided `VCAP_SERVICES` environment variable is present (indicating that the app is running in a Cloud foundry instance), and then parses the JSON contained to retrieve the credentials.

The corresponding Laravel config values are then set. Since the config is cached upon deployment, this process should only happen once - when the instance is first deployed.

## AWS
For AWS deployments, the `.env` file is stored as a plaintext secret on [AWS Secrets Manager](https://laravel.com/docs/5.7/configuration#environment-configuration). The EC2 instance is given a IAM role which grants it access to access the secret which allows a deployment script to download the secret and store it in a `.env` file at the project root.

**This is the preferred method going forward. And the previous method mentioned above will be refactored to use this method.**

## Variables in Use
For further information on the environment variables, consult the config files located in the `/config` directory. It is here that the environment variables are referenced.


| Name | Type | Description | Value |
| --- | --- | --- | --- |
| **`APP_DEBUG`** | `boolean` | If debugging information should be shown. | `true` or `false` |
| **`APP_ENV`** | `string` | The environment the app is running in. | `local`, `testing`, `staging` or `production` |
| **`APP_KEY`** | `string` | The application encryption key. | `[GENERATED]` |
| **`APP_NAME`** | `string` | The application name. | `Connected Kingston` |
| **`APP_URL`** | `string` | The URL of the application. | `[USER DETERMINED]` |
| **`AWS_ACCESS_KEY_ID`** | `string` | The AWS S3 key ID. | `[USER DETERMINED]` |
| **`AWS_BUCKET`** | `string` | The AWS S3 bucket. | `[USER DETERMINED]` |
| **`AWS_DEFAULT_REGION`** | `string` | The AWS S3 region. | `[USER DETERMINED]` |
| **`AWS_SECRET_ACCESS_KEY`** | `string` | The AWS S3 access key. | `[USER DETERMINED]` |
| **`BACKEND_URI`** | `string` | The URI of the backend application. | `https://admin.connectedkingston.uk` |
| **`CACHE_DRIVER`** | `string` | The cache driver. | `redis` |
| **`DB_CERT_PATH`** | `string` | The path of the certificate authority files. Set to `null` if you do not want to use TLS. | `[USER DETERMINED]` or `null` |
| **`DB_CONNECTION`** | `string` | The default database connection to use. | `mysql` |
| **`DB_HOST`** | `string` | The host of the database connection. | `[USER DETERMINED]` |
| **`DB_PORT`** | `integer` | The port of the database connection. | `[USER DETERMINED]` |
| **`DB_DATABASE`** | `string` | The name of the database connection. | `[USER DETERMINED]` |
| **`DB_USERNAME`** | `string` | The username of the database connection. | `[USER DETERMINED]` |
| **`DB_PASSWORD`** | `string` | The password of the database connection. | `[USER DETERMINED]` |
| **`EMAIL_DRIVER`** | `string` | The email driver to use. | `gov` or `log` |
| **`GEOCODE_DRIVER`** | `string` | The driver to use for geocoding addresses. | `stub`, `nominatim` or `google` |
| **`GLOBAL_ADMIN_EMAIL`** | `string` | The email address used by the global admins team. | `[USER DETERMINED]` |
| **`GOOGLE_API_KEY`** | `string` | The API key used for the Google Geocoding service. | `[USER DETERMINED]` |
| **`GOV_NOTIFY_API_KEY`** | `string` | The API key used for the GOV.UK Notify service. | `[USER DETERMINED]` |
| **`LOG_CHANNEL`** | `string` | The channel used when writing messages to the log. | `single` or `errorlog` |
| **`OTP_ENABLED`** | `boolean` | If the SMS one time password login should be enabled for all users. | `true` or `false` |
| **`QUEUE_DRIVER`** | `string` | The queue driver. | `redis` |
| **`REDIS_CLUSTER`** | `boolean` | If the Redis service being used is in cluster mode. | `true` or `false` |
| **`REDIS_HOST`** | `string` | The host of the Redis connection. | `[USER DETERMINED]` |
| **`REDIS_PASSWORD`** | `string` | The password of the Redis connection. | `[USER DETERMINED]` |
| **`REDIS_PORT`** | `integer` | The port of the Redis connection. | `[USER DETERMINED]` |
| **`REDIS_SCHEME`** | `string` | The scheme used to connect to the Redis server. | `tcp` or `tls` |
| **`SCOUT_ELASTIC_HOST`** | `string` | The URI for the Elasticsearch service (including protocol and port). | `[USER DETERMINED]` |
| **`SCOUT_ELASTIC_DOCUMENT_REFRESH`** | `string` | Controls when updated documents appear in the search results. | `true`, `false`, `wait_for` or `null` |
| **`SESSION_DRIVER`** | `string` | The session driver. | `redis` |
| **`SESSION_LIFETIME`** | `integer` | The lifetime of a user's session. | `120` |
| **`SMS_DRIVER`** | `string` | The SMS driver to use. | `gov` or `log` |
| **`SQS_KEY`** | `string` | The AWS key ID for the IAM user with access to the queues. | `[USER DETERMINED]` |
| **`SQS_PREFIX`** | `string` | The URI prefix for the queues. | `[USER DETERMINED]` |
| **`SQS_QUEUE`** | `string` | The default queue name. | `default` |
| **`SQS_REGION`** | `string` | The AWS region that the queues are in. | `[USER DETERMINED]` |
| **`SQS_SECRET`** | `string` | The AWS access key for the IAM user with access to the queues. | `[USER DETERMINED]` |