When you're issuing Open Badges, there can be a lot to remember. Check out the lists below to make sure you've done everything you need to, whether you're [creating](#creating-a-badge) a badge or [awarding](#awarding-a-badge) one.

## Creating A Badge

| Required | Task | Details |
|:--:|:---|:---|
| &#10004; | **Badge class JSON hosted at stable location** | |
| &#10004; | `name` field included in badge class | _text_ |
| &#10004; | `description` field &#8243;&#8243; | _text_ |
| &#10004; | `image` field &#8243;&#8243; | _url_ |
| &#10004; | `criteria` field &#8243;&#8243; | _url_ |
| &#10004; | `issuer` field &#8243;&#8243; | _url_ |
| | `alignment` field &#8243;&#8243; | _array_ `[{` `name`, `url` and _optional_ `description` `},...]` |
| | `tags` field &#8243;&#8243; | _array_ of _text_ values |
| &#10004; | **Issuer organization JSON hosted at stable location** | |
| &#10004; | `name` field included in issuer organization JSON | _text_ |
| &#10004; | `url` field &#8243;&#8243; | _url_ |
| | `description` field &#8243;&#8243; | _text_ |
| | `image` field &#8243;&#8243; | _url_ |
| | `email` field &#8243;&#8243; | _text_ |
| | `revocationList` field &#8243;&#8243; | _url_ of JSON file: `{uid:reason,...}` |
| &#10004; | Issuer JSON file location matches badge class `issuer` field | |
| &#10004; | **Badge image created and hosted at stable location** | |
| &#10004; | Badge image is square PNG or SVG | |
| &#10004; | Badge image dimensions are 90px minimum | _- content renders legibly at 50px_ |
| &#10004; | Badge image file size is 256kb maximum | |
| &#10004; | Badge image location matches badge class `image` field | |

## Awarding A Badge

| Required | Task | Details |
|:--:|:---|:---|
| &#10004; | __Badge assertion created and hosted/ signed__ | |
| &#10004; | `uid` field included in assertion | _unique identifier_ |
| &#10004; | `recipient` field &#8243;&#8243; | _object_: <br/> &nbsp; - `identity` _hash or text_ <br/> &nbsp; - `type` "email" <br/> &nbsp; - `hashed` _boolean_ <br/> &nbsp; - `salt` _text_ (optional) |
| &#10004; | `badge` field &#8243;&#8243; | _url_ of badge class |
| &#10004; | `verify` field &#8243;&#8243; | _object_: <br/> &nbsp; - `type` "hosted" _or_ "signed" <br/> &nbsp; - `url` _assertion or public key url_ |
| &#10004; | `issuedOn` field &#8243;&#8243; | _datetime_ |
| | `image` field &#8243;&#8243; | _url_ |
| | `evidence` field &#8243;&#8243; | _url_ |
| | `expires` field &#8243;&#8243; | _datetime_ |
| ___if signed___ | Assertion signed using private key | - corresponding to public key hosted at location in `verify.url` field |
| ___If hosted___ | Assertion hosted at stable url | |
| | Badge assertion validated | - via web interface http://validator.openbadges.org/ <br/> - or programmatically https://github.com/mozilla/openbadges-validator/ |
| | Badge baked | - via a baking service https://github.com/mozilla/openbadges/wiki/Badge-Baking |
| | Earner given opportunity to push badge to a backpack |  _e.g. to Mozilla Backpack_ via [Issuer API](https://github.com/mozilla/openbadges/wiki/Using-the-Issuer-API) |

Badge issuing can involve lots of other tasks depending on your project, for example, you may be using assessment, claim codes or software tools to automate parts of the process. The checklists above outline the basic issuing requirements to comply with the OBI.

If you're just getting started as an issuer, see these resources as well:

* [New Issuers: Give Yourself a Badge](https://github.com/mozilla/openbadges/wiki/New-Issuers:-Give-Yourself-a-Badge)
* [Issuer Onboarding](https://github.com/mozilla/openbadges/wiki/Open-Badges-Onboarding:-Issuers)
* [Assertion Information for the Uninitiated](https://github.com/mozilla/openbadges/wiki/Assertion-Information-for-the-Uninitiated)