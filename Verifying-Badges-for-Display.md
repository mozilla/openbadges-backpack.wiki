If you plan on displaying earner badges within a site, application or widget, you are encouraged to verify the badges first. In this guide we will work through the recommended verification steps.

If you're new to badge displaying, see also:

* [Using the Displayer API](https://github.com/mozilla/openbadges/wiki/Using-the-Displayer-API)
* [Assertion Information for the Uninitiated](https://github.com/mozilla/openbadges/wiki/Assertion-Information-for-the-Uninitiated)

You can use the Displayer API to retrieve badges from the earner's Mozilla Backpack. The badges you receive from the Backpack will be in groups (known as _collections_ in the Backpack user interface). The earner can collect badges within these groups, deciding whether to make each group public or not. You will only be able to retrieve badges that a user has designated as public.

The public badge list that you retrieve from the Backpack will include an assertion for each badge awarded to the earner. In order to verify and display the badges, your application, site or widget code will naturally need to parse the included JSON data. Some familiarity with the structure of an [assertion](https://github.com/mozilla/openbadges-specification/blob/master/Assertion/latest.md) is therefore required.

__If you are retrieving awarded badge data from a source other than the Mozilla hosted Backpack, you should be able to follow the same steps to work within the OBI standard.__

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

The badge assertion includes a link to the badge class, which includes a link to the issuer organization. The issuer sends the URL of the badge assertion to the Backpack.

With a signed badge, the issuer sends the Backpack a JSON Web Signature representing the badge assertion - the badge class and issuer organization are still stored in hosted files.

The structure is discussed in more detail here: [Assertion Information for the Uninitiated](https://github.com/mozilla/openbadges/wiki/Assertion-Information-for-the-Uninitiated)

When you request a badge group from the Displayer API, you will receive a response including an array of badges:

```json
{
    "userId": 12345,
    "groupId": 67890,
    "badges": [
    {
        "lastValidated": "2014-04-28T17:27:22.000Z",
        "hostedUrl": "http://example.org/badge-assertion.json",
        "assertion": {
            "uid": "abcde12345",
            "recipient": "sha256$abcde1345",
            "badge": {
                "name": "Badge Name",
                "description": "Badge description.",
                "image": "https://example.org/badge.png",
                "criteria": "https://example.org/criteria",
                "issuer": {
                    "name": "Issuer Name",
                    "url": "http://issuersite.org",
                    "_location": "http://example.org/issuer-organization.json",
                    "origin": "http://issuersite.org"
                },
                "_location": "http://issuersite.org/badge-class.json"
            },
            "verify": {
                "url": "http://example.org/badge-assertion.json",
                "type": "hosted"
            },
            "issuedOn": 1398705955,
            "_originalRecipient": {
                "identity": "sha256$abcde1345",
                "type": "email",
                "hashed": true
            },
            "issued_on": 1398705955
        },
        "imageUrl": "https://backpack.openbadges.org/images/badge/abcde12345.png"
    },
    ...
    ]
}
```

In order to verify a badge before displaying it, you will need to establish whether it is signed or hosted, as the verification process is different.

You can access this information in the `assertion.verify.type` field within each badge in the array. In a node.js app the process may look something like this:

```js
var express = require("express");
var logfmt = require("logfmt");
var app = express();
var http = require("http");
app.use(logfmt.requestLogger());

app.get('/', function(req, res) {

	var earnerId = 12345;//from convert service
	var  groupId = 67890;//from earner groups request

	var requestOptions = {
		host : 'backpack.openbadges.org', 
		path : '/displayer/'+earnerId+'/group/'+groupId, 
		method : 'GET'
	};

	var displayRequest = http.request(requestOptions, function(reqResponse) {
		var response = [];
		reqResponse.setEncoding('utf8');

		reqResponse.on('data', function (responseData) {                    
			response.push(responseData);
		});

		reqResponse.on('end', function(){
			var recData=JSON.parse(response.join('')); 
			console.log('response: ' + recData);
		
			//get the 'badges' array
			var badges = recData.badges;
			for(var b=0; b<badges.length; b++){
				var badge=badges[b];
				//get the type for this assertion
				var type = badge.assertion.verify.type;
				if(type==='hosted'){
					//verify as hosted

				}
				else if(type==='signed'){
					//verify as signed

				}
			}
			res.send('badges!');
		});
	});

	displayRequest.on('error', function(e) {
		console.error(e);
	});
	displayRequest.end();
});
```

In the conditional blocks inside the loop through the badges, you could then carry out verification tailored to whether each badge is signed or hosted.

## Verifying Hosted Badges

For a hosted badge, the verification process requires checking that the `assertion.verify.url` resource is available, [checking structural validity](#checking-badge-structure) and [checking the earner email address](#checking-earner-email-addresses).

To verify that the badge assertion is available, meaning that the JSON file representing the awarded badge is available online at the specified URL, displayers should perform a `GET` request on the location listed in the badge data `assertion.verify.url` field.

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

If the location listed in the `assertion.verify.url` field does not eventually return a `200 OK` status, the assertion should be considered invalid.

If the URL does return a `200 OK` status, displayers can proceed to [check the badge structure](#checking-badge-structure) and [check the email address](#checking-earner-email-addresses).

## Verifying Signed Badges

Signed badges involve the badge assertion being packaged into a JSON Web Signature. Verification of signed badges involves a few more steps than with hosted badges.

----------

> __Note on signatures:__

> If you're receiving the badges you want to display from the Mozilla Backpack, you will not have to unpack the JWS payload, as the assertion structure will be sent in the array of badges. However, if you are receiving a badge assertion as a signature (from another source), you will need to decode it in order to get at the badge assertion structure.

> To decode a JWS in a node.js app, you could use this kind of approach:

```js
var jws = require('jws');

//decode signature string
var decodedSignature = jws.decode('abcdeFGHIJ12345.abcdeFGHIJ12345abcdeFGHIJ12345._abcdeFGHIJ12345-abcdeFGHIJ12345');
//retrieve payload
var assertionPayload = decodedSignature.payload;
```

> The payload from the decoded signature should contain a badge assertion (JSON with fields including `uid`, `recipient`, `badge` etc). If the payload does not parse as a JSON object, the badge assertion should be considered invalid. Otherwise, you can proceed to the following steps on the assertion as you would when retrieving from the Backpack.

----------

You can use the assertion JSON for a signed badge to validate its content. At this stage you can [check the badge structure](#checking-badge-structure), then verify the badge assertion using the public key that should be listed in the `assertion.verify.url` field.

### JWS Verification

_more coming soon_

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

The following represents a simple excerpt of a node.js app using the validator (in the context of the code above in which we have an array of badges returned from the Displayer API):

```js
var validator = require('openbadges-validator');

for(var b=0; b<badges.length; b++){
	var badge=badges[b];
	var type = badge.assertion.verify.type;
	if(type==='hosted'){
		validator(badge.assertion, function(err, info){ 
			if(err) console.log(err);
			else if(info) console.log(JSON.stringify(info.version));//for demonstration
		});
	}
	else if(type==='signed'){
		validator(badge.assertion, function(err, info){ 
			if(err) console.log(err);
			else if(info) console.log(JSON.stringify(info.version));//for demonstration
		});
	}
}
```

If you're dealing with a signed badge, once you've finished checking for structural validity, you can then [carry out JWS verification on the assertion](#jws-verification).

## Checking Earner Email Addresses

_coming soon_