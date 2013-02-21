# Backpack Connect

## Connecting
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
// represent this structure in the database somehow

{ user: "brian@mozillafoundation.org",
  origin: "https://example.org",
  permissions: ["issue"]
  accessToken: "qTVrO12y7ucEO5Jz8kYRP2G2",
  accessTimestamp: 1360362764
  refreshToken: "7UiDj13BjhQ5kXxqn/V45t87",
}
```
* [Backpack → RequestClient] Transfer tokens

```
 POST /callback HTTP/1.1
 Host: example.org
 Content-Type: application/json

 {"access_token": "qTVrO12y7ucEO5Jz8kYRP2G2",
  "expires": 3600,
  "refresh_token":"7UiDj13BjhQ5kXxqn/V45t87",
  "api_root": "https://backpack.openbadges.org/api"}
```

* [Backpack → UserAgent] Indicate success (possible?)
