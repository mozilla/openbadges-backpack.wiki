Welcome to the Open Badges glossary! Below you will find definitions of terms related to Open Badges, linked so that you can explore the concepts in an intuitive way.

<a name="alignment"></a>**Alignment**

An Open Badge can optionally align to an educational standard, in which case the badge [metadata](#metadata) will include the name, a URL and a description representing the standard. The alignment information may be relevant to people viewing an earner's awarded badges, or to a potential [earner](#earner) deciding whether to [apply](#assessment) for the badge.

<a name="assertion"></a>**Assertion**

An assertion is a JSON-structured representation of the data for a specific [badge](#badge) that has been [awarded](#award). An assertion represents a single badge awarded to a single [earner](#earner) - it includes information about:

* who earned the badge
* what the badge represents
* who issued the badge

The assertion for a badge includes various data items required by the Open Badges [Specification](#specification). 
* Required data items in an assertion include: 
 * a unique ID
 * the recipient
 * the badge URL
 * verification data
 * the issue date. 
* Assertions can optionally also include: 
 * the badge image (with assertion data [baked](#bake) into it)
 * an evidence URL
 * an expiry date.
* An assertion can be stored in a [hosted](#hosted) file or a [JSON Web signature](#signed).
* See the current [assertion specification](https://github.com/mozilla/openbadges-specification/blob/master/Assertion/latest.md) for full details.

<a name="assessment"></a>**Assessment**

Assessment in a badging system can involve various optional stages. For example, a badge [issuer](#issuer) can present badges that are available for earning, capturing [earner](#earner) applications via the issuer website. The earners can submit [evidence](#evidence) in support of their applications, which the issuer will then review, comparing the evidence to the badge criteria (which is defined when the badge is created). If an application for a badge is successful, the issuer may then award it to the earner, creating an [assertion](#assertion) and typically contacting the earner.

_This is only an example of what an assessment process might look like in a badging system, but the issuer is free to choose a method that suits their community of earners._

<a name="award"></a>**Award**

Non-technical term for [issuing](#issue)
* Alternatives include present, confer, grant.

<a name="backpack"></a>**Backpack**

A tool used to [collect](#collect), [share](#share) and display earned [badges](#badge). One example is the [Mozilla Backpack](#mozilla-backpack) - a [federated backpack](https://github.com/mozilla/badgekit-backpack/) is also under development.

<a name="backpack-connect"></a>**Backpack Connect**

[Backpack Connect](https://github.com/mozilla/openbadges/wiki/Using-the-Backpack-Connect-API) is an API provided within the [Mozilla Backpack](#mozilla-backpack). With Backpack Connect, badge [issuers](#issuer) can utilize persistent access to the earner's Mozilla Backpack, pushing awarded badges to it without having to request the earner's permission each time. Issuer access can be managed by the [earner](#earner) within their Mozilla Backpack account.

See also [Using the Backpack Connect API](https://github.com/mozilla/openbadges/wiki/Using-the-Backpack-Connect-API)

<a name="badge"></a>**Badge**

A digital representation of a skill, learning achievement or experience. Badges can represent competencies and involvements recognized in online or offline life. Each badge is associated with an image and some [metadata](#metadata). The metadata provides information about what the badge represents and the evidence used to support it.
* [Earners](#earner) can display their badges online and can [share](#share) badge information through social networks.
* [Issuers](#issuer) define badges and [award](#award) them to earners.

<a name="badge-class"></a>**Badge Class**

A badge class is a definition of an earnable badge, which may potentially be awarded to one or more [earners](#earner). Badge [issuers](#issuer) define each badge class using a JSON file - in which the fields describe what the badge represents. A badge class includes a link to the [issuer organization JSON](#issuer-organization) for the badge. Each time a badge is awarded to an earner, the badge issuer creates a badge [assertion](#assertion) which includes a link to the badge class.

See also [Assertion Information for the Uninitiated](https://github.com/mozilla/openbadges/wiki/Assertion-Information-for-the-Uninitiated)

<a name="badgekit"></a>**BadgeKit**

BadgeKit is a set of tools to make it easier for organizations to work with Open Badges. BadgeKit includes two main components:
* A Web application to handle various parts of the badge [issuing](#issue) process, including:
 * Creating badges - defining their visual appearance and [metadata](#metadata)
 * Providing access to badge [applications](#assessment)
 * Administering user accounts for badge creators, reviewers, assessors and other participants.
* An API issuers can use when providing interaction with badge [earners](#earner)
 * Issuer sites can use the APIs to provide a front-end interface for badge earners, with BadgeKit providing the back-end processing.
 * The BadgeKit API lets issuer sites respond to events/ state changes that take place in BadgeKit, so that the issuer can customize the experience their badge earning community has, as well as handling the data for their own badge earners.

You can host BadgeKit on your own server - the code is all on [GitHub](https://github.com/mozilla/openbadges-badgekit).

<a name="bake"></a>**Bake**, **Baking**, **Baked Badge**

Badge baking is the process of embedding [assertion](#assertion) data into a badge image. The Mozilla Backpack includes a tool for baking badges.

See also [Badge Baking](https://github.com/mozilla/openbadges/wiki/Badge-Baking)

<a name="claim-code"></a>**Claim code**

A code created by an [issuer](#issuer) and given to an [earner](#earner) when they earn a badge. The earner can take the code and claim the badge associated with that code. 
* Claim codes can be unique to the [earner](#earner) or multi-use, in which case many different earners can use a code to claim the same badge.

<a name="collect"></a>**Collect**, **Collection**

[Earners](#earner) can collect [awarded](#award) badges and display them in [backpacks](#backpack). In the [Mozilla Backpack](#mozilla-backpack), earners can group badges into collections, deciding whether each collection is publicly discoverable. If a badge collection is designated as public by the earner, [displayers](#displayer) will be able to retrieve the badges within it, given the earner email address.

<a name="consumer"></a>**Consumer**

The consumer is someone viewing a badge [awarded](#award) to an [earner](#earner)
* Examples could include colleagues, peers and potential employers.

<a name="criteria"></a>**Criteria**

A definition of the requirements for earning a [badge](#badge). In a badge class, the criteria is included as a URL.

<a name="description"></a>**Description**

Badges are accompanied by descriptions when they are listed, shared and displayed.
* Each [badge](#badge) can include a short tag-line, a description for [earners](#earner) and one for [consumers](#consumer).

<a name="directory"></a>**Directory**

An interactive listing of badges. Examples include [directory.openbadges.org](http://directory.openbadges.org/) - source code at: https://github.com/mozilla/openbadges-directory

<a name="displayer"></a>**Displayer**

A badge displayer accesses badges that are publicly available and displays them in an online context. The process involves [verification](#verify).

See also [Open Badges Onboarding: Displayers](https://github.com/mozilla/openbadges/wiki/Open-Badges-Onboarding:-Displayers)

<a name="displayer-api"></a>**Displayer API**

The [Displayer API](https://github.com/mozilla/openbadges/wiki/Using-the-Displayer-API) is a tool provided within the [Mozilla Backpack](#mozilla-backpack). Badge [displayers](#displayer) can use the API to retrieve badges associated with an earner's email address. Displayers can only retrieve badges the earner has designated as public - within [collections](#collect).

See also [Using the Displayer API](https://github.com/mozilla/openbadges/wiki/Using-the-Displayer-API)

<a name="earner"></a>**Earner**

A person who has met the necessary requirements to earn a [badge](#badge). Badge [issuers](#issuer) decide who to award badges to. Earners can opt to [apply](#assessment) for available badges.

<a name="evidence"></a>**Evidence**

Submitted proof that an [earner](#earner) meets the [criteria](#criteria) for a badge they are applying for
* Can be a link to text, images, and other media.

<a name="feedback"></a>**Feedback**

When an assessor decides whether or not an applicant has met the [criteria](#criteria) for a badge, they can forward feedback regarding the decision
* Depending on whether the [earner](#earner) is under 13 or not, the feedback will be a set of pre-canned messages or come free-form. 

<a name="hosted"></a>**Hosted Badge**

When an [issuer](#issuer) awards a badge to an [earner](#earner), they create a badge [assertion](#assertion) to represent the award. This assertion may be _hosted_ or [signed](#signed). A hosted assertion comprises 3 JSON files and a badge image, all stored at persistent Web locations.

<a name="identity"></a>**Identity**

A badge [assertion](#assertion) includes information about the identity of the [earner](#earner). This information typically comprises the earner email address. Badge [displayers](#displayer) can check earner email addresses against the assertion email to verify that a badge was awarded to the person claiming it.

The email address within a badge assertion may be hashed for additional security - _the hash can also be salted, in which case the salt value is provided within the assertion JSON_.

<a name="issue"></a>**Issue**

Connect a badge to a person - technically this is the act of [awarding](#award) the badge to the earner. This may happen when an [earner](#earner) makes a successful badge [application](#assessment). Badges can also be issued by submitting [claim codes](#claim-codes), or directly by the issuer to the earner email address. Issuing a badge means creating a badge instance for the earner email address.
* Non-technical term: [award](#award)

To create a badge instance, the issuer creates an [assertion](#assertion) file, which includes JSON indicating information about the badge award.

<a name="issuer"></a>**Issuer**

Person or organization who creates/ offers badges and [issues](#issue) them to [earners](#earner). Issuers can be individuals or organizations.

See also [Open Badges Onboarding: Issuers](https://github.com/mozilla/openbadges/wiki/Open-Badges-Onboarding:-Issuers)

The OBI provides a range of tools to support badge issuing. Additionally, a number of badge issuing platforms are available, including:
* ___Achievery___: a free platform for evidence-based credentialing issuers can use to manage Open Badges http://achievery.com/
* ___Badge List___: build, host and award Open Badges together with supporting evidence http://badgelist.com/
* ___BadgeOS&trade;___: an operating system/ WordPress plugin for recognizing achievement with Open Badges http://badgeos.org
* ___Credly___: a complete end-to-end platform for creating, issuing, sharing and displaying Open Badges http://credly.com/
* ___ForAllRubrics___: rubric and badging platform for teaching/ learning https://www.forallrubrics.com/
* ___Makewaves___: social learning environment for schools and other communities https://www.makewav.es/
* ___Open Badge Factory___: cloud system for creating and issuing Open Badges https://openbadgefactory.com/
* ___Peer 2 Peer University (P2PU)___: platform to support learning communities focused on peer interaction http://badges.p2pu.org/
* ___Remix Learning___: customizable cloud based social learning network for primary and secondary education http://remixlearning.com/
* ___Youtopia___: manage activities, goals and badges to encourage engagement and recognize achievement http://www.youtopia.com/info/

<a name="issuer-api"></a>**Issuer API**

The [Issuer API](https://github.com/mozilla/openbadges/wiki/Using-the-Issuer-API) is a resource provided within the [Mozilla Backpack](#mozilla-backpack). With the Issuer API, badge [issuers](#issuer) can push the badges they [award](#award) earners to the Mozilla Backpack. The [earner](#earner) can then manage visibility of each badge, optionally making it available for public display.

See also [Using the Issuer API](https://github.com/mozilla/openbadges/wiki/Using-the-Issuer-API)

<a name="issuer-organization"></a>**Issuer Organization**

When an [issuer](#issuer) creates a badge class, they include a link to another JSON file describing the issuer organization. The information includes the issuer web address, which is used to [verify](#verify) the badge award.

<a name="metadata"></a>**Metadata**

Information contained within a [badge](#badge) that defines it:
* Includes name, [description](#description), and links to other important details like the badge's [criteria](#criteria), [evidence](#evidence) and [issuer](#issuer) information.
* The metadata for an awarded badge is defined in a badge [assertion](#assertion).

<a name="mozilla-backpack"></a>**Mozilla Backpack**

The Mozilla Backpack is a tool for earners to collect, share and display the badges they have been awarded. [Earners](#earner) can import badges into the Mozilla Backpack and [issuers](#issuer) can offer to push the badges they award to the Backpack. Once a badge is in the earner's Mozilla Backpack, they can organize it into groups and control visibility. Public badges are discoverable by badge [displayers](#displayer).

See also the [Mozilla Backpack repo](https://github.com/mozilla/openbadges)

<a name="obi"></a>**Open Badge Infrastructure**, **OBI**

The OBI is a set of software tools and specifications to support badging systems. These tools define the structures used in Open Badges and facilitate creating, issuing and displaying them.

<a name="open-badges-displayer"></a>**Open Badges Displayer**

The [Open Badges Displayer](https://github.com/cmcavoy/openbadges-displayer.js) is a script displayers can use to present [baked](#bake) badges in a Web page. The displayer script extracts the metadata from baked PNGs in the page, presenting certain data items in an interactive component. Displayers can use the script to implement badge display using only client-side code.

<a name="public"></a>**Public Badge**

A public badge is a badge an [earner](#earner) has placed in a [collection](#collection) that they have designated as public. If a [displayer](#displayer) has access to the earner email address, they can retrieve the earner's public badges from the [Mozilla Backpack](#mozilla-backpack).

<a name="revoke"></a>**Revoke**

A badge [issuer](#issuer) can decide to revoke a badge they issued. Badge [displayers](#displayers) are required not to display badges that have been revoked. Badge revocation is different for [signed](#signed) and [hosted](#hosted) badges.

See also [Revoking Issued Badges](https://github.com/mozilla/openbadges/wiki/Revoking-Issued-Badges)

<a name="rubric"></a>**Rubric**

A tool used to [assess](#assessment) badge [criteria](#criteria) in a standardized way
* Aids consistency in review
* Can also be used to check [evidence](#evidence) to see if it meets badge [criteria](#criteria) (if the badge requires evidence).

<a name="share"></a>**Share**

* [Earners](#earner) can share [awarded](#award) badges through social media, for example from a [Backpack](#backpack).

<a name="signed"></a>**Signed Badge**

A signed badge is a badge awarded to an earner, which the issuer represents using a JSON Web Signature. In a [hosted](#hosted) badge, the [assertion](#assertion), [badge class](#badge-class) and [issuer organization](#issuer-organization) are each stored in a hosted JSON file. With a _signed_ badge, the [badge class](#badge-class) and [issuer organization](#issuer-organization) are still stored in hosted files, but the assertion itself is represented by a JWS.

See also [Creating Signed Assertions](https://github.com/mozilla/openbadges/wiki/Creating-Signed-Assertions)

<a name="specification"></a>**Specification**

The [specification repo](https://github.com/mozilla/openbadges-specification) defines the structures and some of the practices involved in implementing OBI-compliant badging systems.

<a name="validate"></a>**Validate**, **Validator**

[Issuers](#issuer) and [displayers](#displayer) can use the validator to check badge [assertions](#assertion) for structural validity. The validator is available via:

* a Web interface at: http://validator.openbadges.org/
* programmatically via: https://github.com/mozilla/openbadges-validator/

<a name="verify"></a>**Verify**, **Verification**

Confirmation that a specific badge was [awarded](#award) by the [issuer](#issuer) to a specific person. Badge [displayers](#displayer) are responsible for verifying issued badges using badge [assertion](#assertion) data. Badge verification can involve a series of steps tailored to whether the badge is [hosted](#hosted) or [signed](#signed) - guidance is available in the [specification](https://github.com/mozilla/openbadges-specification/blob/master/Assertion/latest.md).

See also [Verifying Badges for Display](https://github.com/mozilla/openbadges/wiki/Verifying-Badges-for-Display)