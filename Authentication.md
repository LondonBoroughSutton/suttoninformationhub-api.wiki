## OAuth 2.0
Authentication for the backend users is done through OAuth 2.0 - specifically using the password grant.

[Laravel Passport](https://laravel.com/docs/5.6/passport#password-grant-tokens) is used to implement this. 

### Request Access Token
```php
$http = new GuzzleHttp\Client;

$response = $http->post('http://your-app.com/oauth/token', [
    'form_params' => [
        'grant_type' => 'password',
        'client_id' => 'client-id',
        'client_secret' => 'client-secret',
        'username' => 'first.last@example.com',
        'password' => 'my-password',
    ],
]);
```

### Refresh Access Token
```php
$http = new GuzzleHttp\Client;

$response = $http->post('http://your-app.com/oauth/token', [
    'form_params' => [
        'grant_type' => 'refresh_token',
        'refresh_token' => 'the-refresh-token',
        'client_id' => 'client-id',
        'client_secret' => 'client-secret',
    ],
]);
```

### Token Lifetime
| Token | Lifetime |
| --- | --- |
| **`access_token`** | 15 minutes |
| **`refresh_token`** | 30 minutes |

## Login Proxy
To keep the `client_secret` secure, it is encouraged to use a proxy server to handle the OAuth 2.0 authentication. The proxy should offer 2 endpoints:
- `/auth/login`
- `/auth/refresh-token`

The first route should accept an `email` and `password` to request an `access_token` and `refresh_token` for the user.

The second route should accept a `refresh_token` and in return give a new `access_token` and `refresh_token` to the user.

The user should then be able to directly use the API until their `access_token` expires, at which point they can request a new one by refreshing it through the proxy.