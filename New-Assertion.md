## Primitives

### Boolean

### Text

### Array

### DateTime
Either an [ISO 8601](http://en.wikipedia.org/wiki/ISO_8601) date or a
standard 10-digit Unix timestamp.

### URL
Fully qualified URL, including protocol, host, port if applicable, and path.

<a id="identity-type"></a>
### IdentityType

Type of identity being represented. Currently the only supported value is "email"

<a id="identity-hash"></a>
### IdentityHash
 
A hash string preceded by a dollar sign ("$") and the algorithm used to generate the hash. For example: `sha256$28d50415252ab6c689a54413da15b083034b66e5` represents the result of calculating a SHA256 on the string "mayze".

## Structures

Fields marked **in bold letters** are mandatory.

### Badge Assertion

Property | Expected Type | Description 
--------|------------|-----------
**recipient** | [Identity](#identity) | The recipient of the achievement.
**badge** | URL | URL that describes the type of badge being awarded.
*assertionUrl* | URL | URL where this structure can be found if it is a hosted assertion.
*keyUrl* | URL | URL where the public key used to sign this structure can be found if this is a signed assertion.
image | URL | URL of an image representing this user's achievement. This should be a PNG image, and if possible, the image should be prepared via the Baking specification.
evidence | URL | URL of the work that the recipient did to earn the achievement. This can be a page that links out to other pages if linking directly to the work is infeasible.
issuedOn | DateTime | Date that the achievement was awarded. 
expires | DateTime | If the achievment has some notion of expiry, this indicates when a badge should no longer be considered valid.

**Note**: An assertion must have either an `assertionUrl`, in the case
  that the assertion is hosted, or a `keyUrl` if the assertion is
  signed.

<a id="identity"></a>
### Identity

Property | Expected Type | Description 
--------|------------|-----------
**type** | [IdentityType](#identity-type) | The type of identity.
**id** | [IdentityHash](#identity-hash) or Text | Either the hash of the identity or the plaintext value. If it's possible that the plaintext transmission and storage of the identity value would leak personally identifiable information, it is strongly recommended that an IdentityHash be used.
hashed | Boolean | Whether or not the `id` value is hashed. Depending on the type, this can be determined algorithmically -- for example, an email address that does not contain an @ symbol can be tested against a regex describing a IdentityHash to determine whether to assume the `id` is hashed. In general, however, it is recommended that the issuer provide this value to assist validation implementers.
salt | Text | If the recipient is hashed, this should contain the string used to salt the hash. If this value is not provided, it should be assumed that the hash was not salted.


### Badge Type/Class

Property | Expected Type | Description 
--------|------------|-----------
**name** | Text | The name of the achievement.
**description** | Text | A short description of the achievement.
**image** | URL | URL of an image representing the achievement.
**criteria** | URL | URL of the criteria for earning the achievement. If the badge represents an educational achievement, consider marking up this up with [LRMI](http://www.lrmi.net/)
**issuer** | URL | URL of the organization that issued the badge
tags | Array | A list of tags that describe the type of achievement.

### Issuing Organization
Property | Expected Type | Description 
--------|------------|-----------
**name** | Text | The name of the issuing organization.
description | Text | A short description of the institution
image | URL | An image representing the institution
url | URL | URL of the institution
email | Text | Contact address for someone at the organization. 
 
## Example

* https://example.org/beths-robotics-badge.json

```json
{ 
  "recipient": {
    "type": "email",
    "hashed": true,
    "salt": "deadsea"
    "id": "sha256$c7ef86405ba71b85acd8e2e95166c4b111448089f2e1599f42fe1bba46e865c5",
  },
  "image": "https://example.org/beths-robot-badge.png",
  "evidence": "https://example.org/beths-robot-work.html",
  "issuedOn": 1359217910,
  "badge": "https://example.org/robotics-badge.json",
  "assertionUrl": "https://example.org/beths-robotics-badge.json",
  "keyUrl": "https://example.org/badge-public-key.pem"
}
```

* https://example.org/robotics-badge.json

```json
{
  "name": "Awesome Robotics Badge",
  "description": "For doing awesome things with robots that people thing is pretty great.",
  "image": "https://example.org/robotics-badge.png",
  "criteria": "https://example.org/robotics-badge.html",
  "tags": ["robots", "awesome"],
  "issuer": "https://example.org/organization.json",
}
```

* https://example.org/organization.json

```json
{ 
  "name": "An Example Badge Issuer",
  "image": "https://example.org/logo.png",
  "url": "https://example.org",
  "email": "steved@example.org"
}
```

# Implementation

## Badge Validation

An assertion will either be raw JSON or a JWS object.

### Signed Assertion

1. Unpack the JWS payload. This will be a JSON string representation of
the badge assertion.

2. Parse the JSON string into a JSON object. If the parsing operation
fails, assertion MUST be treated as invalid.

3. Extract the `keyUrl` property from the JSON object. If their is no
`keyUrl` property, or the `keyUrl` property does not contain a valid
URL, assertion MUST be treated as invalid.

4. Perform an HTTP GET request on `keyUrl` and store public key. If the
HTTP status is not 200 OK (either directly or through 3xx redirects),
the assertion MUST be treated as invalid.

5. With the public key, perform a JWS verification on the JWS object. If
the verification fails, assertion MUST be treated as invalid.

6. (Optional) Perform HTTP HEAD requests on remaining URL fields
(`image`, `evidence` and `badge`) and ensure eventual HTTP 200s.

7. If the above steps pass, assertion MAY BE treated as valid.

## Questions

- Step 6 in signed assertion verification steps, should we encourage this?
- Step 7 in signed assertion verification, I'm hedging my language with
  MAY BE. Should this be a MUST BE? Can we think of any case where a
  particular validator might need to do other steps? If so, is there any
  reason why those steps should not be in implementation recommendation?
