When you're issuing Open Badges, there can be a lot to remember. Check out the lists below to make sure you've done everything you need to, whether you're [creating](#creating-a-badge) a badge or [awarding](#awarding-a-badge) one.

## Creating A Badge

* [ ] Badge class JSON created and hosted:
 * Required fields:
    * [ ] __name__ - _text_
    * [ ] __description__ - _text_
    * [ ] __image__ - _url_
    * [ ] __criteria__ - _url_
    * [ ] __issuer__ - _url_
 * _Optional fields_:
    * [ ] alignment - _array_, each item having:
      * [ ] __name__ - _text_
      * [ ] __url__ - _url_
      * [ ] description - _text_ (_optional_)
    * [ ] tags - _array of text items_
 * [ ] __Badge class hosted at a stable location__
 * [ ] Issuer JSON stored in a hosted file:
    * Required fields: 
      * [ ] __name__ - _text_
      * [ ] __url__ - _url_
    * _Optional fields_:
      * [ ] description - _text_
      * [ ] image - _url_
      * [ ] email - _text email address_
      * [ ] revocationList - _url of JSON file_, each item listing:
        * [ ] __uid__
        * [ ] __reason__
    * [ ] __location matches badge class `issuer` field__
* [ ] Badge image created and hosted:
 * [ ] __a square PNG or SVG__
 * [ ] __dimensions 90px minimum__
 * [ ] __file size 256kb maximum__
 * [ ] __content renders legibly at 50px__
 * [ ] __location matches badge class JSON `image` field__

## Awarding A Badge

* [ ] Badge assertion created and hosted
 * Required fields:
    * [ ] __uid__ - _unique identifier_
    * [ ] __recipient__ - object containing:
      * [ ] __identity__ - _hash or text_, can be:
         * earner email address as text
         * a hash of the earner email address
         * a salted hash of the earner email address
      * [ ] __type__ - _"email"_
      * [ ] __hashed__ - _boolean_
      * [ ] salt - _text_ (_optional_)
    * [ ] __badge__ - _url of badge class_
    * [ ] __verify__ - object including:
      * [ ] __type__ - _"hosted" or "signed"_
      * [ ] __url__ - _assertion url for hosted, public key url for signed_
    * [ ] __issuedOn__ - _datetime_
 * _Optional fields_:
    * [ ] image - _url_
    * [ ] evidence - _url_
    * [ ] expires - _datetime_
* [ ] ___If signed___ - assertion signed using private key corresponding to public key in `verify.url` field
* [ ] ___If hosted___ - assertion hosted at stable url
* [ ] Badge assertion validated (_optional_): 
 * via web interface http://validator.openbadges.org/
 * or programmatically https://github.com/mozilla/openbadges-validator/
* [ ] Badge baked (_optional_):
 * https://github.com/mozilla/openbadges/wiki/Badge-Baking
* [ ] Earner given opportunity to push badge to a backpack (_optional_)