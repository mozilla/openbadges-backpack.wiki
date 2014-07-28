Welcome to the Open Badges glossary. When you're working with Open Badges you might wonder about some of the terms we use! Below you will find definitions of badging terms, linked so that you can explore the concepts in an intuitive way.

<a name="assertion"></a>**Assertion**

An assertion is a JSON-structured representation of the data for a specific [badge](#badge) that has been [awarded](#award). The assertion for a badge includes various data items required by the Open Badges Specification. 
* Required data items in an assertion include: a unique ID; the recipient; the badge URL; verification data; the issue date. 
* Assertions can optionally also include: the badge image; an evidence URL; an expiry date.
* An assertion can be stored in a hosted file or can comprise a signed JSON representation returned from the issuer API.
* See the current [assertion specification](https://github.com/mozilla/openbadges-specification/blob/master/Assertion/latest.md) for full details.

<a name="assessment"></a>**Assessment**

<a name="award"></a>**Award**

Non-technical term for [issuing](#issue)
* Alternatives include Present, Confer, Grant.

<a name="backpack"></a>**Backpack**

A tool used to [collect](#collect), [share](#share) and display earned [badges](#badge). One example is the [Mozilla Backpack](#mozilla-backpack) - a [federated backpack](https://github.com/mozilla/badgekit-backpack/) is also under development.

<a name="backpack-connect"></a>**Backpack Connect**

[Backpack Connect](https://github.com/mozilla/openbadges/wiki/Using-the-Backpack-Connect-API) is an API provided within the [Mozilla Backpack](#mozilla-backpack). With Backpack Connect, badge [issuers](#issuer) can utilize persistent access to the earner's Mozilla Backpack, pushing awarded badges to it without having to request the earner's permission each time. Issuer access can be managed by the [earner](#earner) within their Mozilla Backpack account.

<a name="badge"></a>**Badge**

A digital representation of a skill, learning achievement or experience. Badges can represent competencies and involvements recognized in online or offline life. Each badge is associated with an image and some [metadata](#metadata). The metadata provides information about what the badge represents and the evidence used to support it.
* [Earners](#earner) can display their badges online and can [share](#share) badge information through social networks.

<a name="badge-class"></a>**Badge Class**

A badge class is a definition of an earnable badge, which may potentially be awarded to one or more earners. Badge [issuers](#issuer) define each badge class using a JSON file in which the fields describe what the badge represents. A badge class includes a link to the [issuer organization JSON](#issuer-organization) for the badge. Each time a badge is awarded to an earner, the badge issuer creates a badge [assertion](#assertion) which includes a link to the badge class.

<a name="badgekit"></a>**BadgeKit**

BadgeKit is a set of tools to make it easier for organizations to work with Open Badges. BadgeKit includes two main components:
* A Web application to handle various parts of the badge [issuing](#issue) process, including:
 * Creating badges - defining their visual appearance and metadata
 * Providing access to badge [applications](#assessment)
 * Administering user accounts for badge creators, reviewers, assessors and other participants.
* An API issuers can use when providing interaction with badge [earners](#earner)
 * Issuer sites can use the APIs to provide a front-end interface for badge earners, with BadgeKit providing the back-end processing.
 * The BadgeKit API lets issuer sites respond to events/ state changes that take place in BadgeKit, so that the issuer can customize the experience their badge earning community has, as well as handling the data for their own badge earners.

You can host BadgeKit on your own server - the code is all on [GitHub](https://github.com/mozilla/openbadges-badgekit).

<a name"bake"></a>**Bake**, **Baking**, **Baked Badge**

Badge baking is the process of embedding [assertion](#assertion) data into a badge image. The Mozilla Backpack includes a tool for [baking](https://github.com/mozilla/openbadges/wiki/Badge-Baking) badges.

<a name="claim-code"></a>**Claim code**

A code created by an [issuer](#issuer) and given to an [earner](#earner) when they earn a badge. The earner can take the code and claim the badge associated with that code. 
* Claim codes can be unique to the [earner](#earner) or multi-use so that many different earners can use a code to claim the same badge.

<a name="collect"></a>**Collect**

[Earners](#earner) can collect [awarded](#award) badges and display them in [backpacks](#backpack).

<a name="consumer"></a>**Consumer**

The consumer is someone viewing a badge [awarded](#award) to an [earner](#earner)
* Examples could include colleagues, peers and potential employers.

<a name="criteria"></a>**Criteria**

A definition of the requirements for earning a [badge](#badge)
* A badge may be associated with multiple criteria
* Criteria can be required or not
* Criteria must be associated with a description and indication of acceptable [evidence](#evidence).

<a name="description"></a>**Description**

Badges are accompanied by descriptions when they are listed, shared and displayed.
* Each [badge](#badge) can include a short tag-line, a description for [earners](#earner) and one for [consumers](#consumer).

<a name="directory"></a>**Directory**

An interactive listing of badges.

<a name="displayer"></a>**Displayer**

A badge displayer accesses badges that are publicly available and displays them in an online context. The process involves [verification](#verify).

<a name="displayer-api"></a>**Displayer API**

The [Displayer API](https://github.com/mozilla/openbadges/wiki/Using-the-Displayer-API) is a tool provided within the [Mozilla Backpack](#mozilla-backpack). Badge [displayers](#displayer) can use the API to retrieve badges associated with an earner's email address. Displayers can only retrieve badges the earner has designated as public.

<a name="earner"></a>**Earner**

A person who has met the necessary requirements to earn a [badge](#badge).
* Earners apply for badges through issuer sites, their applications can then be reviewed in BadgeKit.

<a name="evidence"></a>**Evidence**

Submitted proof that an [earner](#earner) meets the [criteria](#criteria) for a badge they are applying for
* Can be links, text, images, and other media.

<a name="feedback"></a>**Feedback**

When an assessor decides whether or not an applicant has met the [criteria](#criteria) for a badge, they can forward feedback regarding the decision
* Depending on whether the [earner](#earner) is under 13 or not, the feedback will be a set of pre-canned messages or come free-form. 

<a name="issue"></a>**Issue**

Connect a badge to a person - this happens when an [earner](#earner) makes a successful badge [application](#assessment). Badges can also be issued by submitting claim codes, or directly by the issuer to the earner email address. Issuing a badge means creating a badge instance for the earner email address.
* Non-technical term: [award](#award)

To create a badge instance, the issuer creates an [assertion](#assertion) file, which includes JSON indicating information about the badge award.

<a name="issuer"></a>**Issuer**

Person or organization who creates/ offers badges and [issues](#issue) them to [earners](#earner)

<a name="issuer-api"></a>**Issuer API**

The [Issuer API](https://github.com/mozilla/openbadges/wiki/Using-the-Issuer-API) is a resource provided within the [Mozilla Backpack](#mozilla-backpack). With the Issuer API, badge [issuers](#issuer) can push the badges they [award](#award) earners to the earner's Mozilla Backpack. The [earner](#earner) can then manage visibility of the badge, optionally making it available for public display.

<a name="issuer-organization"></a>**Issuer Organization**

When an [issuer](#issuer) creates badge classes, they include a link to another JSON file including information about the issuer organization. The information includes the issuer web address, which is used to [verify](#verify) the badge award.

<a name="metadata"></a>**Metadata**

Information contained within a [badge](#badge) that defines it
* Includes name, [description](#description), and links to other important details like the badge's [criteria](#criteria), [evidence](#evidence) and [issuer](#issuer) information.
* You can define the metadata when you create a badge in [BadgeKit](#badgekit).

<a name="mozilla-backpack"></a>**Mozilla Backpack**

The [Mozilla Backpack](https://github.com/mozilla/openbadges) is a tool for earners to collect, share and display the badges they have been awarded. [Earners](#earner) can import badges into the Mozilla Backpack and [issuers](#issuer) can offer to push the badges they award to the Backpack. Once a badge is in the earner's Mozilla Backpack, they can organize it into groups and control visibility. Public badges are discoverable by badge [displayers](#displayer).

<a name="revoke"></a>**Revoke**

A badge issuer can decide to revoke a badge they issued. Badge [displayers](#displayers) are required not to display badges that have been revoked.

<a name="rubric"></a>**Rubric**

A tool used to [assess](#assessment) badge [criteria](#criteria) in a standardized way
* Aids consistency in review
* Can also be used to check [evidence](#evidence) to see if it meets badge criteria (if the badge requires evidence).

<a name="share"></a>**Share**

* [Earners](#earner) can share [awarded](#award) badges through social media.
* [Issuers](#issuer) can share draft badges for input from colleagues or other parties.

<a name="signed"></a>**Signed Badge**

<a name="specification"></a>**Specification**

<a name="verify"></a>**Verify**

Confirmation that a specific badge was [awarded](#award) by the [issuer](#issuer) to a specific person. Badge [displayers](#displayer) are responsible for verifying issued badges using badge [assertion](#assertion) data.