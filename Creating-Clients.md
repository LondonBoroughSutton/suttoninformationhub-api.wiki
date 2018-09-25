Currently the only OAuth 2.0 authentication method is password grant. Each app that can use the API should be set up as a separate client in the database. This is a great security benefit as if one app has its credentials exploited, only that single app can have its access revoked while access for other clients will remain uninterrupted.

To create a client from the command line, the following command should be used:

```bash
php artisan passport:client

# 1) Leave user ID blank
# 2) Enter the application name
# 3) Enter the URI for the user to be redirected to (which will contain the access token)
```

Upon doing so, the `client_id` and `client_secret` will be displayed. Store `client_secret` in a safe place and do not expose it to the public.