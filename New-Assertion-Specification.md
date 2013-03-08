# Summary

**NOT FINAL, THIS IS A WORK IN PROGRESS** Please post all comments [to this thread on our mailing list](https://groups.google.com/forum/?fromgroups=#!topic/openbadges/srpN4CQKDM0)

## Problems with the current system we are trying to address

### Data URL support

Allow image fields to be data URLs, so it's one less thing for the
issuer to host. This also prevents against 404s.

###  Normalizing data

"badge" and "issuer" shouldn't have to be repeated for every badge. By
separating those from the main assertion we also reduce problems
associated with mutability – for example, the issuer should be able to
add new tags to the badge that A) apply retroactively to all previous
badges issued, and B) don't require modifying the per-user assertion.

### Discovery

By normalizing out the "badge" and "issuer" information, discovery
becomes easier. If the issuer exposes all of the badge JSON objects, we
are much closer to being able to spider that information to get a
directory of all of the badges an issuer offers.

### Signed assertions

This adds a `verify` structure to the assertion, which allows for a
"signed" type, and a URL for public key discovery. Normalization also
allows us to sign just the data that's relevant to a badge instance.

### Scaffold future support for alternate identity systems

Email is a great identifier because it's inherently federated and
relatively easy to verify, but we'd like to support alternative types of
identification ([IndieAuth](https://indieauth.com/) for example). By
making `recipient` an object that describes the user identity, with an
explicit `type` field, we open up the possibility of supporting future
identity systems.

### Reduce reliance on backpack as source of truth

The previous assertion A) only supported hosted assertions and B) did
not include the URL for the assertion in the structure itself. This
required the assertion URL to be passed around out of band with the
assertion itself, making verification more difficult.

# Specification

## Primitives

### Boolean

### Text

### Array

<a id="date-time"></a>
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


<a id="verification-type"></a>
### VerificationType

Type of verification. Can be either "hosted" or "signed".


## Structures

Fields marked **in bold letters** are mandatory.


### BadgeAssertion

