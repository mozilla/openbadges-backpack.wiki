# Backpack Connect

Note: if you're an issuer, you may find the [issuer documentation](https://github.com/mozilla/openbadges/wiki/Backpack-Connect:-Issuer-Documentation) more helpful than this page.

For background, see [#140](https://github.com/mozilla/openbadges/issues/140).

## Glossary

* **RequestClient** is the server or application that wants to use Backpack Connect.

* **UserAgent** is the user's Web browser.

* **Intermediary** is an as-of-yet unspecified intermediary that takes care of determining where the user's backpack is. Ultimately this might be a trusted website, or it could even be something built-in to the user's browser. For now, the intermediary is openbadges.org. For more information and discussion on this, see Brian's [servicefederation](https://gist.github.com/brianloveswords/4963040) gist.

* **Backpack** is the user's backpack.

## Connecting
* **[RequestClient → UserAgent]** Initiate connection request
```js
  OpenBadges.connect({
    callback: "https://example.org/callback",
    scope: ['issue']
  });
```

* _**[Intermediary]** Discover user's backpack: https://backpack.openbadges.org_

* _**[Intermediary]** Discover backpack connect page: https://backpack.openbadges.org/access_

* _**[Intermediary → UserAgent]** Redirect to <br>https://backpack.openbadges.org/access?callback=https%3A%2F%2Fexample.org%2Fcallback&scope=issue_

* **[Backpack]** Ask user to sign in if they aren't already

  * At this point, the user should see a screen that looks something like this recent mockup: <a href="https://github.com/mozilla/openbadges/issues/508#issuecomment-13575354"><img src="https://f.cloud.github.com/assets/535012/158292/611c3192-76e1-11e2-92de-2d063e6c680b.jpg"></a>

* **[Backpack]** Confirm user grants `issue` permission to
    http://example.org (origin derived from `callback`)

* **[Backpack]** Generate & store access token, refresh token:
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
* **[Backpack → UserAgent]** Transfer tokens by redirecting the user's browser to the client callback URL at <br>https://example.org/callback?access_token=qTVrO12y7ucEO5Jz8kYRP2G2&expires=3600&refresh_token=7UiDj13BjhQ5kXxqn&api_root=https%3A%2F%2Fbackpack.openbadges.org%2Fapi.

  * Note that this requires both client and backpack to operate over SSL, as eavesdropping/MITM can occur otherwise.
  * UserAgent is used for redirection to support cases where the client server is unreachable from the internet, e.g. behind a corporate firewall.

## Making an authenticated request

* **[RequestClient → Backpack]** POST to `issue`
    endpoint. `access_token` should be Base64 encoded and included in
    the `Authorization` header.
```
POST /api/issue HTTP/1.1
Host: backpack.openbadges.org
Authorization: Bearer cVRWck8xMnk3dWNFTzVKejhrWVJQMkcy
Content-Type: application/json

{ "badge": <badge data> }
```

* **[Backpack]** Confirm token hasn't expired. If it has, respond with 401
  
  * If it has, respond with 401
```
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer realm="example",
                  error="invalid_token",
                  error_description="The access token expired"
```

* **[Backpack]** Award badge to user associated with the access token.
* **[Backpack → RequestClient]** Respond with success

## Refreshing a token

* **[RequestClient → Backpack]** POST to `token` at the `api_root`. Note, `Authorization` header is not used here.
```
POST /api/token HTTP/1.1
Host: backpack.openbadges.org
Content-Type: application/json

{ "grant_type": "refresh_token",
  "refresh_token": "7UiDj13BjhQ5kXxqn/V45t87"
}
```


## Further Reading
[RFC6750: Bearer Token Usage](http://tools.ietf.org/html/rfc6750). Even
though we are not using the OAuth 2.0 Authorization Framework, we are
using the equivalent of bearer tokens and as far as I can tell it makes
sense to follow the OAuth 2.0 spec for them.
