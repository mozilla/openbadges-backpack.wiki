## How do I test whether a user has a specific badge in their backpack?

A: The only way to do this currently is to log the user in through the
http://beta.openbadges.org/issuer.js workflow (some documentation here
https://github.com/mozilla/openbadges/wiki/Issuer-API), and then issuing a
GET with the url of the assertion as the parameter 'url' to
http://beta.openbadges.org/issuer/assertion.

You'll get a JSON response that includes an "exists" boolean.  If the badge
is already in their backpack, it will return True, False otherwise.
