If you plan on displaying earner badges within a site, application or widget, you are encouraged to verify the badges first. In this guide we will work through the recommended verification steps.

If you're new to badge displaying, see also:

* [Using the Displayer API](https://github.com/mozilla/openbadges/wiki/Using-the-Displayer-API)
* [Assertion Information for the Uninitiated](https://github.com/mozilla/openbadges/wiki/Assertion-Information-for-the-Uninitiated)

You can use the Displayer API to retrieve badges from the earner's Mozilla Backpack. The badges you receive from the Backpack will be valid, so you do not need to carry out additional verification on them.

If you're displaying badges from another source, verification may be necessary. In order to achieve this, your application, site or widget code needs to parse the JSON data that makes up a badge assertion. Some familiarity with the structure of an [assertion](https://github.com/mozilla/openbadges-specification/blob/master/Assertion/latest.md) is therefore required.

To verify an earner badge, you need to:

* __check that the badge assertion is structurally valid__
* __check the badge assertion's verification URL__
* check that the badge has not been revoked - _only for signed assertions_
* verify the hashed earner identity - _particularly if identity has been hashed_
* carry out JWS verification using a public key - _only for signed assertions_

__If you're developing your display implementation in node.js, you may be able to use the [openbadges-validator](https://github.com/mozilla/openbadges-validator), which provides methods for validating signed and hosted badges, as well as checking recipient data. See the [example](#openbadges-validator-example) below.__

## Contents

* [Badge Types](#badge-types)
* [Verifying Hosted Badges](#verifying-hosted-badges)
* [Verifying Signed Badges](#verifying-signed-badges)
* [Checking Badge Structure](#checking-badge-structure)
* [Checking Earner Email Addresses](#checking-earner-email-addresses)

## Badge Types

Awarded badges can be either hosted or signed. With a hosted badge, the issuer hosts three JSON files representing:

* the badge assertion
* the badge class
* the issuer organization

The badge assertion includes a link to the badge class, which includes a link to the issuer organization. With a hosted badge, the issuer stores the badge assertion at a stable URL and validation will be performed via that URL.

With a signed badge, the issuer provides a JSON Web Signature representing the badge assertion - the badge class and issuer organization are still stored in hosted files.

The structure is discussed in more detail here: [Assertion Information for the Uninitiated](https://github.com/mozilla/openbadges/wiki/Assertion-Information-for-the-Uninitiated)

In order to verify a badge before displaying it, you will need to establish whether it is signed or hosted, as the verification process is different.

You can access this information in the `verify.type` field within each badge assertion. 

_more to follow_

## Verifying Hosted Badges

For a hosted badge, the verification process requires checking that the `verify.url` resource is available, [checking structural validity](#checking-badge-structure) and [checking the earner email address](#checking-earner-email-addresses).

To verify that the badge assertion is available, meaning that the JSON file representing the awarded badge is available online at the specified URL, displayers should perform a `GET` request on the location listed in the badge data `verify.url` field.

In a node.js app, it might look something like this simplified excerpt:

```js
var checkOptions = {
	method: 'GET', 
	host: 'example.org', 
	path: '/badge-assertion.json'
	};
var checkReq = http.request(checkOptions, function(checkResponse) {
	var status = checkResponse.statusCode;
	if(status===200)
		//status is ok

	else
		//status is not ok

});
```

If the location listed in the `verify.url` field does not eventually return a `200 OK` status, the assertion should be considered invalid.

If the URL does return a `200 OK` status, displayers can proceed to [check the badge structure](#checking-badge-structure) and [check the email address](#checking-earner-email-addresses).

## Verifying Signed Badges

Signed badges involve the badge assertion being packaged into a JSON Web Signature. Verification of signed badges involves a few more steps than with hosted badges.

If you are receiving a badge assertion as a signature (from another source), you will need to decode it, unpacking the JWS payload in order to get at the badge assertion structure.

To decode a JWS in a node.js app, you could use this kind of approach:

```js
var jws = require('jws');

//decode signature string
var decodedSignature = jws.decode('abcdeFGHIJ12345.abcdeFGHIJ12345abcdeFGHIJ12345._abcdeFGHIJ12345-abcdeFGHIJ12345');
//retrieve payload
var assertionPayload = decodedSignature.payload;
```

The payload from the decoded signature should contain a badge assertion (JSON with fields including `uid`, `recipient`, `badge` etc). If the payload does not parse as a JSON object, the badge assertion should be considered invalid. 

You can use the assertion JSON for a signed badge to validate its content. At this stage you can [check the badge structure](#checking-badge-structure), then verify the badge assertion using the public key that should be listed in the `verify.url` field.

### JWS Verification

_more to follow_

## Checking Badge Structure

To verify that a badge assertion has a valid structure, your code needs to establish the following:

* the `badge` field includes a __valid URL__ which eventually returns a `200 OK` response
* the `recipient` value is an __object__:
 * `type` is `email` (_only value supported at the moment_)
 * `identity` is __text__
 * `hashed` (_optional_) is __boolean__
 * `salt` (_optional_) is __text__
* `image` (_optional_) is a valid __URL__ or __Data URL__
* `evidence` (_optional_) is a valid __URL__
* `issuedOn` (_optional_) is a __DateTime__
* `expires` (_optional_) is a __DateTime__
* `verify` is an __object__:
 * `type` is either `hosted` or `signed`
 * `url` is a valid __URL__

You will naturally need to carry out structural validation using a method to suit the technology or language you are building your display implementation in. 

### OpenBadges Validator Example

The following represents a simple excerpt of a node.js app using the validator:

```js
var validator = require('openbadges-validator');

validator(assertion, function(err, info){ 
	if(err) console.log(err);
	else if(info) console.log(JSON.stringify(info.version));//for demonstration
});
```

If you're dealing with a signed badge, once you've finished checking for structural validity, you can then [carry out JWS verification on the assertion](#jws-verification).

## Checking Earner Email Addresses

_more to follow_