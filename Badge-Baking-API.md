*Note:* We are still working out where this will be hosted. For now I'm using
 http://openbadges.org as the example hostname.

## Hosting an assertion
To bake a badge, you must be hosting a badge assertion on your
site. [See the Assertions page for details](https://github.com/brianlovesdata/openbadges/wiki/Assertions)

## Using the API

You're http://example.com and you want to issue badges. You have a hosted assertion
at http://example.com/best-examples-badge.json.

In your backend, do a GET request to
http://openbadges.org/baker?assertion=http://example.com/best-examples-badge.json

*Note: All of the GET requests will be preceeded by a HEAD request to ensure existence and reasonable response size*
The baker will do a GET request on http://example.com/best-examples-badge.json
and make sure the assertion is well formed. If it is, the baker will do
another GET request on your `badge.image` URL to retrieve your badge image.

If everything goes to plan, the URL of your hosted assertion will be saved
into the image metadata and the response will be the prepared PNG.

### Possible Responses
If something went wrong, you will

**Unreachable destination**
If the hosted assertion or the badge image URL return any status above HTTP
400,

```javascript
{"status": "failure", "error": "unreachable", "reason": "could not reach endpoint (dns, 4xx or 5xx)"}
```

**Content-Type**
If the hosted assertion is not served as `application/json` or the badge image
is not `image/png`,

```javascript
{"status": "failure", "error": "content-type", "reason": "invalid content-type: should be <expected content-type>"}
```

**Malformed Assertion JSON/Invalid Image**
If the JSON parser fails when trying to parse your assertion, or if it can't read the PNG,

```javascript
{"status": "failure", "error": "parse", "reason": "could not parse (json|png): <raw parser error>"}
```

**Invalid Assertion**
If the assertion fails validation,

```javascript
{"status": "failure", "error": "validation", "reason":<object>}
```

`reason` is an object in which the members are the fields that have problems.

**Image Too Big**
If your image is above 256kb,

```javascript
{"status": "failure", "error": "size", "reason": "response too big. max size is 256kb"}
```

**Metadata Write Failure**
If something goes wrong trying to write metadata to PNG,

```javascript
{"status": "failure", "error": "processing", "reason": "'could not write data to PNG: <raw writer error>"}
```
