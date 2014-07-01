In Open Badges, an issuer is an individual or organization who creates and awards badges to earners. If you're looking to get started as a badge issuer, this document will introduce you to the key concepts and technologies involved.

## Contents

* [What is an Issuer?](#what-is-an-issuer)
* [Stakeholders and Participants](#stakeholders-and-participants)
* [Issuer Role](#issuer-role)
* [Open Badge Infrastructure](#open-badge-infrastructure)
* [Concepts](#concepts)
 * [Open Badges](#open-badges)
 * [Assertions](#assertions)
 * [Display](#display)
* [Badge Issuing Flow](#badge-issuing-flow)
* [Creating Badges](#creating-badges)
* [Creating Assertions](#creating-assertions)
* [Requirements](#requirements)
* [Verification](#verification)
* [BadgeKit](#badgekit)
* [Resources and Next Steps](#resources-and-next-steps)

## What is an Issuer?

An issuer is a person or organization who awards badges to earners. The issuer is responsible for:

* creating and defining the badges;
* deciding who to issue them to;
* hosting the data for the badges they award.

## Stakeholders and Participants

Open Badges projects and applications can involve a range of individuals and organizations. The key participants are:

* earners
* issuers
* displayers
* _consumers_

Issuers create, publish and award the badges to earners. Displayers present an earner's badges in a digital context. Although not directly involved with the badging lifecycle, consumers can be characterized as anyone else who might have an interest in an earner's badges (e.g. an employer or college admin).

## Issuer Role

As an issuer, you will define and create badges, making them available to earners (_publishing_). You can award badges to your community of earners in a variety of ways:

* directly, to the earner email address
* via an assessment process
 * defining badge criteria
 * accepting earner applications submitted with supporting evidence
 * reviewing applications against criteria
* using claim codes

The issuer role can therefore involve a series of tasks - _each of which is supported by [OBI](#open- badge-infrastructure) tools and resources_.

## Open Badge Infrastructure

The Open Badge Infrastructure (OBI) is the range of specifications, technologies and tools to support the badging ecosystem. It includes APIs and software to aid the process of adopting Open Badges within your own environment. There are many Open Badges projects on GitHub - the [Mozilla Backpack repo](https://github.com/mozilla/openbadges) includes a range of tools issuers can use, including the Issuer API, which allows earners to push badges they earned from you to their Mozilla Backpack.

## Concepts

Before we move on, let's look at a few key concepts we rely on throughout the Open Badges projects.

### Open Badges

An Open Badge is a digital representation of a skill or achievement. Each badge awarded to an earner comprises a digital image file and some metadata. The metadata describes what the badge represents, the identity of the earner and the issuing organization. The metadata conforms to the structure defined within the Open Badges specifications. You can see the specifications as they evolve on GitHub: https://github.com/mozilla/openbadges-specification

The specifications help to define the standards that dictate Open Badges' creation and use. A range of technology projects support these - developed by Mozilla and a range of partner organizations including those in the Badge Alliance.

### Assertions

As an issuer, one of the key aspects of Open Badges you will be involved with is the __assertion__. An assertion represents a specific badge awarded to a specific earner. Think about a badge you define as an issuer - it involves a series of data items describing what the badge represents. The badge may potentially be awarded to multiple individual earners - we need a way to represent these badge _instances_ in contrast to the generic badge which may be earned by lots of people: this is where the assertion comes in.

An assertion includes all of the information we need to implement the value of an Open Badge: 

* the earner identity
* what the badge represents 
* who issued the badge

Each badge assertion is represented as an image and three JSON metadata files: the _badge assertion_; the _badge class_; the _issuer organization_. The _badge assertion_ describes the specific instance of the badge awarded to the earner email address - the badge assertion includes a link to the _badge class_. The badge class describes the generic badge which may be awarded to multiple earners - it includes a link to the _issuer organization_. The issuer organization includes data about whoever issued the badge.

The badge metadata can be embedded into the badge image file - this is referred to as a __baked__ badge.

Assertions can be __hosted__ (_stored as hosted files_) or __signed__ (_a JSON Web Signature_).

For more on assertions see:
* [Assertion Specification](https://github.com/mozilla/openbadges-specification/blob/master/Assertion/latest.md)
* [Assertion Information for the Uninitiated](https://github.com/mozilla/openbadges/wiki/Assertion-Information-for-the-Uninitiated)

### Display

Once an earner has achieved one or more badges, they will naturally need a way to display or communicate these achievements. This is where badge __displayers__ come in. Displayers are responsible for querying and verifying the information about an earner's badges (from the issuer) and presenting them within a digital context. Issuers need to include the assertion information for a badge in a way that allows displayers to carry this task out.

One way for earners to display their badges is within the [Mozilla hosted Backpack](https://backpack.openbadges.org) - you can see the code on GitHub: https://github.com/mozilla/openbadges

A new federated Backpack is also under development: https://github.com/mozilla/badgekit-backpack/

## Badge Issuing Flow

As an issuer, you can design a badge issuing flow to suit your own community of badge earners. The Open Badges tools and specifications support the creation, validation, publication, assessment, issuing and display of badges. The following is a typical scenario:

* issuer designs a badge and defines the metadata for it (including criteria for earning the badge)
* issuer makes the badge available for earner applications via a website
* earners apply for the badge, attaching evidence in support of their applications
* issuers review earner applications against criteria, making awarding decisions
* badge is issued to earner, at which point the issuer creates a badge assertion for the earner (optionally baking the assertion into the badge)
* earner is offered the opportunity to push their new badge to a Backpack

When a badge is awarded to an earner:

* issuer hosts the badge assertion at stable URLs (_3 JSON files/ optionally a JSON Web Signature_)
 * includes the earner identity info and link to badge class
 * badge class describes what the badge represents and links to issuer organization
 * issuer organization describes who issued the badge
* displayers query the badge assertion info (_optionally extracting the data from a baked badge_)
 * identity can be verified as can signature where appropriate

Before serving an assertion, issuers can use the [Validator](http://validator.openbadges.org/) to check that the structure is correctly formed - the tool works for both signed and hosted assertions.

## Creating Badges

The process of creating a badge will depend on the nature of the badge and on your own organization. How you make badges available to earners and decide whether to award them should also be tailored to your own community.

## Creating Assertions

Issuing a badge essentially means serving an image plus the three parts of the assertion from your server. Depending on the nature of your badge, this may involve relatively complex and lengthy JSON structures. You may also wish to __bake__ your badges - embedding the metadata into the image file. If you plan on using the Issuer API to give earners the ability to push their badges to the Mozilla Backpack, your assertions do not need to be baked.

The Badge Lab tutorial walks you through the process of creating a badge assertion, including the image file and the three sets of JSON data: https://badgelab.herokuapp.com/

This tutorial shows you how to create a signed badge assertion: https://github.com/mozilla/openbadges/wiki/Creating-Signed-Assertions

If you do plan on baking your badges, see the current documentation: https://github.com/mozilla/openbadges-specification/blob/master/Badge-Baking/latest.md

## Requirements

To act as an issuer, you need:

* a Web server you can serve your assertions from at stable URLs
* the ability to make a POST request and read a JSON response
* earner email addresses (each assertion describes a badge issued to an email address)
* correctly structured assertions hosted on your server

Additionally, for signed assertions, you need to:

* generate a public/ private key pair and host the public key
* sign the badge assertions

_The Mozilla Backpack APIs for issuers use JavaScript._

## Verification

Although as an issuer you may not be displaying earned badges, you will still need to include information for displayers in your badge assertions. This is so that displayers can verify the information within your assertions. 

One of the key features making Open Badges valuable as a method of representing achievements is the ability to verify that a user did indeed earn a particular badge. Badges can also have expiry dates built into them, after which a badge is no longer considered valid.

The `identity` section of a badge assertion includes a hash of the earner email address. A displayer can compare this value to the hashed email of the earner claiming the badge to establish authenticity. This facilitates verification while preventing the need to store the earner email explicitly within the badge assertion. For signed assertions, the displayer can also use the public key to check for verification. Issuers can also revoke badges, in which case a revocation list is created including the UIDs for revoked badges - displayers can check this list in case the displayed badge has been revoked.

## BadgeKit

If you plan on issuing multiple badges within your organization, you may benefit from BadgeKit. BadgeKit is an API and Web app issuers can use to automate several parts of the badge issuing process. The API manages the data for published and earned badges, as well as applications and reviews. The Web app aids the badge creation and assessment process. If you use both the API and Web app, you can focus on plugging your own earner-facing site into these resources. The only parts of the badging process not handled by BadgeKit relate to earner interaction, so that issuers can design this to suit their own communities.

The BadgeKit tools are built in node.js - see the [installation guide](https://github.com/mozilla/openbadges-badgekit/wiki/BadgeKit-Self-Hosting-Guide)

You can see what BadgeKit does in the [tutorial](https://github.com/mozilla/openbadges-badgekit/wiki/BadgeKit-Tutorial)

## Resources and Next Steps

If you want to get started issuing badges straight away, head for the [Badge Lab tutorial](http://badgelab.herokuapp.com/) or [BadgeKit](https://github.com/mozilla/openbadges-badgekit/wiki)

For additional support:
* Post general questions in our [Community Google Groups](http://bit.ly/OBIGeneral) and post technical questions in our [Dev Google Group](http://bit.ly/OBIDev). 
* Reach members of the Open Badges team directly on IRC (irc.mozilla.org) on the #badges channel. 
* Email questions directly to badges@mozillafoundation.org and a member of the team will follow-up.
* Follow or tweet the Open Badges team [@OpenBadges](https://twitter.com/OpenBadges).
* Get involved or submit issues via the GitHub repos - feedback is always appreciated!