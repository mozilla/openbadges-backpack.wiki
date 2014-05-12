__See the latest [Badge Baking](https://github.com/mozilla/openbadges-specification/blob/master/Badge-Baking/latest.md) info in the Open Badges specification repo.__

## Hosting an assertion
To bake a badge, you must be hosting a badge assertion on your
site. [See the Assertions page for details](https://github.com/mozilla/openbadges/wiki/Assertions). Note that currently you have to continue to host the assertion indefinitely. We'll be changing this in Q1 2013 when we roll out signed assertions.

## What actually gets put into the badge
We store the URL to your hosted badge assertion in the badge in a `tEXt` chunk, by the keyword `openbadges`.  Currently the assertion itself is NOT stored in the badge (meaning nobody can open it up and hex edit it to be whatever they want).

## Local Baking

Fortunately, the [PNG specification](http://www.libpng.org/pub/png/spec/1.0/PNG-Contents.html) isn't very complicated, and libraries exist in many languages to easily manipulate them, so it's not very hard to bake a badge locally.

### Python

[badgebakery.py](https://gist.github.com/toolness/5326379) is a simple Python module for badge baking.

### JavaScript

[openbadges-bakery](https://github.com/mozilla/openbadges-bakery) is a node module for baking badges.

[png-baker.js](https://github.com/toolness/png-baker.js) is a small client-side library that allows badges to be baked inside any modern browser.

## Using the Baking Service REST API

*Check out this helpful [blogpost by Billy Meinke](http://billymeinke.wordpress.com/2012/05/24/open-badges-want-to-make-your-own-badges-by-hand-heres-how/) to help you get started on badge baking.*

If you can't bake badges locally, you can use a REST API to do it for you.

You're http://example.com and you want to issue badges. You have a hosted assertion
at http://example.com/best-examples-badge.json.

In your backend, do a GET request to
http://beta.openbadges.org/baker?assertion=http://example.com/best-examples-badge.json

*Note: All of the GET requests will be preceeded by a HEAD request to ensure existence and reasonable response size*
The baker will do a GET request on http://example.com/best-examples-badge.json
and make sure the assertion is well formed. If it is, the baker will do
another GET request on your `badge.image` URL to retrieve your badge image.

### Possible Error Responses

**Unreachable destination**

```javascript
{"status": "failure", "error": "unreachable", "reason": "could not reach endpoint (dns, 4xx or 5xx)"}
```

**Bad Content-Type**

```javascript
{"status": "failure", "error": "content-type", "reason": "invalid content-type: should be <expected content-type>"}
```

**Malformed JSON / Invalid Image**

```javascript
{"status": "failure", "error": "parse", "reason": "could not parse (json|png): <raw parser error>"}
```

**Invalid Assertion**

```javascript
{"status": "failure", "error": "validation", "reason":<object keyed by problematic fields>}
```

**Image Too Big**

```javascript
{"status": "failure", "error": "size", "reason": "response too big. max size is 256kb"}
```

**Metadata Write Failure**

```javascript
{"status": "failure", "error": "processing", "reason": "'could not write data to PNG: <raw writer error>"}
```

### Success

There are two possible responses for success: If you set a header
`Accept: application/json`, you will simply get

```javascript
{"status": "success"}
```

If your `Accept` header is anything else, or not set, you will get back the
prepared badge -- the raw PNG data will be the body of the response and you
should treat it as binary. More than likely this means saving it to a file.

## Awarding

### If you are building a new system, we strongly recommend using [the JavaScript Issuer API](https://github.com/mozilla/openbadges/wiki/Issuer-API) for awarding badges. We will eventually either restrict or totally end the ability to award from the baking service.

Currently the baking service can also be used to push badges to a user's
backpack.  There are two things to note:

1. **This will most likely change in the future, make this easy to
modify when you code it**

2. There is no way to do this as a dry-run. You should only start awarding
badges after making sure your badges are how you want them.

If when you bake a badge you also want to push it,
pass `award=<email address of recipient>` as another query parameter. In the response there will be an
extra header, `x-badge-awarded` that will either be the email address of the
recipient on success, or false on failure.