Property | Expected Type | Description 
--------|------------|-----------
**uid** | Text | Unique Identifier for the badge. This is expected to be **locally** unique on a per-origin basis, not globally unique.
**recipient** | [IdentityObject](#identity-object) | The recipient of the achievement.
**badge** | URL | URL that describes the type of badge being awarded. The endpoint should be a [BadgeClass](#badge-class)
**verify** | [VerificationObject](#verification-object) | Data to help a third party verify this assertion.
**issuedOn** | [DateTime](#date-time) | Date that the achievement was awarded.  
image | [Data URL](http://en.wikipedia.org/wiki/Data_URI_scheme) or URL | URL of an image representing this user's achievement. This should be a PNG image, and if possible, the image should be prepared via the Baking specification.
evidence | URL | URL of the work that the recipient did to earn the achievement. This can be a page that links out to other pages if linking directly to the work is infeasible.
expires | [DateTime](#date-time) | If the achievment has some notion of expiry, this indicates when a badge should no longer be considered valid.




### <a id="identity-object"></a>IdentityObject

Property | Expected Type | Description 
--------|------------|-----------
**identity** | [IdentityHash](#identity-hash) or Text | Either the hash of the identity or the plaintext value. If it's possible that the plaintext transmission and storage of the identity value would leak personally identifiable information, it is strongly recommended that an IdentityHash be used.
**type** | [IdentityType](#identity-type) | The type of identity.
**hashed** | Boolean | Whether or not the `id` value is hashed.
salt | Text | If the recipient is hashed, this should contain the string used to salt the hash. If this value is not provided, it should be assumed that the hash was not salted.



### <a id="verification-object"></a>VerificationObject

Property | Expected Type | Description 
--------|------------|-----------
**type** | VerificationType | The type of verification method.
**url** | URL | If the type is "hosted", this should be a URL pointing to the assertion on the issuer's server. If the type is "signed", this should be a link to the issuer's public key.



### <a id="badge-class"></a>BadgeClass

Property | Expected Type | Description 
--------|------------|-----------
**name** | Text | The name of the achievement.
**description** | Text | A short description of the achievement.
**image** | [Data URL](http://en.wikipedia.org/wiki/Data_URI_scheme) or URL | URL of an image representing the achievement.
**criteria** | URL | URL of the criteria for earning the achievement. If the badge represents an educational achievement, consider marking up this up with [LRMI](http://www.lrmi.net/)
**issuer** | URL | URL of the organization that issued the badge. Endpoint should be an [IssuerOrganization](#issuer-organization)
alignment | Array of [AlignmentObject](#alignment-object)s | List of objects describing which educational standards this badge aligns to, if any.
tags | Array of Text | List of tags that describe the type of achievement.


### <a id="issuer-organization"></a>IssuerOrganization

Property | Expected Type | Description 
--------|------------|-----------
**name** | Text | The name of the issuing organization.
**url** | URL | URL of the institution 
description | Text | A short description of the institution
image | [Data URL](http://en.wikipedia.org/wiki/Data_URI_scheme) or URL | An image representing the institution
email | Text | Contact address for someone at the organization. 
revocationList | URL |  URL of the Badge Revocation List. The endpoint should be a JSON representation of an object where the keys are the **uid** a revoked badge assertion, and the values are the reason for revocation. This is only necessary for signed badges.


### <a id="alignment-object"></a>AlignmentObject

Property | Expected Type | Description 
--------|------------|-----------
**name** | Text | Name of the alignment.
**url** | URL | URL linking to the official description of the standard.
description | Text | Short description of the standard


## <a id="additional-properties"></a>Additional Properties

Additional properties are allowed so long as they don't clash with specified
properties. **Processors should preserve all properties when rehosting or
retransmitting**.

Any additional properties SHOULD be namespaced to avoid clashing with
future properties. For example, if the issuer at **example.org** wants
to add a `foo` property to the assertion, the property name should be
`example.org:foo`. This will help prevent unforseen errors should an
`foo` property be defined in a later version of the specification.

If a property would be useful beyond internal use, proposals for
standardizing can be sent to
[the openbadges-dev mailing list](https://groups.google.com/forum/?fromgroups#!forum/openbadges-dev).


## JSON Examples

* https://example.org/beths-robotics-badge.json (BadgeAssertion)
```json
{ 
  "uid": "f2c20",
  "recipient": {
    "type": "email",
    "hashed": true,
    "salt": "deadsea",
    "identity": "sha256$c7ef86405ba71b85acd8e2e95166c4b111448089f2e1599f42fe1bba46e865c5"
  },
  "image": "https://example.org/beths-robot-badge.png",
  "evidence": "https://example.org/beths-robot-work.html",
  "issuedOn": 1359217910,
  "badge": "https://example.org/robotics-badge.json",
  "verify": {
    "type": "hosted",
    "url": "https://example.org/beths-robotics-badge.json"
  }
}
```

* <a id="badge-class-example"></a>https://example.org/robotics-badge.json (BadgeClass)
```json
{
  "name": "Awesome Robotics Badge",
  "description": "For doing awesome things with robots that people think is pretty great.",
  "image": "https://example.org/robotics-badge.png",
  "criteria": "https://example.org/robotics-badge.html",
  "tags": ["robots", "awesome"],
  "issuer": "https://example.org/organization.json",
  "alignment": [
    { "name": "CCSS.ELA-Literacy.RST.11-12.3",
      "url": "http://www.corestandards.org/ELA-Literacy/RST/11-12/3",
      "description": "Follow precisely a complex multistep procedure when carrying out experiments, taking measurements, or performing technical tasks; analyze the specific results based on explanations in the text."
    },
    { "name": "CCSS.ELA-Literacy.RST.11-12.9",
      "url": "http://www.corestandards.org/ELA-Literacy/RST/11-12/9",
      "description": " Synthesize information from a range of sources (e.g., texts, experiments, simulations) into a coherent understanding of a process, phenomenon, or concept, resolving conflicting information when possible."
    }
  ]
}
```

* https://example.org/organization.json (IssuerOrganization)
```json
{ 
  "name": "An Example Badge Issuer",
  "image": "https://example.org/logo.png",
  "url": "https://example.org",
  "email": "steved@example.org",
  "revocationList": "https://example.org/revoked.json"
}
```

* https://example.org/revoked.json (revocationList)
```json
{
  "qp8g1s": "Issued in error",
  "2i9016k": "Issued in error",
  "1av09le": "Honor code violation"
}
```


# <a id="implementation"></a> Implementation

## Hosted Badges

The badge assertion should live at a publicly accessible URL (for
example, https://example.org/beths-robotics-badge.json). 

### Revoking 
To mark a hosted assertion as revoked, respond with an HTTP Status of
`410 Gone` and a body of `{"revoked": true}`.

## Signed Badges

A signed badge is in the form of a
[JSON Web Signature](http://self-issued.info/docs/draft-ietf-jose-json-web-signature.html):

```
<encoded JWS header>.<encoded JWS payload>.<encoded JWS signature>
```

The JSON representation of the badge assertion should be used as the JWS
payload. For compatibility purposes, using an RSA-SHA256 is highly
recommended.

An example, with linebreaks for display purposes:

```
eyJhbGciOiJSUzI1NiJ9
.
eyJ1aWQiOiJhYmMtMTIzNCIsInJlY2lwaWVudCI6eyJ0eXBlIjoiZW1haWwiLCJoYXNoZWQiOnRydWUsInNhbHQiOiJkZWFkc2VhIiwiaWQiOiJzaGEyNTYkYzdlZjg2NDA1YmE3MWI4NWFjZDhlMmU5NTE2NmM0YjExMTQ0ODA4OWYyZTE1OTlmNDJmZTFiYmE0NmU4NjVjNSJ9LCJpbWFnZSI6Imh0dHBzOi8vZXhhbXBsZS5vcmcvYmV0aHMtcm9ib3QtYmFkZ2UucG5nIiwiZXZpZGVuY2UiOiJodHRwczovL2V4YW1wbGUub3JnL2JldGhzLXJvYm90LXdvcmsuaHRtbCIsImlzc3VlZE9uIjoxMzU5MjE3OTEwLCJiYWRnZSI6Imh0dHBzOi8vZXhhbXBsZS5vcmcvcm9ib3RpY3MtYmFkZ2UuanNvbiIsInZlcmlmeSI6eyJ0eXBlIjoic2lnbmVkIiwidXJsIjoiaHR0cHM6Ly9leGFtcGxlLm9yZy9wdWJsaWNLZXkucGVtIn19
.
Liv4CLviFH20_6RciUWf-jrUvMAecxT4KZ_gLHAeT_chrsCvBEE1uwgtwiarIs9acFfMi0FJzrGye6mhdHf3Kjv_6P7BsG3RPkYgK6-5i9uZv4QAIlvfNclWAoWUt4j0_Kip2ftzzWwc5old01nJRtudZHxo5eGosSPlztGRE9G_g_cTj32tz3fG92E2azPmbt7026G91rq80Mi-9c4bZm2EgrcwNBjO0p1mbKYXLIAAkOMuJZ_8S4Go8S0Sg3xC6ZCn03zWuXCP6bdY_jJx2BpmvqC3H55xWIU8p5c9RxI8YifPMmJq8ZQhjld0pl-L8kHolJx7KGfTjQSegANUPg
```

The public key corresponding to the private key used to the sign the
badge should be publicly accessible and specified in the `verify.url`
property of the badge assertion.

### Revoking

To mark a badge as revoked, add an entry to the resource pointed at by
the IssuerOrganization `revocationList` URL with the **uid** of the
badge and a reason why the badge is being revoked.

For example, to mark a badge with the uid "abc-1234" as revoked, the
`revocationList` URL would respond with

```json
{"abc-1234" : "Issued in error"}
```

## Badge Verification

An assertion will either be raw JSON (hosted assertion) or a JWS object
(signed assertion)

It is STRONGLY RECOMMENDED that a display implementation
show the `verify.url`, with the origin (protocol, hostname, port if
non-default) highlighted.

The use of the term "eventual 200 OK" is meant to mean that 3xx
redirects are allowed, as long as the request eventually terminates on a
resource that returns a 200 OK.

### Structural Validity

* `badge`: must be a valid **URL**. An HTTP GET request MUST BE
  performed on the URL to ensure eventual 200 OK status.
* `recipient`: must be an object
  * `type`: must be a valid type (currently, only "email" is supported)
  * `identity`: must be a **text**
  * `hashed` (optional): must be **boolean**
  * `salt` (optional): must be **text**
* `image` (optional): must be a valid **URL** or **Data URL**.
* `evidence` (optional): must be a valid **URL**
* `issuedOn` (optional): must be a valid [**DateTime**](#date-time)
* `expires` (optional): must be a valid [**DateTime**](#date-time)
* `verify`: must be an object
  * `type`: must be either "hosted" or "signed"
  * `url`: must be a **URL**

### Signed Assertion

1. Unpack the JWS payload. This will be a JSON string representation of
the badge assertion.

2. Parse the JSON string into a JSON object. If the parsing operation
fails, assertion MUST be treated as invalid.

3. Assert structural validity.

4. Extract the `verify.url` property from the JSON object. If their is no
`verify.url` property, or the `verify.url` property does not contain a valid
URL, assertion MUST be treated as invalid.

5. Perform an HTTP GET request on `verify.url` and store public key. If the
HTTP status is not 200 OK (either directly or through 3xx redirects),
the assertion MUST be treated as invalid.

6. With the public key, perform a JWS verification on the JWS object. If
the verification fails, assertion MUST be treated as invalid.

7. Retrieve the revocation list from the IssuerOrganization object and
ensure the `uid` of the badge does not appear in the list.

8. If the above steps pass, assertion MAY BE treated as valid.

### Hosted Assertion

1. Perform an HTTP GET request on the `verify.url`. If the HTTP Status
is not eventually 200 OK, assertion MUST BE treated as invalid.

2. Assert structural validity

## Backwards compatibility

A general rule for detecting whether an assertion is the v0.5.0 (old) assertion is:

**If `badge` is a URL, it's the version described by this document. If it's an object, it's the old version. Anything else is invalid.**

Rules for a transforming a v0.5.0 assertion to the version described in this document:

BadgeAssertion
* `recipient` is an object
  * `identity` is the original `recipient` value
  * `type` is "email"
  * `salt` is found at the root level
  * `hashed` is determined by whether or not `identity` has an "@" character in it.
* `issued_on` should be treated as `issuedOn`
* `image` should be the image from `badge.image`
* BadgeClass data is contained directly in the `badge` object
* All unqualified URLs should be qualified with the value in
  `badge.issuer.origin`
* `verify` is an object
  * `type` is hosted
  * `url` should have been received with the assertion.


BadgeClass
* All unqualified URLs should be qualified with the value in
  `badge.issuer.origin`
* Drop `version` field
* IssuerOrganization data is contained in `badge.issuer`

IssuerOrganization
* `origin` should be treated as `url`
* `contact` should be treated as `email`
* `name` should be the concatenation of the original `name`, a colon (":") and the original `org`.

### Example transformation

Original
```json
{
  "recipient": "sha256$2ad891a61112bb953171416acc9cfe2484d59a45a3ed574a1ca93b47d07629fe",
  "salt": "hashbrowns",
  "evidence": "/badges/html5-basic/bimmy",
  "expires": "2013-06-01",
  "issued_on": "2011-06-01",
  "badge": {
    "version": "0.5.0",
    "name": "HTML5 Fundamental",
    "image": "/img/html5-basic.png",
    "description": "Knows the difference between a <section> and an <article>",
    "criteria": "/badges/html5-basic",
    "issuer": {
      "origin": "http://p2pu.org",
      "name": "P2PU",
      "org": "Mechanical MOOC",
      "contact": "admin@p2pu.org"
   }
  }
}
```

-------------------

BadgeAssertion
```json
{
  "recipient": {
    "type": "email",
    "hashed": true,
    "salt": "hashbrowns",
    "identity": "sha256$2ad891a61112bb953171416acc9cfe2484d59a45a3ed574a1ca93b47d07629fe"
  },
  "badge": <url-of-badgeclass>,
  "evidence": "http://p2pu.org/badges/html5-basic/bimmy",
  "expires": "2013-06-01",
  "issuedOn": "2011-06-01",
  "verify": {
    "type": "hosted",
    "url": <received-with-assertion>
  },
}
```

BadgeClass
```json
{
  "name": "HTML5 Fundamental",
  "image": "http://p2pu.org/badges/img/html5-basic.png",
  "description": "Knows the difference between a <section> and an <article>",
  "criteria": "http://p2pu.org/badges/html5-basic",
  "issuer": <url-of-issuerorganization>
}
```

IssuerOrganization
```json
{
  "name": "P2PU: Mechanical MOOC",
  "url": "http://p2pu.org",
  "email": "admin@p2pu.org"
}
```

