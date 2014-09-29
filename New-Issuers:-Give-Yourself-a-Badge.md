If you want to issue Open Badges either as an individual or on behalf of an organization, it may seem like there is a lot of conceptual and tech information to absorb. The easiest way to get to grips with it all is by doing something practical, so in this tutorial we will work through a basic badge issuing process. You will create a badge, award it to yourself and import it into your own Mozilla Backpack! By the end of the tutorial you should be well placed to approach your badge issuing project, however lightweight or extensive it is.

In this tutorial we will carry out the following key badge issuing steps:
* creating a badge
 * including the image and metadata
* awarding a badge
 * creating a badge assertion
* baking a badge
 * embedding the metadata into the image
* uploading a badge to the Mozilla Backpack

_If you don't already have a Mozilla Backpack account you can create one at any time: http://backpack.openbadges.org_

## Contents

* [Step 1: Create the Badge](#step-1-create-the-badge)
 * [Define the Badge Class](#define-the-badge-class)
 * [Create the Badge Image](#create-the-badge-image)
 * [Define the Issuer Metadata](#define-the-issuer-metadata)
 * [Host the Badge](#host-the-badge)
* [Step 2: Award the Badge](#step-2-award-the-badge)
* [Step 3: Bake the Badge](#step-3-bake-the-badge)
 * [Verify the Assertion](#verify-the-assertion)
 * [Visit the Bakery](#visit-the-bakery)
* [Step 4: Import the Badge to the Mozilla Backpack](#step-4-import-the-badge-to-the-mozilla-backpack)
* [Next Steps](#next-steps)
* [Help](#help)

## Step 1: Create the Badge

Awarding an Open Badge does involve a few technical tasks, but the first task is simply figuring out what your badge is going to be awarded for. Badges vary enormously in subject matter and activity type, from educational to community skills and beyond. The badge we issue in this tutorial is going to represent being a rookie badge issuer!

### Define the Badge Class

Your Open Badge will be defined as a __badge class__. The badge class describes what the badge represents and is structured in JSON. A number of fields can be included - see the [assertion specification](https://github.com/mozilla/openbadges-specification/blob/master/Assertion/latest.md) for a complete list. For the purposes of this tutorial you can use the following sample, which includes all of the required fields - paste it into a new file:

```json
{
	"name": "Rookie Badge Issuer",
	"description": "Issues great new Open Badges to self.",
	"image": "http://yoursite.com/rookie-badge-issuer.png",
	"criteria": "http://yoursite.com/rookie-badge-criteria.html",
	"issuer": "http://yoursite.com/badge-issuer.json"
}
```

* Replace the domain names/ URLs in the `image`, `criteria` and `issuer` fields to match your own site. 
 * We will create the image file and issuer JSON file soon, but you should adjust the `criteria` value to match an existing (or new) page on your site - _for a real badge this should be a Web page describing the criteria for earning the badge_. 
* Save your badge class as a `.json` file, giving it `rookie-badge-class.json` as the file name.

### Create the Badge Image

Now let's design an image for the badge. __Your badge image should be a square PNG (or SVG) with minimum dimensions of 90px and a maximum file size of 256kb.__ When you're working on your badge design, it's recommended that you _**view the result at 50 x 50px**_, making sure the content remains legible at that size. The badge may end up being displayed in a variety of contexts - taking care over how it scales will help it to have a consistent appearance wherever people see it.

You can use the [Chicago Summer of Learning Badge Studio](http://toolness.github.io/chicago-badge-studio/studio.html) to create a suitable image - design your badge, click _Export_ and save the image to your computer, giving it the same name as the entry in your badge class `image` field (`rookie-badge-issuer.png` in the example above).

![Designed Badge](https://cloud.githubusercontent.com/assets/6666370/3689178/bf5cb82c-133d-11e4-884a-738b969375b2.png)

### Define the Issuer Metadata

As you saw in the badge class JSON, each badge is linked to information about the badge `issuer`. This is key for authenticating Open Badge awards. We will create a new JSON file for the issuer organization info. As with the badge class, the issuer JSON can include various fields - see the [assertion specification](https://github.com/mozilla/openbadges-specification/blob/master/Assertion/latest.md) for a complete list. Create a new file and copy the following sample issuer JSON, which includes the required fields:

```json
{
	"name": "New Badge Issuer",
	"url": "http://yoursite.com"
}
```

Alter the `name` value to whatever you want your name to be as a badge issuer - _this could be your name as an individual or the name of your organization/ department/ program_. Replace the `url` value with your website address - _this link to the issuer site is used to validate awarded badges for verification_. __Save the file with the name listed in your _badge class_ `issuer` field (`badge-issuer.json`) in the example above.__

__Note:__ 
Some proposed changes to the assertion specification are currently under discussion. See these threads in particular:
* [Representing assertion objects inline](https://github.com/mozilla/openbadges-specification/issues/5)
* [Extending the assertion structure](https://github.com/mozilla/openbadges-discussion/issues/20)

### Host the Badge

Upload your ___badge class JSON file___, ___image file___ and ___issuer JSON file___ to your server, __making sure the image and issuer JSON are stored at the locations you listed as URLs in the badge class `image` and `issuer` fields__.

## Step 2: Award the Badge

Now you can award yourself the badge! To issue a badge to an earner, you create a __badge assertion__, also in JSON. This time the metadata will indicate the details of the earner and the badge award itself, as well as linking to the _badge class_ we created (which in turn links to the issuer JSON).

As with the JSON files we already created, a badge assertion can include various data items - see the [assertion specification](https://github.com/mozilla/openbadges-specification/blob/master/Assertion/latest.md) for details. You can use the following sample structure, which includes all of the required fields:

```json
{
  "uid": "a1b2c3d4e5",
  "recipient": {
    "type": "email",
    "identity": "you@yourdomain.com",
    "hashed": false
  },
  "issuedOn":  1388534400,
  "badge": "http://yoursite.com/rookie-badge-class.json",
  "verify": {
    "type": "hosted",
    "url": "http://yoursite.com/rookie-badge-award.json"
  }
}

```

__Notes:__

* The `uid` should be unique within the issuing organization. 
* The `recipient` object outlines the earner who is being awarded the badge - __alter this to the email address you use for your Mozilla Backpack__. You can hash the email address for additional security, but in this case we will keep things simple. 
* The `issuedOn` field is a timestamp. 
* The `badge` field __should match the location you uploaded your badge class to__ so alter it now.
* The `verify` object indicates the type of badge assertion, which can be _hosted_ or _signed_ - in this case it is `hosted` and __the value of the `url` field should match the location you upload the assertion file to__ so alter it now and save the file with the same name (`rookie-badge-award.json` in the example).

_In a real-world badge issuing application, you would likely be generating these data items programmatically._

Upload your assertion file to your server - __to the location you listed in the `verify.url` field__.

__At this stage you have actually awarded the badge to yourself!__ Issuing a badge essentially involves hosting a badge assertion for the badge and earner, which you have done. _Note that you could award the "Rookie Badge Issuer" to someone else by creating another assertion file with their email address and a new `uid`._

In order to share the badge, you would typically want to push it to a backpack. We will do this by pushing to the Mozilla Backpack.

## Step 3: Bake the Badge

All you need to do to issue a badge is host the three JSON files and the badge image, which is sufficient for many systems (for example if you use the [Issuer API](https://github.com/mozilla/openbadges/wiki/Using-the-Issuer-API) to push to earners' Backpacks. However, you can also __bake__ the assertion data into the badge image, which will make it more portable for the earner (in this case you). Let's do that so that we can import the badge into your Mozilla Backpack. 

_Note that if you use the [Issuer API](https://github.com/mozilla/openbadges/wiki/Using-the-Issuer-API) to push to the Mozilla Backpack you do not need to bake your badges - the API will bake them for you._

### Verify the Assertion

Before we attempt to bake the badge, let's first validate the badge assertion in case there are any errors in it. Visit the [validator](http://validator.openbadges.org/) and paste in the URL of your badge assertion (should be the same as your assertion `verify.url` field). Check your assertion for validity - if the validator returns any errors it will provide details, so you can take steps to fix them.

![Valid Assertion](https://cloud.githubusercontent.com/assets/6666370/3689211/0833e7b4-133e-11e4-9cac-fa13854ef8e9.png)

_You can also use the node.js validator in your application code: https://github.com/mozilla/openbadges-validator/_

### Visit the Bakery

Once you are happy that your badge assertion is valid, you can go ahead and bake the data into the image file. You can do this in the browser at: http://bakery.openbadges.org/ - simply paste your assertion URL and click _Bake_, the service will write your baked badge into the page, where you can download it - save your baked badge image onto your computer.

![Baked Badge](https://cloud.githubusercontent.com/assets/6666370/3689242/4b59e61a-133e-11e4-9164-aced3d7cd97f.png)

_You can use the Mozilla Backpack baking service via the command line or your application code, see [Badge Baking](https://github.com/mozilla/openbadges/wiki/Badge-Baking)._

## Step 4: Import the Badge to the Mozilla Backpack

The baked badge image you downloaded has the assertion data embedded into it. Open Badges software will be able to extract that data from the image file. Let's test it out by importing the new baked badge into your Mozilla Backpack. Log in at http://backpack.openbadges.org and click _Upload_. Browse to the file you downloaded from the bakery service and click _Upload_. 

![Import Badge](https://cloud.githubusercontent.com/assets/6666370/3626789/c73ef5e8-0e81-11e4-9585-254f8e07352e.png)

Your new badge should appear in your Backpack!

![Imported Badge](https://cloud.githubusercontent.com/assets/6666370/3689328/182c1c6c-133f-11e4-98b1-fe52c3475625.png)

## Next Steps

In this tutorial we have created a new badge, issued it, baked it and imported it into the Mozilla Backpack. Although this is a simplistic example, whatever your aims are as an issuer, you should now have gained enough of an understanding to get started on your issuing implementation. You will typically be able to use one issuer organization JSON file for all of your badges, with a badge class file for each badge you plan on awarding (one badge class can potentially be awarded to multiple earners), and a badge assertion __for each award you make to your earners__.

See the [Badge Lab Tutorial](https://badgelab.herokuapp.com) for a more detailed guide to creating a badge assertion.

See the following links for next steps:

* [Assertion Information for the Uninitiated](https://github.com/mozilla/openbadges/wiki/Assertion-Information-for-the-Uninitiated)
* [Creating Signed Assertions](https://github.com/mozilla/openbadges/wiki/Creating-Signed-Assertions)
* [Open Badges Onboarding: Issuers](https://github.com/mozilla/openbadges/wiki/Open-Badges-Onboarding:-Issuers)
* [Issuer Checklist](https://github.com/mozilla/openbadges/wiki/Issuer-Checklist)
* [Using the Issuer API](https://github.com/mozilla/openbadges/wiki/Using-the-Issuer-API)
* [Using Backpack Connect](https://github.com/mozilla/openbadges/wiki/Using-the-Backpack-Connect-API)
* [Badge Baking](https://github.com/mozilla/openbadges/wiki/Badge-Baking)
* [Revoking Issued Badges](https://github.com/mozilla/openbadges/wiki/Revoking-Issued-Badges)
* [Using SVG Badges](https://github.com/mozilla/openbadges/wiki/Using-SVG-Badges)

## Help

For support working with Open Badges, use any of the following channels:
* Post general questions in our [Community Google Group](http://bit.ly/OBIGeneral) and post technical questions in our [Dev Google Group](http://bit.ly/OBIDev). 
* Reach members of the Open Badges team directly on IRC (irc.mozilla.org) on the #badges channel. 
* Email questions directly to badges@mozillafoundation.org and a member of the team will follow-up.
* Follow or tweet the Open Badges team [@OpenBadges](https://twitter.com/OpenBadges).
* Get involved or submit issues via the GitHub repos - feedback is always appreciated!