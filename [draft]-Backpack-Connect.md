# Backpack Connect

## Connectiing
* [RequestClient → UserAgent] Initiate connection request
  
```js
  OpenBadges.connect({
    endpoint: "https://example.org/callback",
    permissions: ['issue']
  }, function(err, success) {
  /*... */
  })
```

* _[Intermediary] Discover user's backpack: https://backpack.openbadges.org_

* _[Intermediary → UserAgent] Redirect to https://backpack.openbadges.org/access_

* [Backpack] Ask user to sign in if they aren't already

* [Backpack] Confirm user grants permission to **http://example.org** (derived from `endpoint`)

* [Backpack] Generate & store access token, refresh token:

```js
{ user: "brian@mozillafoundation.org",
  origin: "https://example.org",
  permissions: ["issue"]
  accessToken: "abcdef",
  accessTimestamp: 1360362764
  refreshToken: "loloololllol",
}
```
* [Backpack → RequestClient] Transfer tokens

```
 POST /callback HTTP/1.1
 Host: example.org
 Content-Type: application/json

 {"access_token": "abcdef",
  "expires": 3600,
  "refresh_token":"loloololllol",
  "api_root": "https://backpack.openbadges.org/api"}
```

* [Backpack → UserAgent] Indicate success (possible?)
