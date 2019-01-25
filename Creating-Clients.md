Currently the only OAuth 2.0 authentication method is implicit grant. Each app that can use the API should be set up as a separate client in the database. This is a great security benefit as if one app has its credentials exploited, only that single app can have its access revoked while access for other clients will remain uninterrupted.

To create a client from the command line, the following command should be used:

```bash
./develop artisan ck:create-oauth-client <client-name> <authorisation-url>
```

Upon doing so, the `client_id` and `client_secret` will be displayed. The `client_secret` isn't actually used in the implicit grant flow, but it's worth keeping safe as other grants may be supported in the future.