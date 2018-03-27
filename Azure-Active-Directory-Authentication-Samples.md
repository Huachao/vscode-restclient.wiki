# Pick a directory from a list or use the default directory for the account:

```http
GET https://management.azure.com/subscriptions
    ?api-version=2017-08-01
Authorization: {{$aadToken}}
```

# Explicit directory using tenant ID:

```http
GET https://management.azure.com/subscriptions
    ?api-version=2017-08-01
Authorization: {{$aadToken 00000000-0000-0000-0000-000000000000}}
```

# Explicit directory using domain name:

```http
GET https://management.azure.com/subscriptions
    ?api-version=2017-08-01
Authorization: {{$aadToken contoso.com}}
```

# Do not reuse older token -- force re-authentication for current directory (e.g. switch account):

```http
GET https://management.azure.com/subscriptions
    ?api-version=2017-08-01
Authorization: {{$aadToken new contoso.com}}
```

> **NOTE:** REST Client uses an in-memory token cache that clears when Visual Studio Code is restarted. You can clear the token cache manually by using `F1 > Rest Client: Clear Azure AD Token Cache`._

> **NOTE:** `new` can be used with any other options, as long as it's specified first. Order is important for all options._

# Specify an explicit Azure AD app (aka audience or resource):

```http
GET https://fabrikam.com/api/foo
Authorization: {{$aadToken aud:000000000000-0000-0000-0000-00000000}}
```

>**NOTE:** Audience (`aud`) must be an allowed value by the target API you are calling. Usually, this is a URL ending in a slash (/), but may also be an app/client id or other value. Contact the app owner to determine valid options._

>**NOTE:** Audience (`aud`) can be used with any other options, as long as it's specified last. Order is important for all options._

# Implicit cloud selection (via REST endpoint TLD):

```http
GET https://management.microsoftazure.de/subscriptions
    ?api-version=2017-08-01
Authorization: {{$aadToken}}
```

# Explicit cloud selection:

```http
GET https://management.usgovcloudapi.net/subscriptions
    ?api-version=2017-08-01
Authorization: {{$aadToken us}}
```

_**NOTE:** Azure China does not work like the other clouds. Use of Azure China is allowed, but may fail._

_**NOTE:** Use of Azure AD is not limited to Azure APIs. Inclusion here is for demonstration purposes only._

**Thanks for [@flanakin](https://github.com/flanakin/) implementing this feature and providing following samples.**