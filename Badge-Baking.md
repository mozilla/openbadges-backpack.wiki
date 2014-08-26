A baked badge is a badge image with assertion data embedded in it. If you're new to assertions, see [Assertion Information for the Uninitiated](https://github.com/mozilla/openbadges/wiki/Assertion-Information-for-the-Uninitiated) and the [assertion specification](https://github.com/mozilla/openbadges-specification/blob/master/Assertion/latest.md) - otherwise, read on.

Issuers use assertions to represent the badges they have awarded to earners. Each badge assertion includes an image file for the badge and some metadata describing the earner, their awarded badge and the issuing organization. Issuers can bake the assertion data into the badge image, so linking to a baked badge provides a link to all of the descriptive and verification data about that awarded badge instance. Software with an awareness of the Open Badges structures can extract the metadata from a baked badge and carry out the same actions as on a hosted or signed badge assertion.

You can bake a badge in various ways, including with the [`baker` API](#using-the-baking-service-rest-api) provided within the Mozilla hosted Backpack. _If you use the [Issuer API](https://github.com/mozilla/openbadges/wiki/Using-the-Issuer-API) to push earner badges to the Backpack, it will handle baking the badges for you._

For a detailed overview of the structures used in a baked badge, see the [Badge Baking](https://github.com/mozilla/openbadges-specification/blob/master/Badge-Baking/latest.md) specification. For PNG badges, baking involves inserting an `iTXt` chunk with the keyword `openbadges` - the text is the badge assertion JSON or signature.

## Local Baking

Fortunately, the [PNG specification](http://www.libpng.org/pub/png/spec/1.0/PNG-Contents.html) isn't very complicated, and libraries exist in many languages to easily manipulate them, so you can bake a badge locally using a technology of your choice.

The [openbadges-bakery](https://github.com/mozilla/openbadges-bakery) tool is a node module for baking badges, which you can use in your own applications.

## Using the Baking Service REST API

The Backpack repo documentation contains an overview of using the [Badge Baking API](https://github.com/mozilla/openbadges/blob/doc-updates/docs/apis/baking_api.md).

Essentially, to use the `baker` API, send a `GET` request to:

```
http://backpack.openbadges.org/baker?assertion=http://yoursite.com/badge-assertion.json
```

...passing the URL for the assertion you want to bake. The assertion should include a link to the badge class, which should include an `image` field which is the URL of the badge image. The baker will retrieve this image and bake your assertion data into it, returning it to you if your API call was successful. 

### Baking Process

* The baker will execute a `GET` request on the assertion URL you pass as parameter, checking it for validity first.
 * You may wish to [validate](http://validator.openbadges.org/) your assertions before attempting to bake them with the API.
* If the assertion is well-formed, the baker will then carry out a `GET` request on the badge image URL.
* Each `GET` request will be preceded by a `HEAD` request to ensure existence and reasonable response size.

## Baking Options

Historically, the baking tools have used a few different approaches you may need to bear in mind when handling baked badges. Baked badges may have the assertion URL or the assertion JSON embedded into them. Additionally, the assertion `badge` and badge class `issuer` fields, under the current specification, will have the URLs for separately hosted JSON files. However, a proposal is currently under discussion to allow inclusion of these as JSON objects rather than separate files.

See these threads for more info on developments in the baking process:

* https://github.com/mozilla/openbadges-specification/issues/5
* https://github.com/mozilla/openbadges/issues/1029

See also: [Using SVG Badges](https://github.com/mozilla/openbadges/wiki/Using-SVG-Badges) for an overview of baking with SVG badge images, which you can achieve without relying on other tools.