__This guide is currently being redrafted - be done soon!__

With the Displayer API, you can query the Mozilla Hosted Backpack for public badges awarded to a particular earner. See the [documentation](https://github.com/mozilla/openbadges/blob/doc-updates/docs/apis/displayer_api.md) for a technical overview and for a step-by-step tutorial to using the API, read on.

Earners can use their Mozilla Backpack to organize their awarded badges into groups and to control whether or not a group of badges is publicly available. Given the earner's email address for the Backpack, you can query for the groups of badges they have made public, displaying these within your own site, application or widget.

_To display earner badges, you will need to parse assertion data. If you are new to assertions, see these pages first:_

* [Assertion Information for the Uninitiated](https://github.com/mozilla/openbadges/wiki/Assertion-Information-for-the-Uninitiated)
* [Assertion Specification](https://github.com/mozilla/openbadges-specification/blob/master/Assertion/latest.md)

## Contents

* [Converting Email to ID](#converting-email-to-id)
 * [In the Browser](#in-the-browser)
 * [In Code](#in-code)
* [Querying for Badge Groups](#querying-for-badge-groups)
* [Querying for Badges in a Group](#querying-for-badges-in-a-group)

## Converting Email to ID

To discourage storing earner email addresses explicitly, the Mozilla Backpack instead uses a unique ID for each earner. You can pass the earner email address to the `convert` service to retrieve their Backpack user ID - __which you can then use to make Displayer API calls__.

You can use the conversion service manually in your Web browser, using cURL in a terminal or in your application code.

### In the Browser

To convert an earner email address to Backpack user ID in the browser, visit:

http://backpack.openbadges.org/displayer/convert/email

Enter the earner email address to convert to their ID - copy the returned ID to use in your Displayer API calls.

![backpack-convert](https://cloud.githubusercontent.com/assets/6666370/3517086/40c9e77e-06e9-11e4-85c6-139cdb46cabc.png)

### In Code

_coming soon_

## Querying for Badge Groups

_coming soon_

## Querying for Badges in a Group

_coming soon_