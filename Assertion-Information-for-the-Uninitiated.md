Welcome and thanks for your interest in Open Badges. With Open Badges, we talk about [assertions](https://github.com/mozilla/openbadges/wiki/Assertions) as files that describe three things: who a badge was awarded to, what that badge represents, and who issued the badge. 

With the current version of the Open Badges Infrastructure, when the assertion for an awarded badge is created, it links to the assertion files for both the badge itself _and_ the issuing organization. Since issuing organizations and individual badges often repeat, this allows for reuse of those badge and issuer assertions.

## Assertion File Basics

Three separate files define an assertion. They are:

### Badge Assertion

Contains information regarding a specific badge that was awarded to a badge earner. This connects information about an earner to information about the badge and who issued it.

Property | Description 
--------|-----------
Email | The email address for an earner (a la jane@awesome.com). 
Badge Image | The URL of a square image that represents the badge. The Mozilla Backpack displays badge graphics at 64x64px, 128x128px and 220x220px depending on the context. Other backpacks or displayers might choose larger or smaller sizes to suit their needs.
Evidence URL | A URL that points to evidence of work that the recipient has created; this work may have partially resulted in their earning of the badge.

### Badge Class: Contains information about a badge and what it is intended to represent.

Property | Description 
--------|-----------
Name | The name of the badge that has been issued.
Description | A brief description of what the badge represents.
Image | The URL of a square image that represents the badge. The Mozilla Backpack displays badge graphics at 64x64px, 128x128px and 220x220px depending on the context. Other backpacks or displayers might choose larger or smaller sizes to suit their needs.
Criteria URL | A URL pointing to the criteria that all earners of a particular badge have demonstrated. If the badge represents an educational achievement, issuers might consider marking this up with [metadata according to the LRMI](http://www.lrmi.net/).
Tags | A list of tags that the issuer uses to describe the badge and the curriculum and subject matter it represents. These may be used in the future to create a folsonomy of badges for better discoverability. 
Alignment (optional) | A list of objects describing which educational standards or governing bodies this badge aligns with, if any.

### Issuer Class: 

Property | Description 
--------|-----------
Name | The name of the institution or individual who awards the badge.
URL | The URL of the institution or individual who is issuing the badge.
Description | A short description of the institution or individual and their work.
Email | The contact email address for the issuer.

## Assertion Files in Practice

Badge Assertion

```{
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
}```


Badge Class

```{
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
}```

Issuer Organization

```{ 
  "name": "An Example Badge Issuer",
  "image": "https://example.org/logo.png",
  "url": "https://example.org",
  "email": "steved@example.org",
  "revocationList": "https://example.org/revoked.json"
}```