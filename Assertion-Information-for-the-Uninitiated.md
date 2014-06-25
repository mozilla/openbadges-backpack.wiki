Trying to get started with Open Badges but feeling a bit overwhelmed by the amount of technical information? Not to worry, this document will get you acquainted with one of the most important elements in Open Badges and a great place to start getting to grips with the tech: __the assertion__.

The assertion is a fundamental building block in the badging ecosystem. An assertion represents __a badge awarded to an earner__. Each assertion therefore forms part of the picture an earner paints of their skills and achievements.

Put simply, assertions describe three things: __who a badge was awarded to__, __what that badge represents__, and __who issued the badge__. 

_If you're planning to issue badges, you will create (and serve) an assertion for each badge awarded to an earner. If you're planning to display badges, the assertion contains the data you will query, verify and output for each badge displayed from an earner's public collections._

## Assertion Structure

The structure and content of the assertion is vital to the success of any badging application and to Open Badges generally. You may have read the theory of why badges are valuable - _assertions are ultimately responsible for implementing much of that in practice_. 

Open Badges aim to achieve a number of objectives - the assertion has to facilitate these, so has a lot of work to do. Assertion structure is determined by the [specification](https://github.com/mozilla/openbadges-specification/blob/master/Assertion/latest.md).

Here are some of the main tasks we want our digital representation of an awarded badge to accomplish:
* provide information about the skill or achievement earned
 * _relevant to a variety of potential stakeholders_
* represent the identity of the badge earner
* provide details of whoever issued the badge
* facilitate verification of the earned badge validity
 * _badge displayers need to be able to access verification information when validating an earner's public badges_
* aid badge search and discovery
* use an open, shareable format

How do we deliver this? Through assertion structure, which must reflect these key characteristics.

_The assertion specification has evolved over time - see [Assertion Specification Changes](https://github.com/mozilla/openbadges/wiki/Assertion-Specification-Changes) for more._

## Assertion Content

Let's look at the detail of badge assertion structure.

Three separate files define a functional assertion. They represent: __the badge assertion__; __the badge itself__; __the issuer__.

The assertion includes a link to the badge information, which in turn includes a link to the issuer information. Since issuing organizations and individual badges often repeat, this allows for reuse of the badge and issuer data.

The content of the assertion files is JSON-formatted, and the structure includes fields, objects and arrays.

### Badge Assertion

The assertion itself contains information regarding a specific badge that has been awarded to a specific badge earner. The assertion connects to information about the badge itself and ultimately to who issued it.

| Property | Expected Type | Description |
| -------- | ------------- | ----------- |
| **uid** | Text | Unique Identifier for the badge. This is expected to be **locally** unique on a per-origin basis, not globally unique. |
| **recipient** | [IdentityObject](#identityobject) | The recipient of the achievement. |
| **badge** | URL | URL that describes the type of badge being awarded. The endpoint should be a [BadgeClass](#badgeclass) |
| **verify** | [VerificationObject](#verificationobject) | Data to help a third party verify this assertion. |
| **issuedOn** | [DateTime](#datetime) | Date that the achievement was awarded. |
| image | [Data URL](http://en.wikipedia.org/wiki/Data_URI_scheme) or URL | URL of an image representing this user's achievement. This must be a PNG image, and if possible, the image should be prepared via the [Baking specification](https://github.com/mozilla/openbadges/wiki/Badge-Baking). |
| evidence | URL | URL of the work that the recipient did to earn the achievement. This can be a page that links out to other pages if linking directly to the work is infeasible. |
| expires | [DateTime](#datetime) | If the achievment has some notion of expiry, this indicates when a badge should no longer be considered valid. |

Required fields are in **bold**.

#### <a id="identity-object"></a>Identity Object

Property | Expected Type | Description
--------|------------|-----------
**identity** | [IdentityHash](#identityhash) or Text | Either the hash of the identity or the plaintext value. If it's possible that the plaintext transmission and storage of the identity value would leak personally identifiable information, it is strongly recommended that an IdentityHash be used.
**type** | [IdentityType](#identitytype) | The type of identity.
**hashed** | Boolean | Whether or not the `id` value is hashed.
salt | Text | If the recipient is hashed, this should contain the string used to salt the hash. If this value is not provided, it should be assumed that the hash was not salted.

#### <a id="verification-object"></a>Verification Object

Property | Expected Type | Description
--------|------------|-----------
**type** | VerificationType | The type of verification method.
**url** | URL | If the type is "hosted", this should be a URL pointing to the assertion on the issuer's server. If the type is "signed", this should be a link to the issuer's public key.

#### Assertion Example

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

### <a id="badge-class"></a>Badge Class

The badge class contains information about the badge itself (which can potentially be awarded to multiple earners). The badge class describes what the badge represents.

Property | Expected Type | Description
--------|------------|-----------
**name** | Text | The name of the achievement.
**description** | Text | A short description of the achievement.
**image** | [Data URL](http://en.wikipedia.org/wiki/Data_URI_scheme) or URL | URL of an image representing the achievement.
**criteria** | URL | URL of the criteria for earning the achievement. If the badge represents an educational achievement, consider marking up this up with [LRMI](http://www.lrmi.net/)
**issuer** | URL | URL of the organization that issued the badge. Endpoint should be an [IssuerOrganization](#issuerorganization)
alignment | Array of [AlignmentObject](#alignmentobject)s | List of objects describing which educational standards this badge aligns to, if any.
tags | Array of Text | List of tags that describe the type of achievement.

#### Badge Class Example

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

### <a id="issuer-organization"></a>Issuer Organization

Describes the issuer of the badge - the value of a badge will be determined in part by who issued it (_consumers such as employers/ college admin need to be able to access this information when evaluating an earner's badges_).

Property | Expected Type | Description
--------|------------|-----------
**name** | Text | The name of the issuing organization.
**url** | URL | URL of the institution
description | Text | A short description of the institution
image | [Data URL](http://en.wikipedia.org/wiki/Data_URI_scheme) or URL | An image representing the institution
email | Text | Contact address for someone at the organization.
revocationList | URL |  URL of the Badge Revocation List. The endpoint should be a JSON representation of an object where the keys are the **uid** a revoked badge assertion, and the values are the reason for revocation. This is only necessary for signed badges.

#### <a id="alignment-object"></a>Alignment Object

Badges can optionally align to  educational or other standards.

Property | Expected Type | Description
--------|------------|-----------
**name** | Text | Name of the alignment.
**url** | URL | URL linking to the official description of the standard.
description | Text | Short description of the standard

#### Issuer Example

```json
{
  "name": "An Example Badge Issuer",
  "image": "https://example.org/logo.png",
  "url": "https://example.org",
  "email": "steved@example.org",
  "revocationList": "https://example.org/revoked.json"
}
```